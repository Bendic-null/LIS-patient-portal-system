# LIS Patient Portal

A bilingual, read-only laboratory report demo built with Flet. Switch between English and Bisaya to follow a sample through testing, view a released blood count and read general guidance for discussing the report with a physician.

[Open the GitHub Pages demo](https://bendic-null.github.io/LIS-patient-portal-system/) · [Run locally and try the sample accounts](lis_patient_mobile/README.md) · [Browse the app](lis_patient_mobile/)

Choose either demo record on the login screen, then select **View report**. Registration `1001` has a released report and `1002` is still processing.

**Fictional data only.** The static app runs in the browser. Visitors can inspect all bundled data and the simulated verification logic. Never put real patient information, credentials or private files in the app.

## Publishing

Under **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**. On a push to `main`, [Deploy Flet to GitHub Pages](.github/workflows/deploy-pages.yml) tests and builds the app in `lis_patient_mobile/` and publishes only `lis_patient_mobile/build/web/`. To redeploy, select **Actions → Deploy Flet to GitHub Pages → Run workflow** on `main`.

The workflow derives the project path from the repository name. This site uses `/LIS-patient-portal-system/` and hash routing. Keep generated files out of Git. See the [local build instructions](lis_patient_mobile/README.md#static-web-build) to reproduce the artifact.
