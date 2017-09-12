* Make sure that you checked out the version you want to release, and that it has been pushed to the repository.
* Check the changes to the master since the last release, and make a list of them. You will need this to write the release notes.
* First we tag the release and push it to GitHub. As our releases correspond more to snapshots than to changes in functionality, we use the date as version number, and the format is YYYY-MM-DD.
```sh
$ git tag -a YYYY-MM-DD -m "Tagging version YYYY-MM-DD"
$ git push --tags
```
* Next we create the zip distribution: `cd` to the root folder of the project and execute the following commands.
```sh
$ make clear
$ make dist
```
* Go to the GitHub releases section, and click on the 'draft a new release'-link, and enter the following data:
  * Tag version: YYYY-MM-DD (You should get the message that this is an existing tag)
  * Release title: Version YYYY-MM-DD
  * Description: add the list of changes as an unordered list. List any bug fixes, the main new graphs, the main new invariants, and the main new properties. You can bundle the new graphs, invariants, and properties under the same bullet point respectively.
  * Add the `objects-invariants-properties.zip` file from the dist folder in the binaries section.
* Finally you have to provide the correct URL for the website. Update the variable `latestrelease` in [_config.yml](https://github.com/math1um/objects-invariants-properties/blob/gh-pages/_config.yml)