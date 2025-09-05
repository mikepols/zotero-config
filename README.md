# Zotero

Whenever you work on a research project, you are bound to read a lot of papers. A few papers turn into a dozen papers, and before you realize you need to keep track of over a hundred papers. Reference managers can help you make this task substantially less daunting. Zotero is an open-source reference manager that works very well if you need to organize a large library of papers. Moreover, if the basic functionality does not suit you, it can be expanded through plugins.

# Setting up

## Basics

If you just want to use Zotero, download it from the [website](https://www.zotero.org/download). Follow the installation instructions, and create and account and connect it to Zotero `[Edit > Settings > Sync]`. You can now add references through PDFs, entering DOIs, or manually adding them. Alternatively, one can install a browser extension called Zotero Connector to add papers to automatically add papers through the browser.

## Advanced

### No snapshots

If you do not want snapshots of web pages to be saved upon use of the browser extension, this can be switched off in the settings; `[Edit > Settings > General > Automatically take snapshots when creating items from webpages]`.

### External storage

By default Zotero will store all papers in the online storage provided with any Zotero account. However, this storage is limited to 300 MB and any library of a reasonable size will quickly exceed this storage limit. If you have another online storage available, you can set up Zotero to use this.

To do so, Zotero requires the ZotMoov plugin which can be downloaded from its [repository](https://github.com/wileyyugioh/zotmoov). Once installed `[Tools > Plugins > ⚙️ > Install Plugin From File...]` it should be configured so that it automatically moves files to the personal (cloud) directory under `[Edit > Settings > ZotMoov > Directory to Move/Copy Files To]` to `path/to/folder`, while also setting `[Other Settings > File Behavior > Move]`.

To ensure that Zotero properly functions with this set up, it has to be switched to a relative path. This is done under `[Edit > Settings > Advanced > Linked Attachment Base Directory]` which should be set to the same `path/to/folder`.

### File renaming

To properly sort your library of papers, it is typically advised to use a common naming system for all linked files. Zotero offers a way to rename all files according to a specific set of formatting rules, that can be enabled with `[Edit > Settings > File Renaming > Rename linked files]`. The filename format can be changed `[Edit > Settings > File Renaming > Customize Filename Format]` using the conventions found [here](https://www.zotero.org/support/file_renaming).

For my own library of papers, I use the following format:
```
{{ if {{ authorsCount > 2 }} }}
{{ authors max="1" suffix="-et-al" case="lower" }}
{{ else }}
{{ authors join="-and-" case="lower"}}
{{ endif }}
{{ year prefix="-" suffix="-" }}
{{ title truncate="100" case="hyphen" }}
```
which formats the names of PDF-files as: `pols-et-al-2025-chiral-phonons-in-2d-halide-perovskites.pdf`.

### Source files from folder

It occasionally happens that the paper is not automatically downloaded and attached to your entry in Zotero. To fix this, we can allow ZotMoov to source the most recent file from a directory, for example `Downloads`. To enable this, we set the right path for this `[Edit > Settings > ZotMoov > Advanced Options > Enable Attach New File]` with the directory set to `path/to/downloads`.

