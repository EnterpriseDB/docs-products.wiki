## Preparing file sets

Prepare files for conversion outside of the main project. File sets to be converted should be in the following format, otherwise the conversion scripts will encounter errors:

```
.
├── fileset_3.5
│   └── index.rst
│   └── images/
├── another_fileset_5.4
│   └── index.rst
│   └── images/
```

* Copy all file sets to be converted to `content/` at the root of the project.
* Start the development server, if it isn't running already: `gatsby develop`

## Converting from RST to MDX

* `yarn convert` will kick off the processing scripts.
* Converted content will appear inside `content_build`

Converted files should then be copied outside of the project folder. Post conversion tasks are required.

## Post Conversion Tasks

The system expects our file sets to be in a particular format, for example:
```
├── epas
│   └── 12
│       ├── 01_epas_inst_linux/
│       ├── 02_epas_inst_windows/
│       ├── 03_epas_upgrade_guide/
│       ├── 04_epas_compat_reference/
│       ├── 05_epas_compat_bip_guide/
│       ├── 06_epas_compat_ora_dev_guide/
│       ├── 07_epas_compat_tools_guide/
│       ├── 08_ecpgplus_guide/
│       ├── 09_language_pack/
│       ├── 10_epas_guide/
│       ├── 11_edb_plus/
│       └── index.mdx
```

Therefore, you will need to create a folder structure such as `product_name/12/`

Once all document sets are nested under their version numbers and product name, you can move them to `docs/` at the root of the project.

## Testing

Ensure that your development environment is running, then navigate to `http://localhost:8000/product_name/ver` in the browser.

If you encounter a 404, it's likely that a valid `index.mdx` is missing from your document set. A valid `index.mdx` should look like this:

```
---
navTitle: Ark Platform
title: EDB Postgres Ark Platform
---

EDB Ark automatically provisions EDB Postgres ...
```

If there are HTML tags in the Frontmatter, remove them, save and reload the page.

## Optimising the reading experience

The majority of source content contains blank title pages, and introduction section and a conclusion. As our medium is the web, we need to remove superfluous and low value content. Presenting users with pages with nothing more than a title is sub optimal.

* If a document set's `index.mdx` is merely a title, delete it and rename the next adjacent file (usually `_introduction.mdx`)
* The `navTitle:` Frontmatter value is important. This is how the document is named in the left hand navigation. We want titles to be descriptive and to the point as well as being easy to scan.
* Preprending "EDB Postgres" to every document title is suboptimal. It makes the titles run long and makes it harder for users to scan.