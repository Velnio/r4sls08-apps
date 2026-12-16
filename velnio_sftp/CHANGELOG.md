# Changelog

## 0.1.12 — 2026-12-17

- Bundle Velnio SFTP 0.1.8 with protected Supervisor full backups for
  eligible automatic jobs, including SSL and local app sources.
- Record the verified private amd64 and arm64 image digests.

## 0.1.11 — 2026-12-16

- Bundle integration 0.1.7 for the first backup after a restart on Core
  2026.12.x and signed creation times for verified encrypted backup streams.
- Restart Core once after updating from integration 0.1.6.

## 0.1.10 — 2026-12-16

- Preview reports no Core restart for matching managed or manual installations.
  Changed files still require a restart even at the same integration version.
- Keep the integration 0.1.6 archive and record both tested image digests.

## 0.1.9 — 2026-12-16

- Support stable Core 2026.12.x patches in the installer while retaining
  2026.9.3 and 2026.10.1. Require one exact Core version across each update.
- Keep the same integration 0.1.6 payload and manual startup settings.
- Record the qualified AMD64 and ARM64 images in `image-digests.json`.

## 0.1.8 — 2026-12-16

- Bundle integration 0.1.6 for stable Home Assistant Core 2026.12.x patches.
  Existing and new destinations use the same compatibility check.
- Keep the installer Core profile, permissions and manual startup unchanged.
- Record the tested private images and release evidence in `image-digests.json`.

## 0.1.7 — 2026-12-05

- Bundle integration 0.1.5. Compatible stable Supervisor releases can create
  backups when the native job passes the runtime checks.
- Pin the privately published images and release evidence in `image-digests.json`.

## 0.1.6 — 2026-11-24

- Bundle integration 0.1.4 with native backup support for Supervisor
  2026.11.0 and a HA Repairs warning when Supervisor is unsupported.
- Publish the private AMD64 and ARM64 images qualified in release run
  45399113633. The immutable index and platform digests are recorded in
  `image-digests.json`.
- Keep manual start, status-only defaults and the registered app permissions.

## 0.1.4 — 2026-11-08

- Publish catalog metadata for the qualified private app 0.1.4 image, bundling
  integration 0.1.3 from source `127d3c664b4a54bcb2918c3004603e7ecde3b0ec`.
- Allow an already-bound integration to load while its SFTP receiver is
  unavailable, with local protected-key and trust validation. Enrollment and
  transfer host verification remain enforced.
- Record immutable index, platform and config digests in `image-digests.json`.
  Both architectures passed isolated smoke. The original release workflow
  failed its final identity verifier; the corrected verifier subsequently
  qualified the existing images locally without rebuilding or retagging.
- Preserve manual start, status-only defaults and existing permissions.
  Catalog publication does not update Home Assistant or prove backup delivery.

## 0.1.3 — 2026-10-25

- Bundle integration 0.1.3: reject short or oversized backup streams before
  archive publication. Carry interrupted upload/delete recovery while refusing
  foreign archives and conflicting metadata.
- Include eight PNG brand assets in the closed nineteen-file payload. Qualify
  updates from reconstructed legacy eleven-file managed receipts on both image
  architectures, preserving old bytes and protected state with one restart and
  an unchanged CURRENT no-op.
- Publish the private image after exact linux/amd64 and linux/arm64 smoke.
  Release run `40240525760` matches published configs to those tested images;
  immutable index:
  `sha256:b13bb590cb7d74ebc05e325b44a2a133b42723095e331e0fe7aa6153b60a6265`.
- Catalog metadata performs no Home Assistant deployment. New native key,
  rotation and exact Recorder recovery acceptance remain separate; earlier
  native app 0.1.2/integration 0.1.1 evidence remains historical.

## 0.1.2 — 2026-10-18

- Store retained transaction payloads outside `custom_components` so Core cannot
  discover an old copy as a duplicate `velnio_sftp` integration. New transactions
  use schema 2 journals and owner-only staging directories on the destination
  filesystem.
- Classify schema 1 legacy state read-only. Duplicate-domain remnants and
  unresolved transactions require operator reconciliation; no automatic legacy
  cleanup or retry is performed.
- Correct the installer defect found during the 0.1.1 pilot, which required
  operator recovery. Keep integration 0.1.1 and its immutable payload unchanged.
- Private multiarch release run `39152186344` verifies private package visibility
  and exact smoked linux/amd64 and linux/arm64 configs. Immutable index digest:
  `sha256:f702bb254fe3bacb21fe4e14fc16f3b479901008c7cd2d0f966a2a766cb182fd`. Source: `3329df5e35178e37ff9bbd2d891faa184a976bcb`,
  tag `sftp-app-v0.1.2`.
- Catalog metadata publication performs no Home Assistant deployment. Live 0.1.2
  upgrade and restore qualification remain separate.

## 0.1.1 — 2026-10-18

- Bundle integration 0.1.1 with the reviewed lifecycle correction: register the
  backup-agent listener synchronously and defer discovery refresh until the
  config entry reaches the loaded state.
- Pin the immutable integration source and reproducible ZIP checksum. Preserve
  the existing private-image, Core-build and exact smoked-image release gates.
- Publish the private 0.1.1 image after isolated install/update qualification on
  amd64 and arm64. Release run `39143509215`
  verified private visibility and the exact smoked platform configs. Multiarch
  digest: `sha256:de630a2bd0bfb98d84f3db6b75a9c9b0b0fa8cb070ef83b56a82440b94fc955e`.
- The initial metadata-only publication did not deploy to Home Assistant. A
  later 0.1.1 pilot exposed the retained-payload defect described above and
  required operator recovery. Publication did not change SMB or monitoring.

## 0.1.0 — 2026-10-17

- Separate one-shot app for installation and updates of the native Velnio SFTP
  integration 0.1.0.
- Read-only default status and preview until an explicit Core restart is enabled.
- Verified bundled payload, fixed component scope and supported Core-build gate.
- Existing exact installation adoption; edited/newer versions and unresolved
  transactions fail closed.

At the 0.1.0 release, the private multiarch image passed isolated atomic
install/update qualification on amd64 and arm64. A real encrypted configuration
backup through the native integration passed transfer/readback and existing
recovery-secret verification. The installer app had not yet been deployed to
Home Assistant at that release. The later 0.1.1 pilot and required recovery are
recorded above. Restore remains separately unqualified.
