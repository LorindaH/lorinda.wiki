## Node.js (Node)
[Node](https://nodejs.org/) is an open-source development platform for executing JavaScript code server-side. In the Terminal, run the following to check whether you already have Node installed (you could also use “node --version”): `node -v`

We don’t install Node from the Node.js website because this installs NPM in a directory with local permissions, which can cause permissions errors when you run NPM packages globally. So instead, use a Node version manager like NVM (see the next section).

## NVM (Node Version Manager)
[NVM](https://github.com/nvm-sh/nvm) allows you to quickly install and use different versions of Node via the command line. To install NVM, use the following command in the Terminal: `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`

We can specify which version of Node to use for a project by adding the version number to a file called “.nvmrc” in the project root directory (the content of the .nvmrc file is just the version number, e.g. “12.13.0”). 

To verify which version of NVM is installed, run the following: `command -v nvm`

If there is no .nvmrc file, run this to install the latest release of Node: `nvm install node`

Run this to install a specific version of Node (replace `<version>` with the version number, e.g. `nvm install 12.13.0`): `nvm install <version>`

After it’s been installed, run this to use a specific version of node: `nvm use <version>`

If there is a .nvmrc file in the project root directory, we can do the following: 

1. Run this to download, compile, and install the specified version of Node: `nvm install`
2. After it’s been installed, run this to use the specified version of Node: `nvm use`

You could skip the first step and just run “nvm use”. Then if you get a message that the NVM version you need is not installed, follow the instructions in the message that appears in the Terminal. For example, if the message says, “You need to run ‘nvm install 12.13.0’ to install it before using it,” run: `nvm install 12.13.0`

## NPM (Node Package Manager)
[NPM](https://www.npmjs.com/) is the command-line client that allows developers to install and publish Node.js packages.

Run this to install a Node package (if there is no package.json file, the latest version is installed): 
`npm install <package_name>` 

Most projects will have a package.json file in the project root directory. Run this to install all the Node packages listed as dependencies in the package.json file (this will download the packages to the “node_modules” directory): `npm install`

## Gulp.js (Gulp) or Webpack.js (Webpack)
We use [Gulp](https://gulpjs.com/) or [Webpack](https://webpack.js.org/) to build the assets for Craft projects; the task does the following:

- Watch the SCSS files in the “src” folders to compile preprocessed CSS in the “dist” folder.
- Watch the JS files in the “src” folders to build minified JS files in the “dist” folder.
- Watch the image files in the “src” folders to save optimised versions in the “dist” folder. 

A JavaScript config file in the project root directory contains the configuration of the Gulp/Webpack tasks. Check out the project’s Readme file before you start, as it should have details of the setup.

### Set up Node
Gulp and Webpack are built on Node, so you need to do the following to get ready to run the task:

1. Open the project’s root directory folder in VS Code.
2. Select the option in the toolbar to open the Terminal (Terminal > New Terminal).
3. Run this to install all the Node packages that are listed as dependencies: `npm install`
4. Run this to use the version of Node specified in the .nvmrc file: `nvm use`

We’ve covered more details of the steps above in the previous sections of this document.

### Run Gulp
Before we use Gulp, we need to have the Gulp CLI (Command Line Interface) installed globally on the device. Run the following to check if you already have it installed: `gulp -v`

To install the Gulp CLI, run the following: `npm install --global gulp-cli`

Use this in the project’s root directory to run the Gulp task: `gulp`

Leave the Gulp task open in the Terminal so that any changes to relevant files trigger the appropriate asset build task.

If when you try to run the Gulp you get an error message in the Terminal saying, "zsh: command not found: gulp", run this to install Gulp globally (which will be accessible anywhere): `npm i --global gulp`

### Run Webpack
Depending on the project, use either `npm start` or `npm run watch` in the project’s root directory to set Webpack in development mode. This will watch your asset files in a proxy server.

When you’re ready to build the assets for production (so that they can be committed to Git), run the following in the project’s root directory: `npm run build`

### Hot Reload
To see changes to the compiled CSS file (e.g. “main.css”) and JS file (e.g. “main.js”), you could refresh the page in your browser. But this slows you down plus it will reload everything on the page. We can use hot-reload to inject new versions of the files that you edited.

We usually use [Browsersync](https://browsersync.io/) to hot-reload the site when changing the CSS or JS files. Running the Gulp task usually opens up the Browsersync proxy server. But if it doesn’t automatically open, we can manually visit the proxy server’s URL in the browser (which will usually be “localhost:3000”).

If the proxy server gets out of sync with the proxied main Craft development server, kill the Gulp task and restart it. Alternatively, you could return to your localhost URL (e.g. “https://test.local/”), but you’ll need to refresh the page to see your changes.

The Blue Cross site uses Webpack with [DevServer](https://webpack.js.org/configuration/dev-server/) instead of Browsersync, so you have to specify the dev server details in the .env file. For example, the following in the .env file will start the proxy server on the URL “test.local:8080” (you need to visit this URL to see the CSS):

```
DEVSERVER_HOST="test.local" # Use your host name here
DEVSERVER_PORT=8080
DEVSERVER_HTTPS=1 # Set this to 1 if you run locally on https 
DEVSERVER_PROXY=1
```