# Native Git Flow Registry Client — Design Spec

## Overview

Add a native Git flow registry client to NiFi that uses JGit to version control flows in any Git repository, without depending on a specific hosting platform's REST API (GitHub, GitLab, etc.). This enables flow versioning against self-hosted Git servers (Gitea, Gogs, Forgejo, bare repos over SSH, etc.) without needing the NiFi Registry.

## Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Clone management | NiFi-managed clone from remote URL | User configures remote + local path; NiFi clones on first use |
| Authentication | HTTPS and SSH | Maximum backend compatibility |
| Push strategy | Synchronous on every commit | Predictable — errors surface immediately in the UI |
| Tree manipulation | In-memory (JGit low-level API) | No working directory needed; naturally thread-safe; better fit for `GitRepositoryClient` contract |
| Branch creation | Read-only (list existing branches) | Users create branches outside NiFi |
| Extension point | `GitRepositoryClient` implementation + `AbstractGitFlowRegistryClient` subclass | Reuses all existing flow-to-git mapping logic |
| Target branch | `main` (2.9.0-SNAPSHOT) | — |

## Architecture

### Extension Point

The existing flow versioning architecture is a two-layer plugin system:

1. **`AbstractGitFlowRegistryClient`** — maps NiFi flow concepts to git primitives (buckets = directories, flows = JSON files, versions = commit SHAs). Handles serialization, normalization, verification, and all `FlowRegistryClient` method implementations.
2. **`GitRepositoryClient`** — a 13-method interface for platform-specific git operations. Implemented by GitHub, GitLab, Bitbucket, and Azure DevOps using their respective REST APIs.

We implement `GitRepositoryClient` using JGit, getting everything in layer 1 for free.

### Module Structure

The `nifi-git-bundle` parent POM uses `nifi-standard-shared-bom` as its parent, matching the convention of the existing GitHub/GitLab bundles.

```
nifi-extension-bundles/nifi-git-bundle/
├── pom.xml                           # Parent POM (parent: nifi-standard-shared-bom)
├── nifi-git-extensions/
│   ├── pom.xml
│   └── src/main/java/org/apache/nifi/git/
│       ├── NativeGitFlowRegistryClient.java
│       ├── NativeGitRepositoryClient.java
│       └── NativeGitAuthenticationType.java
│   └── src/main/resources/META-INF/services/
│       └── org.apache.nifi.registry.flow.FlowRegistryClient
│   └── src/test/java/org/apache/nifi/git/
│       ├── NativeGitRepositoryClientTest.java
│       └── NativeGitFlowRegistryClientTest.java
└── nifi-git-nar/
    └── pom.xml                       # NAR packaging
```

## Components

### `NativeGitFlowRegistryClient`

Thin subclass of `AbstractGitFlowRegistryClient` (~100-120 lines).

**Annotations:**
- `@Tags({"git", "registry", "flow"})`
- `@CapabilityDescription("Flow Registry Client that uses native Git to version control flows in any Git repository. Supports HTTPS and SSH authentication.")`

**Custom Property Descriptors (7):**

| Property | Type | Required | Conditional On | Default |
|---|---|---|---|---|
| `REMOTE_URL` | String | Yes | — | — |
| `LOCAL_CLONE_DIRECTORY` | String | Yes | — | — |
| `AUTHENTICATION_TYPE` | Enum (`NativeGitAuthenticationType`) | Yes | — | `NONE` |
| `ACCESS_TOKEN` | String (sensitive) | No | `HTTPS_TOKEN` | — |
| `USERNAME` | String | No | `HTTPS_PASSWORD`, `SSH_PASSWORD` | — |
| `PASSWORD` | String (sensitive) | No | `HTTPS_PASSWORD`, `SSH_PASSWORD`, `SSH_KEY` (passphrase) | — |
| `SSH_PRIVATE_KEY_PATH` | String | No | `SSH_KEY` | `~/.ssh/id_rsa` |

> **Note:** The `SSH_PRIVATE_KEY_PATH` default of `~/.ssh/id_rsa` must be resolved at runtime via `System.getProperty("user.home")` since Java does not natively expand `~`.

**Inherited Property Descriptors (5):** `REPOSITORY_BRANCH`, `REPOSITORY_PATH`, `DIRECTORY_FILTER_EXCLUDE`, `PARAMETER_CONTEXT_VALUES`, `SSL_CONTEXT_SERVICE`.

**Abstract method implementations:**

- `createPropertyDescriptors()` — returns the 7 custom properties
- `createRepositoryClient(context)` — builds `NativeGitRepositoryClient` via builder pattern, passing remote URL, local path, auth credentials, `REPOSITORY_PATH` (as `repoPath`), and SSL context
- `getStorageLocation(client)` — returns the configured remote URL
- `isStorageLocationApplicable(context, location)` — matches the configured `REMOTE_URL` against the given storage location. Returns `true` if the location equals the configured remote URL after normalization (strip trailing `/` and `.git` suffix for comparison). This avoids the fragility of a catch-all negation approach and handles trivial URL variations.

### `NativeGitAuthenticationType`

Enum implementing `DescribedValue` (~40 lines):

- `NONE` — Anonymous / no auth (public repos)
- `HTTPS_TOKEN` — Personal access token over HTTPS
- `HTTPS_PASSWORD` — Username + password over HTTPS
- `SSH_KEY` — SSH private key file (optional passphrase)
- `SSH_PASSWORD` — SSH with username + password

### `NativeGitRepositoryClient`

Core implementation (~500-600 lines). Implements all 13 `GitRepositoryClient` methods using JGit.

#### Lifecycle

**Construction (via builder):**

1. If `LOCAL_CLONE_DIRECTORY` doesn't contain a `.git` directory, clone from `REMOTE_URL` using `Git.cloneRepository()` with configured credentials/transport. If cloning fails (network, auth), construction throws `IOException`/`FlowRegistryException`, which surfaces as a validation error in the NiFi UI.
2. If it already exists, open with `FileRepositoryBuilder` and validate the configured remote URL matches the repo's `origin` remote
3. Determine permissions: read = `true` if construction succeeded (clone or open worked); write = validated via `LsRemoteCommand` against the remote
4. Store `Git`/`Repository` instance and credentials (`CredentialsProvider` for HTTPS, `TransportConfigCallback` for SSH)

**`close()`:** Close `Git` and `Repository` instances.

#### Authentication

Two code paths based on transport protocol:

- **HTTPS:** `UsernamePasswordCredentialsProvider`. For token auth: `new UsernamePasswordCredentialsProvider(token, "")`. For password auth: `new UsernamePasswordCredentialsProvider(username, password)`. Applied via `setCredentialsProvider()`.
- **SSH:** JGit's `SshdSessionFactory` from `org.eclipse.jgit.ssh.apache` with configured private key path and optional passphrase. Applied via `setTransportConfigCallback()` on fetch/push/clone commands.

#### Read Operations

Every read starts with `git.fetch()` from the remote to ensure data is current (equivalent to the REST implementations always hitting the server). To avoid redundant network overhead when `AbstractGitFlowRegistryClient` calls multiple read methods in sequence (e.g., listing buckets then listing flows in each), the implementation caches the last-fetch timestamp and skips fetch if one occurred within the last 2 seconds.

| Method | JGit Implementation |
|---|---|
| `hasReadPermission()` | `true` if construction succeeded (clone/open worked); set once at construction time |
| `hasWritePermission()` | Cached result from `LsRemoteCommand` at construction. Note: `LsRemoteCommand` verifies reachability and auth, not push access specifically. A false positive is acceptable — the actual push will fail with a clear error. |
| `getBranches()` | After fetch, iterate `repo.getRefDatabase().getRefsByPrefix("refs/remotes/origin/")`, strip `refs/remotes/origin/` prefix |
| `getTopLevelDirectoryNames(branch)` | Resolve `refs/remotes/origin/{branch}` to commit, `TreeWalk` at depth 1, filter for subtrees (directories) |
| `getFileNames(dir, branch)` | Resolve branch, `TreeWalk` into the subdirectory, return blob entry names |
| `getCommits(path, branch)` | `git.log().add(branchObjectId).addPath(resolvedPath).call()`, map each `RevCommit` to `GitCommit` record |
| `getContentFromBranch(path, branch)` | Resolve branch → commit → tree → `TreeWalk` to blob → `ObjectLoader.openStream()` wrapped in `ByteArrayInputStream` |
| `getContentFromCommit(path, sha)` | Resolve SHA → `RevCommit` → tree → `TreeWalk` to blob → `ObjectLoader.openStream()` |
| `getContentSha(path, branch)` | Same tree walk as `getContentFromBranch`, return blob `ObjectId.getName()` (hex string) |
| `getContentShaAtCommit(path, sha)` | Same as above at a specific commit |

#### Write Operations (In-Memory Tree Manipulation)

**`createContent(GitCreateContentRequest)`:**

1. `git.fetch()` from remote
2. Resolve `refs/remotes/origin/{branch}` to current tip commit
3. **Optimistic concurrency:** if `request.getExpectedCommitSha()` is set, verify it matches tip. If mismatch, throw `FlowRegistryException`. The `existingContentSha` field (blob SHA) is ignored — since JGit has direct access to the commit graph, commit-level concurrency via `expectedCommitSha` is sufficient and more reliable. This is consistent with how the Azure DevOps and Bitbucket implementations handle concurrency.
4. Build new tree in memory:
   - Open `ObjectInserter` from repository
   - Convert content to bytes: `request.getContent().getBytes(StandardCharsets.UTF_8)` (`GitCreateContentRequest.getContent()` returns `String`)
   - Create new blob: `inserter.insert(Constants.OBJ_BLOB, contentBytes)`
   - Walk the existing tree from the tip commit, reconstructing the tree hierarchy with the new/replaced blob at `request.getPath()`. For nested paths, rebuild each parent tree.
   - Insert the new root tree: `inserter.insert(Constants.OBJ_TREE, treeFormatter)`
5. Create commit via `CommitBuilder`:
   - Set new tree, tip as parent, commit message
   - **Author/committer identity:** Use `PersonIdent("NiFi", "nifi@localhost")` as a fixed identity. The REST-based implementations delegate identity to the server (GitHub creates commits as the authenticated user), but JGit requires explicit `PersonIdent`. The NiFi user identity is available via `FlowRegistryClientConfigurationContext.getNiFiUserIdentity()` and could be used as the author name, but this is surfaced through the `AbstractGitFlowRegistryClient` which stores the user identity in the commit message (not the git author field). A fixed committer identity is the simplest correct approach.
6. Insert commit via `inserter.insert(Constants.OBJ_COMMIT, commitBuilder)`
7. `inserter.flush()`
8. Update local ref to point to new commit
9. `git.push()` with appropriate refspec to remote
10. If push fails, throw `FlowRegistryException`
11. Return new commit SHA

**Note on GPG signing:** The low-level `CommitBuilder` API does not attempt GPG signing, so the issue that the old `GitFlowPersistenceProvider` worked around (JGit reading SSH-based GPG config from the system) is avoided by design.

**`deleteContent(path, message, branch)`:**

1. Read current content from the branch tip into a byte array **before** modifying the tree (the blob remains in the object store after deletion, but reading first ensures correct ordering)
2. Same in-memory tree manipulation, but omit the blob at the given path when rebuilding the tree
3. Commit and push
4. Return pre-deletion content as `ByteArrayInputStream`

#### Thread Safety

In-memory tree manipulation has no shared mutable state per operation. Concurrent writes to the same branch are safe because:

- The optimistic concurrency check (`expectedCommitSha`) detects conflicts before committing
- The remote push will reject if the branch has advanced (non-fast-forward)
- In both cases, `FlowRegistryException` is thrown and the user retries from the UI

A `synchronized` block per branch around fetch-build-push would prevent wasted work but isn't required for correctness.

#### Path Resolution

The `REPOSITORY_PATH` property (inherited from `AbstractGitFlowRegistryClient`) allows confining flow storage to a subdirectory within the repository. The abstract class does **not** prepend this path itself — instead, it is passed to the client builder, and each `GitRepositoryClient` implementation handles path resolution internally. Following the pattern established by `GitHubRepositoryClient` and `GitLabRepositoryClient`:

- `REPOSITORY_PATH` is passed to the `NativeGitRepositoryClient` builder as a `repoPath` parameter and stored as a field.
- A private `getResolvedPath(String path)` helper prepends `repoPath` to all incoming paths: `return repoPath == null ? path : repoPath + "/" + path`.
- Every method that takes a `path`, `directory`, or `branch` parameter must call `getResolvedPath()` before performing tree walks, commit log queries, or content reads.
- `getTopLevelDirectoryNames(branch)` must start the tree walk at `repoPath` (not the repository root) when `REPOSITORY_PATH` is configured.

#### Empty Repository Handling

When the remote repository is completely empty (no commits, no branches), `git.fetch()` and `getBranches()` will return empty results. The `AbstractGitFlowRegistryClient` handles this via its default bucket bootstrap (creating `default/.keep`). When `createContent` is called on an empty repository, the `CommitBuilder` must have an empty parent list (initial commit) rather than pointing to a non-existent tip. The implementation must detect this case by checking whether the branch ref resolves to `null` after fetch.

## Dependencies

### `nifi-git-extensions` POM

| Dependency | Scope | Purpose |
|---|---|---|
| `org.apache.nifi:nifi-git-flow-registry` | compile | Abstract base, interfaces, serialization |
| `org.apache.nifi:nifi-utils` | compile | Standard NiFi utilities |
| `org.eclipse.jgit:org.eclipse.jgit` | compile | Core JGit |
| `org.eclipse.jgit:org.eclipse.jgit.ssh.apache` | compile | SSH via Apache MINA SSHD |
| `org.apache.nifi:nifi-mock` | test | NiFi test harness |

JGit version managed as a property in the parent POM, aligned with the version used in `nifi-registry` (currently 7.6.0).

### `nifi-git-nar` POM

| Dependency | Type | Purpose |
|---|---|---|
| `nifi-git-extensions` | jar | Bundled in NAR |
| `nifi-standard-shared-nar` | nar | Parent NAR (matches GitHub/GitLab pattern) |

### Assembly Registration

- `nifi-extension-bundles/pom.xml` — add `nifi-git-bundle` module
- `nifi-assembly/pom.xml` — add `nifi-git-nar` dependency

## What We Get For Free

From `AbstractGitFlowRegistryClient` (~870 lines):

- Bucket = top-level directory mapping
- Flow = `{bucketId}/{flowId}.json` file mapping
- Version = commit SHA mapping
- Deterministic JSON serialization (sorted keys, sorted collections)
- Snapshot normalization (strips instance IDs, positions, runtime fields)
- Parameter context value handling (retain/remove/ignore changes)
- Default bucket bootstrap (creates `default/.keep` on empty repos)
- `VerifiableFlowRegistryClient` implementation (UI verify button)
- Branch support plumbing
- Client lifecycle management (lazy init, invalidation on property change)

## Testing Strategy

- **`NativeGitRepositoryClientTest`** (~300-400 lines): Unit tests for all 13 `GitRepositoryClient` methods using temporary bare repos on the local filesystem as the "remote". Tests: clone on first use, fetch before read, in-memory tree creation, commit and push, optimistic concurrency rejection, SSH and HTTPS auth configuration, branch listing, directory/file enumeration, commit history, empty repository handling, initial commit on empty repo.
- **`NativeGitFlowRegistryClientTest`** (~100-150 lines): Property validation, conditional property visibility, client builder wiring, `isStorageLocationApplicable` logic.
- Integration tests against real local bare repositories provide higher confidence for the fetch-commit-push cycle than in-memory test infrastructure. Additional integration tests in `nifi-system-tests` can be added later if needed.

## Estimated Size

| File | Lines |
|---|---|
| `NativeGitRepositoryClient.java` | ~500-600 |
| `NativeGitFlowRegistryClient.java` | ~100-120 |
| `NativeGitAuthenticationType.java` | ~40 |
| `META-INF/services` file | 1 |
| `NativeGitRepositoryClientTest.java` | ~300-400 |
| `NativeGitFlowRegistryClientTest.java` | ~100-150 |
| POM files (4) + assembly registration | ~200 |
| **Total** | **~1250-1500** |
