# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/DJM-Rec-for-Android` on `main`, starting from
commit `c17ba5b8cc19c9c3522174f6c1b089aeb2c9c08f` and tree `c51dfa8a4d9bb1423d8ae4ea26265d7d2f7052bb`. It belongs to the
repositories-with-open-PRs cohort; no assertion that every current PR is
conflict-free is made.

This maintenance caller applies only to this Android recorder fork. USB/audio routing, native libraries, hardware support claims, permissions, storage, signing configuration, version properties and releases retain their existing scope. No recording, mixer, camera, stream endpoint, signing key or Android application is accessed. This has no user-facing or hardware behavior change, so the application changelog/version is not advanced.

Both central references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`. The caller grants
only `contents: read` and `pull-requests: read`, with no local checkout, steps
or inherited secrets. The shared job checks out its fixed central source
without persisted credentials, reads current metadata and may acquire bounded
public Git objects to prepare at most two isolated proposals within 12 minutes.
Repository writes, PR publication, merging, model execution and automatic
consumer acceptance remain outside that authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The three reconciliation workflow
names are excluded from self-triggering. Serial GitHub concurrency may coalesce
pending events and does not promise a separate run for every event.

## Ownership and source validation

Complete current open-PR file inventories were checked: #4 (`17a85e036844`). None of the prepared
paths overlaps them. Existing workflows, native source, settings, required checks
and scientific or data controls are preserved.

Preparation used only exact root/GitHub/workflow tree metadata and the small
applicable text files. Native Git independently reconstructed every changed
ancestor's original tree identity before creating the scoped maintenance tree.
Unchanged subtree and blob identities are retained without acquiring their
payloads. This is a bounded source view, not a complete working checkout.

The caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1. Exact
canonical-source/caller checks retain the same 16 rejected source, permission,
execution, checkout, timeout and event-boundary negative controls. The
prepared files passed the existing pinned Gitleaks 8.30.1 staged scanner in a
disposable source view, using the unchanged shared configuration. Repository
ignore files and inline allowances cannot waive that check. This does not
claim full-history privacy or native application-suite qualification.

CONTRIBUTING.md requires ./gradlew lintDebug and ./gradlew testDebugUnitTest before submission; Android CI additionally runs assembleDebug with JDK 17, NDK 26.1.10909125 and CMake 3.22.1. The current environment has no sdkmanager or configured Android SDK, and those application checks were not run or replaced. Their actual native CI results remain an integration prerequisite. Physical mixer/device validation and signed release builds were not performed or claimed.

## Integration and rollback

- [x] Prepare the scoped source change and exact tree/file evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream contribution, local-computer
installation, runtime migration, data release or additional authority is implied.

## Applicable source context

- [README.md](https://github.com/edithatogo/DJM-Rec-for-Android/blob/c17ba5b8cc19c9c3522174f6c1b089aeb2c9c08f/README.md)
- [CONTRIBUTING.md](https://github.com/edithatogo/DJM-Rec-for-Android/blob/c17ba5b8cc19c9c3522174f6c1b089aeb2c9c08f/CONTRIBUTING.md)
- [CHANGELOG.md](https://github.com/edithatogo/DJM-Rec-for-Android/blob/c17ba5b8cc19c9c3522174f6c1b089aeb2c9c08f/CHANGELOG.md)
- [.github/pull_request_template.md](https://github.com/edithatogo/DJM-Rec-for-Android/blob/c17ba5b8cc19c9c3522174f6c1b089aeb2c9c08f/.github/pull_request_template.md)
- [build.gradle.kts](https://github.com/edithatogo/DJM-Rec-for-Android/blob/c17ba5b8cc19c9c3522174f6c1b089aeb2c9c08f/build.gradle.kts)
- [.github/workflows/ci.yml](https://github.com/edithatogo/DJM-Rec-for-Android/blob/c17ba5b8cc19c9c3522174f6c1b089aeb2c9c08f/.github/workflows/ci.yml)
- [.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/DJM-Rec-for-Android/blob/c17ba5b8cc19c9c3522174f6c1b089aeb2c9c08f/.github/workflows/privacy-secrets.yml)
