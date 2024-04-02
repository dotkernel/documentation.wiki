# How to write package documentation

Each DotKernel project/package must have the following:
* directory `docs/book`, with the following structure:
  * one file - `index.md` - that should be a short introduction or include the package's readme file (using `../../README.md`)
  * one directory for each supported version (`v1`, `v2`, `v3`, `v4`, `v5` etc). On each branch, `docs/book` should contain diretories up to the branch's own version - example, package where version `4.0` and `5.0` are supported:
    * branch `5.0` should contain `docs/book/v5` and `docs/book/v4`
    * branch `4.0` should contain only `docs/book/v4`
* file `.github/workflows/docs-build.yml` - GA file wth documentation build instructions
* file `mkdocs.yml` - documentation builder config file in which you need to modify the following:
  * `extra`.`current_version` - current version of the package (example: `v5`)
  * `extra`.`versions` - list with the supported versions of the package
  * `nav` - menu displayed on the documentation pages:
    * list of supported versions, starting from the newest to the oldest version (`v5`, `v4`)
    * under each version, add a list with your doc files, with the following structure:
      * key is link name (example: `Overview`)
      * value is the doc file path (example: `v5/overview.md`)
    * if you want to create a submenu item, then the value of the key should be another list
    * if link name contains spaces, you need to surround it with double quotes (example: "Inject repositories")
  * `site_name` - project/package name (example: `dot-annotated-services`)
  * `site_description` - project package description (example: `"DotKernel's dependency injection service"` - mind the doublue quotes)
  * `repo_url` - project/package GitHub repository URL (example: `"https://github.com/dotkernel/dot-annotated-services"` - mind the double quotes)

You can use https://github.com/dotkernel/dot-annotated-services as a guide for file/directory/content structure.