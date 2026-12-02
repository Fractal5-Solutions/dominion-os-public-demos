# Dominion OS — Free Browser Demonstrations

Explore fictional Business and Politics missions from Fractal5 Solutions. These self-contained HTML demonstrations run in a modern browser and work offline after download. No account or installation is required.

## Choose a Demo

| File | Starting Scenario |
| --- | --- |
| [Dominion Business](./Dominion-OS-Business-Demo.html) | Business |
| [Dominion Politics](./Dominion-OS-Politics-Demo.html) | Politics |
| [Business + Politics Collection](./Dominion-OS-Business-Politics-Demos.html) | Business |

All three files include both scenarios. Use the Business and Politics controls inside the demonstration to switch between them.

Approvals, actions, workstreams and receipts are illustrative. The demonstrations do not connect to live business systems, call a model service, upload files or perform production actions.

## Open Offline

Download one HTML file and open it in a modern browser. If the browser opens the hosted file instead of saving it, use Save Page. The file contains the styles and interaction code it needs.

## Verify the Files

`SHA256SUMS` contains the hashes of the public content files, excluding the checksum file itself. From this directory on a system with `sha256sum`, run:

```sh
sha256sum --check SHA256SUMS
```

On Windows, use `Get-FileHash -Algorithm SHA256` for a downloaded file and compare its result with `SHA256SUMS`.

## GitHub Pages Setup

This export uses relative links and does not depend on a particular repository name or custom domain.

1. Place this exact export in a new repository with a `main` default branch.
2. In **Settings → Pages**, choose **GitHub Actions** as the build and deployment source.
3. Allow the included workflow and official GitHub Actions under the repository's Actions settings.
4. Open **Actions → Publish Reviewed Demos → Run workflow**, select `main`, and run it.
5. Use the deployment URL returned by the workflow. Open each demo and test its download.

Publication is manual. The workflow does not run on a push or pull request. It accepts only the listed export files, verifies the public-content checksums and uploads a dedicated directory containing the seven public files. The deployment job uses GitHub's `github-pages` environment and its standard Pages identity permissions; no custom credentials are required.

If you change public content, review the changes and regenerate `SHA256SUMS` for exactly these six files before committing:

```sh
sha256sum .nojekyll Dominion-OS-Business-Demo.html Dominion-OS-Business-Politics-Demos.html Dominion-OS-Politics-Demo.html README.md index.html > SHA256SUMS
```

The workflow file is repository configuration and is excluded from the deployed Pages artifact. HTML, CSS and JavaScript delivered to a browser remain readable by that browser's user.
