# Security review

Review date: 2026-12-10. VizWave is a desktop audio-visualization application; this repository distributes its releases rather than its application source. The review covered the current README, all three commits reachable from the advertised branches and tags (including both historical README versions), release descriptions for v1.0.0–v1.0.2, and their published FFmpeg build scripts.

## Findings

| ID | Severity | Title | File:line or release | Description | Recommended fix |
|---|---|---|---|---|---|
| SR-01 | Medium | Unsigned Windows installer | `README.md:19-23`; [v1.0.2 release](https://github.com/karalicn/com.x-doo.vizwave-releases/releases/tag/v1.0.2) | The README and all three release descriptions state that the installer is not code-signed and instruct users to bypass SmartScreen. A SHA-256 hash on the same release page detects accidental corruption but does not independently authenticate the publisher if that page and the download are compromised. | Sign installers with a protected code-signing key and timestamp the signatures; instruct users to verify the publisher rather than bypass security warnings. Publish authenticated checksums through an independent trusted channel. |
| SR-02 | Medium | Build downloads lack integrity verification | [v1.0.2 `build-ffmpeg-lgpl.sh`:43-48, 70-72](https://github.com/karalicn/com.x-doo.vizwave-releases/releases/download/v1.0.2/build-ffmpeg-lgpl.sh); [v1.0.0 script:29-31](https://github.com/karalicn/com.x-doo.vizwave-releases/releases/download/v1.0.0/build-ffmpeg-lgpl.sh) | The scripts fetch and extract FFmpeg without checking a pinned digest or signature; v1.0.1 and v1.0.2 do the same for Linux codec sources before building them. HTTPS protects transport, but a compromised upstream or changed tag could supply malicious build code. Existing source directories are also reused without verification. This is a risk in the published build process, not evidence that shipped binaries were compromised. | Verify pinned, independently obtained checksums or trusted signatures before extraction and compilation; build in clean directories and fail on verification errors. |

## Secrets in git history

None found in the accessible Git history. Both historical tracked blobs were inspected, along with tracked paths and commit messages; no credential files or values were identified. This does not establish that inaccessible refs, external assets, or other repositories contain no secrets.

## Not reviewed / limitations

- The application source, build infrastructure, configuration, dependency manifests, and runtime behavior are not present in the Git history. Authentication, authorization, injection, mobile configuration, personal-data handling, and actual binary behavior therefore could not be assessed.
- Release metadata and the three FFmpeg build scripts were reviewed, but installers, the FFmpeg source archive, and other binary contents were not inspected or executed. The scripts' relationship to the actual shipped builds was not independently verified.
- The release descriptions identify FFmpeg 8.0. [CVE-2025-69693](https://github.com/advisories/GHSA-h8p2-x23p-rfv3) affects its RV60 decoder, but the reviewed scripts disable everything and do not enable that decoder. Actual binary configuration and other applicable advisories were not exhaustively verified, so this is not reported as a confirmed application vulnerability.
- Git history was unshallowed and all advertised branches and tags were inspected; deleted or otherwise inaccessible refs cannot be ruled out. GitHub secret-scanning alerts were unavailable due to access permissions.
