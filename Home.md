Welcome to the JasmineTests wiki!

Install Visual Studio Code and open View menu -> Integrated Terminal.

Type npm to check node.js setup if not install Node.js.Node.js is a lightweight JavaScript engine which Karma and Jasmine both require in order to run.  

Install the latest stable version of TypeScript globally and locally

install TypeScript globally and locally:

`$ npm install -g typescript`

`$ npm install --save-dev typescript`

Create an empty folder in Visual Studio Code .Create tsconfig.jsonfile at root. In order to do  execute this command in terminal (Ctrl+`to open terminal)

`tsc --init`

Create a simple ts file:

`class HelloWorld {`
	`name: string;`
	`constructor(name: string){`
		`this.name = name;`
	`}`
	`greet(): void {`
		`console.log(`Hello, ${this.name}`);`
	`}`
`}`

`let greeting = new HelloWorld("Alberta");`
`greeting.greet();`

**Jasmine setup**:

Install jasmine core:

`npm install --save-dev jasmine-core`


Intellisense for Jasmine:

`npm install --save-dev @types/jasmine`

Use Typings to install type definitions for jasmine.

`npm install jasmine --save-dev`


## **Quick Demo**:

Add a simple class using TypeScript language and name it as greeter.ts

`namespace HelloTypeScript {`

    `export class Greeter {`

        `constructor(public message: string) {`
 
        `}`

        `greet(): string {`

            `return "Hello " + this.message;`

        `}`

    `}`

`}`


Add a spec file:
Name it as greeter.spec.ts:

`describe("Greeter", () => {`
    

       `describe("greet", () => {`

    

           `it("returns Hello World", () => {`

    

               `// Arrange`

               `let greeter = new HelloTypeScript.Greeter("World");`

    

               `// Act`

               `let result = greeter.greet();`

    

               `// Assert`

               `expect(result).toEqual("Hello World");`

           `});`

       `});`

   `});`


Add a SpecRunner.html file:

`<!-- include source files here... -->`

`<script src="greeter.js"></script>`


`<!-- include spec files here... -->`

`<script src="greeter.spec.js"></script>`


**`Initialize node.js within your project`**:

You’ll need to initialize node.js within your project.  Head over to your project’s main directory and type the following:

`npm init`

“npm” is the command for Node.js’s package manager.  By issuing this command you will be adding the Node.js configuration file package.json to your project.

## **Adding devDependencies**:

In Visual Studio code we can do this two ways:

Option 1:

Open your package.json file in Visual Studio Code.Inside the “devDependencies” object, add the below code and
Save the file.

`"devDependencies": {`
    `"karma": "0.3.15"`
`}`

In your command prompt at your project’s home directory, type the following:

`npm install`

`npm install `will download all of the files (and versions) listed in the devDependencies section.

Option 2:

Open your command prompt and go to your project’s home directory
Type the following at the command prompt:

`npm install karma --save-dev`


This will install the Karma dependency and add it to the package.json file for you.

Until this point the package.json will look like below:

`{`

  `"name": "jasminedemo",`

  `"version": "1.0.0",`

  `"description": "my first jasmine demo project",`

  `"main": "false",`

  `"scripts": {`

    `"test": "echo \"Error: no test specified\" && exit 1"`

  `},`

  `"author": "Gopi Krishna Mullapudi",`

  `"license": "ISC",`

  `"devDependencies": {`

    `"karma": "^1.7.1"`

  `}`

`}`


`package-lock.json` is automatically generated for any operations where npm modifies either the node_modules tree, or package.json. It describes the exact tree that was generated, such that subsequent installs are able to generate identical trees, regardless of intermediate dependency updates.

Once you start adding dependencies in your project, Node.js will create a node_modules folder.  If you are using TFS, you’ll want to exclude this folder from source control.  If you are using GIT, you’ll need to add this folder to your .gitignore file.  The dependencies will be re-downloaded every time you check out a file. 


**Run Test:**

Open SpecRunner.html file in browser.

**`Jasmine few more dependencies`**:

**gulp (3.9.0)** – our Task Runner.  Gulp is very simply to a batch file, but offers the ability to define specific tasks.  These tasks can run pre-build, post-build, or simultaneously while debugging our application.

**gulp-shell (0.5.1)** – allows Gulp to run shell commands

**jasmine-core (2.4.1)** – the core libraries for Jasmine, our unit testing framework

**karma (0.13.15)** – installed above.  Is executed by our task runner and is the execution environment for Jasmine and reporting

**karma-jasmine (0.3.6)** – the plugin for “hooking up” Karma and Jasmine

**phantomjs (1.9.19)** – a “headless” browser.  Unlike trying to use Chrome, Firefox, Safari or the like for running our tests, PhantomJS is a lightweight browser that is platform agnostic.  PhantomJS will be the browser that Jasmine uses to test our application.

**karma-phantomjs-launcher (0.2.1)** – the plugin for integrating Karma and PhantomJS

**karma-html-detailed-reporter (1.1.8)** – a plugin for Karma that is used by Jasmine to output test results to an html file creating a reporting dashboard.

Once you’ve added all of the dependencies, your package.json file, should look like the following:

  `"devDependencies": {`

    `"gulp": "^3.9.0",`

    `"gulp-shell": "^0.5.1",`

    `"jasmine-core": "^2.4.1",`

    `"karma": "^0.13.15",`

    `"karma-jasmine": "^0.3.6",`

    `"karma-phantomjs-launcher": "^0.2.1",`

    `"karma-html-detailed-reporter": "^1.1.8",`

    `"phantomjs": "^1.9.19"`

  `}`


If you choose to add the above dependencies information to package.json then make sure you run npm install to download them.

**Karma Configuration**:

Option 1:Local Installation

Open terminal window and Navigate project/folder (could be a separate test project if you have a much larger solution containing multiple projects; or, it could be the folder of the application itself).  Just get to the folder where you ran the `npm init` command.

Once you are there, type the following:

`.\node_modules\.bin\karma init karma.conf.js`

Option 2 : Global Installation:

This is the recommended way. It will install Karma into your global node_modules directory and create a symlink to its binary.

$ npm install -g karma

type the following if you have karma installed globally from above step.

`karma init karma.conf.js`


After answering all the questions, you will have a newly created karma.conf.js file in your project’s directory as shown in the following.

`// Karma configuration`
`// Generated on Fri Dec 08 2017 15:17:06 GMT-0500 (EST)`

`module.exports = function(config) {`
  `config.set({`

    `// base path that will be used to resolve all patterns (eg. files, exclude)`
    `basePath: '',`


    `// frameworks to use`
    `// available frameworks: https://npmjs.org/browse/keyword/karma-adapter`
    `frameworks: ['jasmine'],`


    `// list of files / patterns to load in the browser`
    `files: [`
      `'*.spec.ts'`
    `],`


    `// list of files to exclude`
    `exclude: [`
    `],`


    `// preprocess matching files before serving them to the browser`
    `// available preprocessors: https://npmjs.org/browse/keyword/karma-preprocessor`
    `preprocessors: {`
    `},`


    `// test results reporter to use`
    `// possible values: 'dots', 'progress'`
    `// available reporters: https://npmjs.org/browse/keyword/karma-reporter`
    `reporters: ['progress'],`


    `// web server port`
    `port: 9876,`


    `// enable / disable colors in the output (reporters and logs)`
    `colors: true,`


    `// level of logging`
    `// possible values: config.LOG_DISABLE || config.LOG_ERROR || config.LOG_WARN || config.LOG_INFO || config.LOG_DEBUG`
    `logLevel: config.LOG_INFO,`


    `// enable / disable watching file and executing tests whenever any file changes`
    `autoWatch: true,`


    `// start these browsers`
    `// available browser launchers: https://npmjs.org/browse/keyword/karma-launcher`
    `browsers: ['PhantomJS'],`


    `// Continuous Integration mode`
    `// if true, Karma captures browsers, runs the tests and exits`
    `singleRun: false,`

    `// Concurrency level`
    `// how many browser should be started simultaneous`
    `concurrency: Infinity`
  `})`
`}`
  

We’ll need to make a few more tweaks.  So, open the karma.conf.js file in Visual Studio or VS Code for editing.  We will need to modify/add 3 sections.

We will need to tell Karma to use the PhantomJS launcher plugin (and/or Chrome/Firefox plugin, if you choose) and the Html-Detailed-Reporter plugin.

We need to tell Karma to use the Html-Detailed-Reporter plugin for reporting.

We need to configure the Html-Detailed-Reporter.

Make sure you’ve added or modified the following 3 JSON object properties in the file:

`// 'progress' is added by default`
`// add 'htmlDetailed'`
`reporters: ['progress', 'htmlDetailed'],`



`// notify karma of the available plugins`
`plugins: [			   `
  `'karma-jasmine',`
  `'karma-phantomjs-launcher',`
  `'karma-html-detailed-reporter'`
`],`



`// configure the HTML-Detailed-Reporter to put all results in one file    `
`htmlDetailed: {`
    `splitResults: false`
`}`


Run the .ts file (containing spec) using karma command below:


 `karma start karma.conf.js`

**Gulp configuration:**

Create the Gulp configuration that will actually run Karma for us.

Create a file called `gulpfile.js` in the same folder as your karma.conf.js and node_modules assets.  This file will configure tasks for gulp to run.  Add the following lines to your gulpfile.js:

   'use strict';

    var gulp = require('gulp'),
    shell = require('gulp-shell');

    gulp.task('server', ['node', 'karma']);

    gulp.task('node', shell.task('node app.js'));
    gulp.task('karma', shell.task('powershell -Command "./karma.ps1"'));


**`Karma PowerShell Script`**:

Add `karma.ps1` file to project root structure and add below content.

`Start-Process "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe" -Argument "node_modules/.bin/karma start karma.conf.js"`

`Start-Process "chrome" -Argument ".\_reports\html-results.html"`

The above PowerShell script forks two child processes: 1) opening a new PowerShell window, runs karma with the configuration file we created above; and, 2) opens a window in the Chrome browser to view the test results. (NOTE: you could also specify firefox instead of chrome if you prefer the FireFox browser.)  The html-results.html file is set to auto refresh every second unless you disable the refresh on the page.


**Configure VS Code task runner**:

Within VS Code, `type Ctrl+P`.

In the little dropdown that appears at the top of the page, simply type in the greater than sign: `>`

This will display a set of commands.

After the greater than sign (without a space in between), begin typing: `tasks`

One of the options that appears is `“Tasks: Configure Task Runner”`

Choose this option

VS Code will then add a new directory to your project .vscode with a new file tasks.json.  This file will then be automatically opened on your screen.  You will see a bunch of sample tasks listed (mostly commented out).

Feel free to comment out the remainder of the file or delete everything in the file.

Then add the following:

`{`


    `"version": "0.1.0",`

    `"command": "gulp",`

    `"isShellCommand": true,`

    `"tasks": [`

        `{`

            `"taskName": "server",`

            `"isBuildCommand": true,`

            `"showOutput": "always"`

        `},`

        `{`

            `"taskName": "karma",`

            `"isTestCommand": true,`

            `"showOutput": "always"`

        `}`

    `]`

`}`

This basically configures two types of tasks: 1) build task; and, 2) test task.  The build task runs the “server” task in your gulp file, while the test task runs your “karma” task in your gulp file.


**Running Tests Automatically**:

You can use a task runner such as Gulp, which integrates nicely with VS Code, together wish an http server such as BrowserSync.

install gulp and browser-sync locally.

` npm install -g browser-sync`

`npm install --save-dev gulp browser-sync`

`npm i -g browser-sync --save`

Next, add a gulpfile.js file to the project, in which you’ll define tasks for compiling TypeScript to JavaScript, as well as watching TypeScript files and recompiling them when there are changes.

`var gulp = require('gulp');`

`var exec = require('child_process').exec;`

`var browserSync = require('browser-sync');`
 
`gulp.task('compile', function () {`
    `exec('rm -rf dist && tsc -p src');`
`});`
 
`gulp.task('watch', ['compile'], function () {`
    `return gulp.watch('*.ts', ['compile']);`
`});`

`gulp.task('test', ['watch'], function () {`
    
       `var options = {`
           `port: 3000,`
           `server: './',`
           `files: ['./dist/**/*.js',`
                   `'./dist/**/*.spec.js',`
                   `'!./dist/**/*.js.map'],`
           `logFileChanges: true,`
           `logLevel: 'info',`
           `logPrefix: 'spec-runner',`
           `notify: true,`
           `reloadDelay: 1000,`
           `startPath: 'SpecRunner.html'`
       `};`
    
       `browserSync(options);`

   `});`

To run either the compile or watch tasks, we can execute them from a Terminal or Command Prompt.  (You can also run tasks in VS Code by pressing Cmd+P, typing “task ” [no quotes] and entering the task name).

`gulp watch`

