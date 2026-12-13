Climate state dashboard archival release v1.0.0

Creator: John Matthew Nicklas, Brown University
ORCID: https://orcid.org/0000-0001-6750-8085

This release preserves the website and bundled data from deployed commit
7179bc8cb8a35e5c1e640824ce4f68010444785e, dated 2 November 2026.
It adds archival documentation, citation metadata and a license for the
original dashboard code. No application, figure or numerical-data changes
were made for this archival release. Observations extend through 2025.

Repository: https://github.com/jnickla1/climate-state-dashboard
Live website: https://jnickla1.github.io/climate-state-dashboard/
Related preprint: https://doi.org/10.5194/essd-2025-825
Related model-input archive: https://doi.org/10.5281/zenodo.23568301

RUNNING THE ARCHIVED WEBSITE

1. Extract the release ZIP into a directory.
2. Open a terminal in the directory containing index.html.
3. With Python 3 installed, run:

   python3 -m http.server 8000 --bind 127.0.0.1

4. Open http://127.0.0.1:8000/ in a modern web browser.
5. Stop the local server with Ctrl-C when finished.

Use a local HTTP server rather than opening index.html as a file: browsers
can block the site's JSON fetches under file://. Python is only a convenient
static file server; any equivalent local HTTP server may be used.

The JavaScript, Plotly plotting library, language resources, data downloads
and figures are bundled. Bibliographic links point to external websites;
those destinations are not part of this archive. This is an archive of the
interactive static website, not a snapshot of the external pages it cites.
It does not replace the separate analysis-code or model-input archives.

CONTENTS

index.html, styles.css and JavaScript files: dashboard interface and logic.
assets/data/: displayed estimates, uncertainty data and CSV/JSON downloads.
assets/figures/: downloadable figures and the figure manifest.
i18n/: language resources and translation documentation.
vendor/plotly.min.js: bundled Plotly.js 3.1.0, with its existing license notice.
assets/data/method_references.json: method descriptions and references.

LICENSING AND ATTRIBUTION

The original dashboard code and documentation by John Matthew Nicklas are
licensed under MIT; see LICENSE. This grant does not change the rights in
third-party libraries, underlying scientific datasets or figures.
The bundled Plotly.js identifies itself as MIT licensed, copyright
2012-2025 Plotly, Inc.; retain its existing notice when redistributing it.
Scientific data and figures should retain their method and source citations;
consult the linked paper, method references and source records for their
provenance and applicable terms.

CITATION

After publication, cite the version-specific Zenodo DOI for this release,
with creator John Matthew Nicklas, title Climate state dashboard, version
v1.0.0 and the year of publication. No DOI is claimed before Zenodo has
published the archive. The live website may evolve after this fixed release.
