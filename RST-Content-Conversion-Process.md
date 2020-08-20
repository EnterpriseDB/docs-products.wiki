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