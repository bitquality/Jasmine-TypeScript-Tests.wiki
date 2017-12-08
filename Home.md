Welcome to the JasmineTests wiki!

Install Visual Studio Code and open View menu -> Integrated Terminal.

Type npm to check node.js setup if not install Node.js.Node.js is a lightweight JavaScript engine which Karma and Jasmine both require in order to run.  

**Jasmine setup**:

Install jasmine core:

`npm install --save-dev jasmine-core`


Intellisense for Jasmine:

`npm install -g typescript`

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

