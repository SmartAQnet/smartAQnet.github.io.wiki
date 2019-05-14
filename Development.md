- [Scope](#scope)
- [Set-Up](#set-up)
  - [Clone the Repository](#clone-the-repository)
  - [Setup a Code-Editor / IDE / Text-Editor](#setup-a-code-editor--ide--text-editor)
- [Directory structure](#directory-structure)
  - [Stylesheets](#stylesheets)
  - [Javascript](#javascript)
  - [Dashboard](#dashboard)
- [Start the development server](#start-the-development-server)
  - [Automatically update files after a change](#automatically-update-files-after-a-change)
    - [Caveats](#caveats)
  - [Use a different port than 4000](#use-a-different-port-than-4000)
- [Build the site manually without starting a server](#build-the-site-manually-without-starting-a-server)
  - [Prepare assets with Gulp](#prepare-assets-with-gulp)

# Scope

This document will contain the necessary information to:
- create a local development version of the SmartAQnet-Website
- change layouts and components of the website [TBD]
- modify the stylesheets to make design changes [TBD]
- modify the dashboards style and behavior
- understand how the internationalization and other functions work on the code level [TBD]

# Set-Up
## Clone the Repository
When you clone the repository, make sure that you also check out all submodules (currently only the dashboard) with the `--recursive` switch:

```bash
# HTTPS:
git clone --recursive https://github.com/SmartAQnet/smartAQnet.github.io.git
# OR SSH:
git clone --recursive git@github.com:SmartAQnet/smartAQnet.github.io.git
```

## Setup a Code-Editor / IDE / Text-Editor
Use the Editor / IDE you are most comfortable with.
Both, [Visual Studio Code](https://code.visualstudio.com/) and [Atom](https://atom.io/), are a good compromise between extensibility and performance with a quick learning process.

# Directory structure

Please see the [Home document](https://github.com/SmartAQnet/smartAQnet.github.io/wiki#directory-structure) for the full directory structure.

## Stylesheets
The following files define how the page looks like.
```bash
.
├── assets
│   ├── src
│   │   └── css
│   │       ├── bootstrap.scss # custom themed version of bootstrap, based on npm module
│   │       └── main.scss # imports files from _sass to build the sites main theme
│   └── static
│       └── css
│           └── vendor # includes font-awesome and KaTeX
├── _sass # main theme generated at jekyll build
│   └── layouts # styles for a specific page layout (posts, pages, ...)
│   └── includes # styles for a specific component (calendar, footer, ...)
│   └── base # variables and global styles
|    
|    
└── dashboard
    └── content
        └── css
            └── app.css # theme and styles for the dashboard
```

If you are not sure where to put a style rule, you might follow this process:
![Styles flowchart](images/styles.png)

## Javascript

For changing the behavior of the dashboard please see the [Dashboard section](#Dashboard).

All the sites logic is either implemented in `<script>` tags within posts and pages or in a file in the `assets/src/js/partials` directory. In the latter case, the script is bundled while [building with gulp](#prepare-assets-with-gulp) and put into `assets/dist/js/main.min.js`.

There is no module loader, all partials are executed in the global browser scope. The main script is loaded through a script tag within the `<head>` of every page.

## Dashboard

The dashboard is an AngularJS (**== Angular 1.XX, not to be confused with Angular which usually means Angular >=2**) web application.

The dashboard is a git submodule from https://github.com/SmartAQnet/dashboard. The `embedded-dashboard` branch is used for the websites dashboard.

The dashboard consists of a jekyll page in `pages/en/dashboard/dashboard.html` which loads all the dashboards views and controllers (and is also responsible for the top navigation menu) and the dashboard (`dashboard/`) itself. All views, controllers and stylesheets are found in this directory.

# Start the development server
The development server is defined as a docker-compose project with two services. You need [Docker](https://docs.docker.com/install/) and [Docker Compose](https://docs.docker.com/compose/install/) (*already included in Docker Desktop for Mac and Windows*) in order to proceed.

Start the development server by bringing up all services:
```bash
cd dev # assumes you are already at the root of the repository
docker-compose up
```

This will:
* Start a Jekyll-Server on Port `4000`
  * You should be able to reach it at `http://localhost:4000/`
* A [gulp task](#prepare-assets-with-gulp) to process the assets.

## Automatically update files after a change

The development server uses jekylls and gulps watch features. Under most Linux systems gulp and the jekyll server will rebuild the site after a change automatically.

### Caveats

- The gulp service will only update CSS and JS while the server is running. To minify additional images added after the server start you have to restart the server or [run gulp manually](#build-the-site-manually-without-starting-a-server) while the server is running.
- Docker for Windows does not allow containers to monitor file changes (no inotify support). The `docker-compose.polling.yml` file can be used to activate polling. This is untested but might enable automatic rebuilds on Windows:
    ```bash
    docker-compose -f docker-compose.yml -f docker-compose.polling.yml up
    ```

## Use a different port than 4000

The compose project is configured to use the `PORT` environment variable for the jekyll server:

```
PORT=5000 docker-compose up
```
Note: The stdout from jekyll will still tell you that the server is running on port 4000 since this is the container internal port.

# Build the site manually without starting a server

You can again use the services in the `dev` folder:
* Process the assets with gulp
    ```bash
    cd dev
    docker-compose -f docker-compose.yml -f docker-compose.build-once.yml run gulp
    ```
* Run jekyll to regenerate the site in `_site`
    ```bash
    docker-compose -f docker-compose.yml -f docker-compose.build-once.yml run gh-pages
    ```

## Prepare assets with Gulp
the `assets` folder contains a `gulpfile.js` which defines how the assets should be processed.

Gulp builds:

- The main Javascript file `assets/dist/js/main.min.js` containing most logic of the sites components.
  - The file consists of all the partials in `assets/src/js/partials`.
- A compressed version of images in `assets/static/img` which replace their original file.
- A custom version of Bootstrap from the the `assets/src/css` folder based on the bootstrap-material-design npm module in built in the `assets/dist/css` directory.