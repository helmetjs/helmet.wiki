When releasing a new sub-package, make sure to:

* Update all dependencies, including `devDependencies`. Use `npm outdated` to see which ones are out of date
* Make sure `npm audit` is all quiet
* Run `helmetcheck` (maintainer's note: this tool is currently private)
* Run `npm test`
* Update `README.md` any relevant changes
* Update `CHANGELOG.md` with any relevant changes; make sure to update the "Unreleased" header
* Check `npm pack --dry-run`
* `npm version major/minor/patch`, `git push origin master --tags`
* Await a green build from Travis
* `npm publish`

Once the sub-package is released:

* Update all dependencies of `helmet`, including `devDependencies`
* Make sure `npm audit` is all quiet
* Run `npm test`
* Update `CHANGELOG.md` and `README.md` with any relevant changes
* Check `npm pack --dry-run`
* `npm version major/minor/patch`, `git push origin master --tags`
* Await a green build from Travis
* `npm publish`
* Update `helmetjs.github.io` with any relevant changes