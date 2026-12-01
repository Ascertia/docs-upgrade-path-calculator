# Upgrade Path Calculator

An interactive tool that tells customers which upgrade path to follow between two versions of an Ascertia product. It is embedded in the Ascertia product documentation and hosted from this repository with GitHub Pages.

**Live page:** https://ascertia.github.io/docs-upgrade-path-calculator/upgrade-path-calculator.html

## How it works

Ascertia products ship two kinds of release:

- **Full Release** – a complete release that contains every release published before it.
- **Regular Release** – an incremental release that is included in the next Full Release.

The calculator applies three rules:

1. **Target is a Full Release** – upgrade directly, whatever the current version.
2. **Target is a Regular Release** – if one or more Full Releases were published between the current version and the target, install the *latest* of those Full Releases first, then the target.
3. **Several Full Releases in between** – only the latest one is needed; older Full Releases are skipped because each Full Release includes everything before it.

A path therefore never has more than one intermediate step.

The page also marks versions that are out of support. They are hidden by default and can be shown with the *Include unsupported versions* checkbox; choosing one adds a warning to the result.

## Repository layout

```
docs/
  upgrade-path-calculator.html   The calculator (single self-contained page)
  adss-server.json               Release list for ADSS Server
  signinghub.json                Release list for SigningHub
  adss-webra-server.json         Release list for ADSS Web RA Server (per platform)
```

GitHub Pages publishes the `docs` folder from the `main` branch. Every push to `main` redeploys the site within about a minute.

## Updating release lists

Release data lives in the JSON files, not in the HTML. To add, remove or change a version, edit the relevant JSON file on GitHub (pencil icon), commit to `main`, and the live page picks it up on its next load.

### Simple list (ADSS Server, SigningHub)

```json
[
  { "version": "8.3.14", "type": "regular" },
  { "version": "8.4.0",  "type": "full" },
  { "version": "7.0.2",  "type": "full", "supported": false }
]
```

| Field | Values | Notes |
|---|---|---|
| `version` | `"8.4.0"`, `"8.4"`, `"2.10.2"` | Numbers separated by dots. The page adds the leading "v" when displaying it. |
| `type` | `"full"` or `"regular"` | Which kind of release this is. |
| `supported` | `true` or `false` | Optional. Omit for supported versions; set `false` for versions that are out of support. |

Order does not matter; the page sorts versions numerically. Duplicate versions are ignored.

### Per-platform list (ADSS Web RA Server)

When the first Full Release differs by platform, the file is an object whose keys are platform identifiers and whose values are simple lists:

```json
{
  "windows-mssql": [ { "version": "2.9",   "type": "full" }, ... ],
  "linux-mssql":   [ { "version": "2.9.6", "type": "full" }, ... ],
  "pgsql":         [ { "version": "2.9.7", "type": "full" }, ... ]
}
```

The page shows an extra *Platform* dropdown for such products. Display names for the keys are defined in the `VARIANT_LABELS` table near the top of the page's script; add a line there when you introduce a new key.

### Checking a file before committing

A single missing comma stops the list from loading. Paste the file into https://jsonlint.com and click *Validate* before you commit. If a list fails to load, the page shows "The release list could not be loaded" for that product.

## Adding a product

1. Create a new JSON file in `docs/` using one of the formats above.
2. Open `docs/upgrade-path-calculator.html` and add a line to the `PRODUCTS` array in the admin section at the top of the script:

   ```js
   { id: "my-product", name: "My Product", file: "my-product.json", docs: "https://docs.ascertia.com/..." }
   ```

   `docs` is the Installation Guide link shown in the note at the bottom of the page; leave it empty if there is none yet.
3. Commit both files.

## Embedding in the documentation

The documentation site (GitBook) displays the page through a custom GitBook integration that frames the live URL above and passes the reader's light or dark theme as a `?theme=` parameter. The integration's source is kept in a separate private repository; nothing in it needs to change when release lists are updated.

## Testing locally

The page fetches the JSON files, so it must be served over HTTP rather than opened as a file. From the `docs` folder:

```
python -m http.server 8000
```

Then open http://localhost:8000/upgrade-path-calculator.html.

## Exports

The result card offers *Save as image* (PNG) and *Export as PDF* (via the browser's print dialog). Both show every version between the current and target versions.

## Copyright

© Ascertia Limited 2026. All rights reserved. This repository is public so that the calculator can be hosted with GitHub Pages; it is not open-source software and no license to reuse the code or content is granted.
