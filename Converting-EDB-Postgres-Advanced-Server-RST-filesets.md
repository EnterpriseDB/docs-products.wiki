## Prep EPAS Files

Note: This is a one way process. Conversion requires manual manipulation of Frontmatter values each time a document set is converted then ingested into Gatsby.

### Obtain Document Sets

* `git pull origin master` from scm.enterprisedb.com/git/DOCUMENTS
* Remove all copies of `_static`, `_build` and `_templates`
* Remove `theme` directories
* Remove `conf.py`, `Makefile`, `make.bat`

Move set to `content/` to perform conversion
```
├── epas_compat_bip_guide
├── epas_compat_cat_views
├── epas_compat_ora_dev_guide
├── epas_compat_reference
├── epas_compat_spl
├── epas_compat_sql
├── epas_compat_table_partitioning
├── epas_compat_tools_guide
├── epas_guide
├── epas_inst_linux
├── epas_inst_linux_beta
├── epas_inst_windows
├── epas_inst_windows_beta
├── epas_qs_linux_7
├── epas_qs_linux_8
├── epas_rel_notes
├── epas_security_guide
└── epas_upgrade_guide
```

`yarn convert`

Successfully converted document sets will then appear in `content_build/`

Manual renaming of directories is then required:

```
├── 01_epas_inst_linux
├── 02_epas_inst_windows
├── 03_epas_upgrade_guide
├── 04_epas_compat_reference
├── 05_epas_compat_bip_guide
├── 06_epas_compat_ora_dev_guide
├── 07_epas_compat_tools_guide
├── 08_ecpgplus_guide
├── 09_language_pack
├── 10_epas_guide
├── 11_edb_plus
└── index.mdx
```

Move extra sets out of `content/`

Check console output for errors.

If a product's `index.js` file is reporting that `Link Missing! Check left-navs.js` it's likely that a document set hasn't been ingested properly, due to syntax issues. Traverse the menu, note the numeric prefixes of the document sets. In this instance, `07_epas_compat_tools_guide` was missing, therefore, that's why the error is displaying.

In the first instance, check the Frontmatter content of the `index.mdx` file. If there are HTML tags in there, remove them and see if the set builds.

If errors continue, use the find function to search your terminal output. Javascript output can become mangled with spaces being added. In this instance, I had to search for `/epas/12/07_` to find anything meaningful.

```
02_edb_loader.mdx: unknown: Expected corresponding JSX closing tag for <span> (1212:290)
```

`EDB*Loader` `->` `EDB Loader`
`EDB*Wrap` `->` `EDB Wrap`
`EDB*Plus` `->` `EDB Plus`

Fix italics appearing between instances of the product name


## Fix frontmatter

* Add meaningful, short `navTitle` values

`01_epas_inst_linux` — `mv 01_introduction` -> `index.mdx`

`index.mdx` is often blank, removing it and making the next sequential document is more valuable

`10_epas_guide` is a complicated structure. Moving the index of the introduction section to root made the most sense.
