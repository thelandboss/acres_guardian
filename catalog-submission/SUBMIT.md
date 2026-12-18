# Submitting ACRES Guardian to the Flipper Apps Catalog

1. Fork https://github.com/flipperdevices/flipper-application-catalog on GitHub.
2. Make a branch named `thelandboss/acres_guardian_1.6`.
3. Copy `manifest.yml` from this folder to `applications/Tools/acres_guardian/manifest.yml` in the fork. Optionally add a short `README.md` beside it.
4. Open a pull request to the catalog repo and fill in the PR template. Review usually takes 1 to 2 business days; answer the team within 14 days.
5. For an update, raise `fap_version` in `application.fam`, commit, and put the new commit id in `commit_sha`.

Before opening the PR, check that `ufbt build` works on the latest Release firmware, and that the catalog's `tools/bundle.py manifest.yml bundle.zip` passes.
