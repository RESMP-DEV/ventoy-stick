<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/ventoy-stick

## What matters

- A change to `stick/provision/bootstrap.sh` keeps provisioning free of interactive input on the target and withholds the completion marker while any stand-up step fails.
- A change to the installer seed keeps everything the installer needs inside the seed, because a Ventoy boot reads the stick read-only.
- A change that adds a profile keeps profiles, real router configs, policy files, generated seeds, binaries, and ISOs out of the repository.
- A change to `tools/sync-stick.sh` keeps it exFAT-safe and keeps the manifest hash.

## Blocking

- A change that commits a profile, a real router config, a generated seed, a binary, or an ISO.
- A change that lets `provision-retry.service` write the completion marker while a stand-up step fails.
- A change that adds an interactive prompt to `stick/provision/bootstrap.sh`.

## Accepted

- Accepted: the stick carries an unencrypted secrets bundle per profile, an explicit owner decision documented in `stick/README.md`; a lost stick means rotating those credentials.
- Accepted: only three steps stay manual by design: authorizing the ZeroTier node in ZeroTier Central, re-establishing control-machine trust, and optional extras (`BRINGUP.md`).

## Severity calibration

- **critical:** A secret, password hash, or credential committed, or a target marked complete while a stand-up step failed.
- **high:** The read-only-stick constraint or the retry-until-pass contract is broken.
- **medium:** A missing `shellcheck` or Docker test run for the changed script.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `shellcheck -S warning stick/provision/bootstrap.sh tools/*.sh` passes, with its exit code in the PR body.
- `python3 tools/tests/test_bootstrap.py` and `python3 tools/tests/test_latehook.py` pass in the Docker test image.

<!-- Tool settings live in .openrabbit.yaml under reviews.tools, never in this file. -->
