# Introduction
The WUF process calls for WUF components to be published manually. This is a request to for the WUF CD/CI pipeline to publish new and changed WUF components 

# Background

This is a package management enhancement. Our challenge is to automate the publication of the WUF packages, all residing in the same repository, a.k.a  a mono repository. There are a number of moving parts collaborating for this to work, with one of them, Lerna, giving us headaches.
* [npm](https://docs.npmjs.com/): it is the package manager grand-daddy; it is not used very much except for the packages.json file, its scripts, and their lifecycle;
* [yarn](https://yarnpkg.com/en/): built by former npm team members with the intention to add functionality and increase speed over npm. Its dependency management is still superior to npm’s and used by lerna, the other big player;
* [lerna](https://github.com/lerna/lerna): a tool to support complex mono repositories with many packages;

# Approach
* We will use [yarn](https://yarnpkg.com/en/) to run scripts, and perform dependency management. Therefore, we will use commands like `yard add <package-name>` instead of `npm install`; also, the command `$ yarn list | grep @anviltech` will give us a list of all the internal package dependencies;
* We will use the `npm lifecycle events` and `scripts` to ensure we build and ready for deployment all packages about to be published; specifically, we will intercept the `prepublish` for each of the packages to be built:
  * `prepublish": "yarn packagr`,
* We will use [lerna](https://github.com/lerna/lerna) to publish the packages with versions not yet present in the registry; the `lerna changed` command will let us know the list of packages that might be published; the `lerna diff` command will let us know all the packages that changed and show us the diffs; interestingly, `lerna changed` provides a superset of the changed packages, also including packages that depend of the changed packages:

Workflow
The basic workflow is, o = optional step:
* Work on your packages;
* `o` Find out the repo packages that `lerna` knows about: `$ lerna ls -l`;
* `o` Find out the dependencies between the `@anviltech` packages: `$ yarn list | grep @anviltech`;
* Find out the latest version of all `@anviltech` packages in the registry: `$ npm search @anviltech --json | json -a name version`;
* Find out what packages changed locally: `$ lerna changed`;
* Update the packages' `package.version` using one of the two methods below;
  * Manually;
  * Using lerna version;
* Issue a pull request ... the changed packages will be published;

## Find out the repo packages that lerna knows about
````bash
$ lerna ls -l
info cli using local version of lerna
lerna notice cli v3.13.1
lerna info versioning independent```
@anviltech/wuf-web-assets         v2.0.0-rc.18.2 packages/wuf-web-assets
@anviltech/wuf-web-code-sample     v2.0.0-rc.1.2 packages/wuf-web-code-sample
@anviltech/wuf-web-message         v2.0.0-rc.2.2 packages/wuf-web-message
@anviltech/wuf-ang-configuration   v2.0.0-rc.7.3 projects/anviltech/wuf-ang-configuration
@anviltech/wuf-ang-dashboard       v2.0.0-rc.2.2 projects/anviltech/wuf-ang-dashboard
@anviltech/wuf-ang-drawer          v2.0.0-rc.3.2 projects/anviltech/wuf-ang-drawer
@anviltech/wuf-ang-gridster        v2.0.0-rc.1.2 projects/anviltech/wuf-ang-gridster
@anviltech/wuf-ang-layout          v2.0.0-rc.9.3 projects/anviltech/wuf-ang-layout
@anviltech/wuf-ang-login-animated  v2.0.0-rc.3.3 projects/anviltech/wuf-ang-login-animated
@anviltech/wuf-ang-navigation      v2.0.0-rc.8.3 projects/anviltech/wuf-ang-navigation
@anviltech/wuf-ang-smart-table     v2.0.0-rc.3.2 projects/anviltech/wuf-ang-smart-table
@anviltech/wuf-ang-utils           v2.0.0-rc.1.2 projects/anviltech/wuf-ang-utils
lerna success found 12 packages
````
## Find out the dependencies between the @anviltech packages

````bash
$ yarn list | grep @anviltech
├─ @anviltech/wuf-ang-configuration@2.0.0-rc.7.3
│  ├─ @anviltech/wuf-ang-utils@^2.0.0-rc.1.2
├─ @anviltech/wuf-ang-dashboard@2.0.0-rc.2.2
├─ @anviltech/wuf-ang-drawer@2.0.0-rc.3.2
├─ @anviltech/wuf-ang-gridster@2.0.0-rc.1.2
├─ @anviltech/wuf-ang-layout@2.0.0-rc.9.3
│  ├─ @anviltech/wuf-ang-configuration@^2.0.0-rc.7.3
│  ├─ @anviltech/wuf-web-assets@^2.0.0-rc.18.2
├─ @anviltech/wuf-ang-login-animated@2.0.0-rc.3.3
│  └─ @anviltech/wuf-ang-layout@^2.0.0-rc.9.3
├─ @anviltech/wuf-ang-navigation@2.0.0-rc.8.3
│  ├─ @anviltech/wuf-ang-configuration@^2.0.0-rc.7.3
│  ├─ @anviltech/wuf-ang-layout@^2.0.0-rc.9.3
│  ├─ @anviltech/wuf-web-assets@^2.0.0-rc.18.2
├─ @anviltech/wuf-ang-smart-table@2.0.0-rc.3.2
│  └─ @anviltech/wuf-web-assets@^2.0.0-rc.18.2
├─ @anviltech/wuf-ang-utils@2.0.0-rc.1.2
├─ @anviltech/wuf-web-assets@2.0.0-rc.18.2
├─ @anviltech/wuf-web-code-sample@2.0.0-rc.1.2
├─ @anviltech/wuf-web-message@2.0.0-rc.2.2
````

## Find out the latest version of all @anviltech packages in the registry
````bash
$ npm search @anviltech --json | json -a name version
@anviltech/wuf-web-message 2.0.0-rc.2.2
@anviltech/wuf-web-code-sample 2.0.0-rc.1.2
@anviltech/wuf-ang-layout 2.0.0-rc.9.2
@anviltech/wuf-ang-configuration 2.0.0-rc.7.2
@anviltech/wuf-ang-utils 2.0.0-rc.1.2
@anviltech/wuf-ang-navigation 2.0.0-rc.8.2
@anviltech/wuf-ang-smart-table 2.0.0-rc.3.2
@anviltech/wuf-ang-drawer 2.0.0-rc.3.2
@anviltech/wuf-ang-login-animated 2.0.0-rc.3.2
@anviltech/wuf-ang-dashboard 2.0.0-rc.2.2
@anviltech/wuf-ang-gridster 2.0.0-rc.1.2
@anviltech/wuf-ang-toasts 1.0.0
@anviltech/wuf-poly-grid-styles 1.0.0
@anviltech/wuf-web-assets 2.0.0-rc.18.2
@anviltech/wuf-poly-vaadin-elements 1.0.0
@anviltech/wuf-poly-paper-elements 1.0.0
````

Notice that you will have to install the [json](http://trentm.com/json) bash utility

## Find what  packages changed:
````bash
$ lerna changed
info cli using local version of lerna
lerna notice cli v3.13.1
lerna info versioning independent
lerna info Looking for changed packages since @anviltech/wuf-ang-configuration@2.0.0-rc.7.2
@anviltech/wuf-web-code-sample
@anviltech/wuf-web-message
lerna success found 2 packages ready to publish
````

In our example, we have to bump @anviltech/wuf-web-code-sample from 2.0.0-rc.1.2 to 2.0.0-rc.1.3, and @anviltech/wuf-web-message from 2.0.0-rc.2.2 to 2.0.0-rc.2.3

## Update the packages package.version using one of the two methods below

### Manually
* Change the versions of the packages that changed; see above to ensure you select the next viable version
* Commit the changes

Automatically
Use `lerna version` to bump the versions of the changed packages … go to practice a bit!
````bash
$ lerna version prerelease --preid rc
info cli using local version of lerna
lerna notice cli v3.13.1
lerna info versioning independent
lerna info Looking for changed packages since @anviltech/wuf-ang-configuration@2.0.0-rc.7.2

Changes:
 - @anviltech/wuf-web-code-sample: 2.0.0-rc.1.2 => 2.0.0-rc.1.3
 - @anviltech/wuf-web-message: 2.0.0-rc.2.2 => 2.0.0-rc.2.3

? Are you sure you want to create these versions? (ynH)
````

Answer yes to bump versions AND dependencies (it commits the changes and tags the repository!)

* The bump option, prerelease in this case, has to be selected carefully;
* The `--preid `option, when working with prereleases has to be included

## Issue a pull request;
The CI/CD pipeline will issue a post-deployment command, `lerna publish from-package —yes`, to publish the packages with unpublished versions;
