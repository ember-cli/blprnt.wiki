## Hooks overview
Blueprint should provide several hooks to allow blueprint authors to do things like:
* Lookup and install other blueprints
* AST transforms on generated files
* Use custom fileMap tokens

Other hooks should allow projects that implement blueprint to do things like:
* Add ui output (made pluggable with addons)
* Perform a dry-run of the install
* Perform environment specific operations

## List of hooks

# install
* beforeInstall
* afterInstall
* beforeWriteFile
* beforeOverwriteFile
* afterSkipFile
* afterWriteFile


# uninstall
* beforeUninstall
* afterUninstall
* beforeRemoveFile
* afterRemoveFile

# Other
* fileMapTokens

## Questions
* Should we provide a separate set of hooks for projects (like ui output) and another for blueprint authors?