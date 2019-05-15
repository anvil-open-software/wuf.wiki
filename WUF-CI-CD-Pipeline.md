# Introduction

WUF is a repository on the Anvil Open Software project, established in late '18 as the SVIC team migrated from KION to Weichai America. WUF was initially developed internally by Dematic, Inc. for use in its own applications, but it has since been released to the open source community under the MIT license.

This document describes the implementation of a [CircleCI](https://circleci.com) CI/CD pipeline to deploy WUF in [Github Pages](https://wasvic.atlassian.net/wiki/spaces/FLEET/pages/edit-v2/19628455).

# Technologies

## Github Pages

Github Pages is a static site hosting service designed to host GitHub repository's pages; it is available in public repositories with GitHub Free. You can configure GitHub Pages to publish your site's source files from the repository's master or gh-pages branches, or a /docs folder on your master branch. This is the WUF Github Pages site.

## CI/CD pipelines

CI aims to establish a consistent and automated way to build, package, and test software applications, enabling software developers to commit software changes more frequently, leading to better collaboration and software quality. CD automates the delivery of software applications to selected infrastructure environments. Both require requires continuous and extensive automated testing in order o deliver quality software applications. Continuous testing is often implemented as a set of automated regression, performance, and other tests that are executed in the CI/CD pipeline.

### CI/CD pipelines tool

The three main tools are Jenkins, TravisCI, and CircleCI. See this link for an excellent comparison. I selected CircleCI due to my previous experiences with Jenkis and TravisCI and desire to explore something new and better.

## Docker

Docker a service that employs operating-system-level virtualization to cultivate development and delivery of software inside standardized software packages called containers.  Containers are isolated from each other and bundle their own software, libraries and configuration files; they can communicate with each other through well-defined channels. All containers are run by a single operating system kernel and are thus more lightweight than virtual machines. Containers are created from images that specify their precise contents. Images are often created by combining and modifying standard images downloaded from public repositories.

## Additional and Important technologies

The Web UI Framework (WUF) is an open source web application framework based on the following technologies:

Node.js
* Angular 2+
* Typescript
* Material Design
* SCSS
* Jasmine, Karma, Protractor
* HTML/CSS for Front-end layouts that are fully responsive
* It also includes support for:
  * Web components
  * Polymer components

# Technical Details

The focus is on the .circleci/config.yml file’s build job and its steps. Note that CircleCI offer significantly more sophisticated tools such as Workflow and Orbs; I decided to start with a simple approach and use the more sophisticated tools when necessary, it turned out not being the case.

## Our .circleci/config.yml structure

See here for a full description of the CircleCI configuration file, and here for a few sample descriptions; I based ours on the Linux/Docker example:

````
version 2.0

jobs:
  build:
    executor:
    environment:
    steps:
      - run:
        - name: Install OS tools
      - checkout
      - restore_cache
      - run:
          name: Install WUF
      - save_cache:
      - run:
          name: Build WUF
      - run:
          name: Test WUF
      - run:
          name: Tag WUF
      - run:
          name: Deploy WUF
````
executor

Executors define the environment in which the steps of a job will be run, allowing you to reuse a single executor definition across multiple jobs.

We use a docker image, wasvic/node_dev:1.0.0-FM-188-SNAPSHOT, consisting of Node and Alpine; this is the docker image build by Denis for the FleetManagement UI project and we decided to use it in an attempt to have one single image. Since WUF is an independent open source project, we might choose to decouple it from other images.

environment

A map of environment variable names and values. These will override any environment variables you set in the CircleCI application.

  - MASTER_BRANCH: The master branch name, master;
  - DEPLOY_BRANCH: The working branch, WUF-41-CI;
  - TARGET_BRANCH: The branch used by GitHub to deploy the application, gh-pages
  - GH_EMAIL: The machine use email, anvil.open.source.machine.user@gmail.com
  - GH_NAME: The machine use use name, anvil-open-source-machine-user
  - CHROME_BIN: The location of the headless browser, /usr/lib/chromium/chrome

branches

Defines rules for whitelisting/blacklisting execution of some branches if Workflows are not configured and you are using 2.0 (not 2.1) config. If you are using Workflows, job-level branches will be ignored and must be configured in the Workflows section of your config.yml file. If you are using 2.1 config, you will need to add a workflow in order to use filtering. See the workflows section for details.

branches:
  only:
    - master
    # - WUF-41-CI

The configuration as shown will only execute the pipeline for the master branch. During development I had master, the WUF-41-CI feature branch enabled.

Install OS tools

These tools represent the complement of tools, not present in the executor, required by the WUF CI/.CXD pipeline. 

Establishing them as a requirement was an interactive job as I marched thru each pipeline step. 

Finding the best mechanism to execute headless browser testing was hard; there are many recipes out there, most specific to the writers' environments and unsuited for mine! I believe I settled on a generic approach.

      name: Install OS tools
      # TODO: replace with install_os_pkgs.sh script
      command: |
        apk update && apk add git
        apk add bash
        apk add openssh
        apk add tar
        apk add ca-certificates
        apk update && apk upgrade && \
        echo @edge <http://nl.alpinelinux.org/alpine/edge/community> >> /etc/apk/repositories
        echo @edge <http://nl.alpinelinux.org/alpine/edge/main> >> /etc/apk/repositories
        apk add --no-cache \
           chromium@edge \
           nss@edge \
           freetype@edge \
           harfbuzz@edge \
           ttf-freefont@edge
        apk add --no-cache ttf-freefont

## checkout

A step to check out the repository and the branch that triggered the build.

## restore_cache

CircleCI is able to cache files likely not change in between builds. This command works in conjunction with the save-cache command. 

````
  - restore_cache:
      keys:
        # when lock file changes, use increasingly general patterns to restore cache
        - yarn-v1-{{ .Branch }}-{{ checksum "yarn.lock" }}
        - yarn-v1-{{ .Branch }}-
        - node-v1-
````

## Install WUF
The standard required installation when checking out a repository:

````
  - run:
      name: Install WUF
      command: |
        yarn bootstrap
````

## save_cache

CircleCI is able to cache files likely not change in between builds. This command works in conjunction with the restore-cache command. 

We are saving the node_modules folder, using checksum of the yarn.lock file as our key

````
  - save_cache:
      paths:
        - ./node_modules  # location depends on npm version
      key: yarn-v1-{{ .Branch }}-{{ checksum "yarn.lock" }}
````

Hereon, builds will be a few minutes faster unless node_modules changes.

## Build WUF

The standard required build for deployment:

````
  - run:
      name: Build WUF
      command: |
        ng build --aot --base-href /wuf/ --deploy-url /wuf/
````

Note the use of --base-href and --deploy-url. They are required to support the deployment of an Angular application to a folder other than the root. Unfortunately, there is a bug on Angular’s handling of <img> URLs, which I plan to fix shortly. 

## Test WUF

I chose to write separate karma.conf file to drive the WUF CI/CDE pipeline headless testing, the main reasons being:

* The Karma configuration is different: i) no watch, ii) single run
* The browser configuration is different: i) headless, ii) a number of additional flags
* The Karma reporting is different: I needed more details on the tests being executed and failing, used karma-mocha-reporter, and decided to keep it.

````
module.exports = function (config) {
    config.set({
        basePath: '',
        frameworks: ['jasmine', '@angular-devkit/build-angular'],
        plugins: [
            require('karma-jasmine'),
            require('karma-chrome-launcher'),
            require('karma-mocha-reporter'),
            require('@angular-devkit/build-angular/plugins/karma')
        ],
        client: {
            clearContext: false // leave Jasmine Spec Runner output visible in browser
        },
        reporters: ['mocha'],
        // reporter options
        mochaReporter: {
          colors: {
            success: 'blue',
            info: 'green',
            warning: 'cyan',
            error: 'red'
          },
          symbols: {
            success: '+',
            info: '#',
            warning: '!',
            error: 'x'
          }
        },
        port: 9876,
        colors: true,
        logLevel: config.LOG_INFO,
        autoWatch: false,
        browsers: ['CircleCI_ChromeHeadless'],
        customLaunchers: {
          CircleCI_ChromeHeadless: {
            base: 'Chrome',
            flags: [
              '--headless',
              '--disable-gpu',
              '--disable-translate',
              '--disable-extensions',
              '--no-sandbox',  // Added to fix an issue where of Failed to connect to chrome browser
             '--remote-debugging-port=9222',
            ],
          }
        },
        singleRun: true
    });
};
````

## Tag WUF

When tagging the master branch e are using package.json version number, prefixed with a v. When tagging a feature branch, during development and testing, we suffix the tag with the seconds since epoch.

````
      - run:
          # TODO: Tagging is working, but disabled. Enable it when ready for production
          name: Tag WUF
          command: |
            if [ $CIRCLE_BRANCH == $DEPLOY_BRANCH ]; then
              git config --global user.email $GH_EMAIL
              git config --global user.name $GH_NAME

              # Set the tag to be the package.json version
              # For branches other than master, append an unique value to
              # provent build failures.
              GITTAG=v$(npx -c 'echo "$npm_package_version"')
              if [ $DEPLOY_BRANCH != $MASTER_BRANCH ]; then
              	SECONDS_SINCE_EPOCH=$(date +%s)
              	GITTAG=$(echo $GITTAG-$SECONDS_SINCE_EPOCH)
              fi
              echo Taging $CIRCLE_BRANCH: $GITTAG

              # Using annotated tags; required to include tag to prevent build from running
              # when checking in the tag [https://circleci.com/docs/2.0/skip-build/]
              git tag -a $GITTAG -m "Pull Request Tag [skip build]"
              git push origin $GITTAG
            fi
````

## Deploy WUF

I found and adapted a [This recipe](https://blog.frederikring.com/articles/deploying-github-pages-circle-ci/)! Note that we chose the gh-pages mechanism.

````
      - run:
          name: Deploy WUF
          # TODO: replace with a deploy.sh script
          command: |
            if [ $CIRCLE_BRANCH == $DEPLOY_BRANCH ]; then
              git config --global user.email $GH_EMAIL
              git config --global user.name $GH_NAME

              git clone $CIRCLE_REPOSITORY_URL out

              cd out
              git checkout $TARGET_BRANCH || git checkout --orphan $TARGET_BRANCH
              git rm -rf .
              cd ..

              cp -a dist/. out/.

              mkdir -p out/.circleci && cp -a .circleci/. out/.circleci/.
              cd out

              git add -A
              git commit -m "Automated deployment to GitHub Pages: ${CIRCLE_SHA1}" --allow-empty

              git push origin $TARGET_BRANCH
            fi

````