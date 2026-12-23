# scCCVGBen cards: publishing repository

This repository publishes <https://peterponyu.github.io/scccvgben-next/>: the 200 single-cell data sets of the scCCVGBen
benchmark on one screen, with its methods and metrics.

The source is the folder `webapp/` of [PeterPonyu/scCCVGBen](https://github.com/PeterPonyu/scCCVGBen). That repository also
publishes the atlas, <https://peterponyu.github.io/scCCVGBen/>, which shows the same records as a reference book.

## Publish a new version

1. Commit the change to `main` of `PeterPonyu/scCCVGBen` and copy the full commit SHA.
2. Write the SHA into `.github/approved-scCCVGBen-source-shas.txt` and into `approvedSource` in
   `scripts/check-pages-workflow.mjs`.
3. Run the checks:

   ```bash
   node scripts/check-pages-workflow.mjs
   node scripts/check-pages-workflow.mjs --self-test
   node scripts/validate-approved-source.mjs --self-test
   ```

4. Commit to `gh-pages`, then start the workflow "Deploy scCCVGBen GitHub Pages" by hand with the same SHA.

The workflow checks out that commit, runs the type check, the build and the page check of `webapp/`, and publishes
`webapp/out`. It needs no token of another repository. The branch `earlier-site` holds the site as it was in December 2026;
the workflow puts it under `earlier/`.

The HTML pages and `_next/` in this branch are an older build and are not published.
