# 1. What is NPM (Node Package Manager)?

NPM is a tool that helps us install and manage packages (libraries) in our Node.js projects.

**Why do we use NPM?**

1. **Install Packages:** To install libraries like Express, Mongoose, etc.
2. **Update Packages:** To update installed libraries.
3. **Remove Packages:** To remove libraries we don't need.
4. **Manage Packages:** To manage all the libraries used in our project.

Suppose you are making a Node.js project and you want to use Express.js.

Instead of writing all the Express code yourself, you can simply install Express using NPM.

```
npm install express
```

NPM will download and install Express into your project so you can use it.

- **Node.js** = The environment where JavaScript runs.
- **NPM** = A shop where you can get ready-made packages.
- **Packages** = Ready-made tools that you can use in your project.

NPM saves our time because we can use ready-made packages instead of writing everything from scratch.

**Some Common NPM Commands**
| Command | Purpose |
| --- | --- |
| `npm init -y` | Creates a `package.json` file. |
| `npm install express` | Installs Express. |
| `npm uninstall express` | Removes Express. |
| `npm update` | Updates installed packages. |
| `npm start` | Runs the start script. |

# 2. npm init and npm init -y

1. **npm init** <br>
   npm init is a command used to create a package.json file in our Node.js project.When we run this command, NPM asks us some questions about our project, such as:
   - Package name
   - Version
   - Description
   - Entry point (main file)
   - Test command
   - Author
   - License
     After answering these questions, NPM creates a package.json file.

```
npm init
```

```
package name: (myproject)
version: (1.0.0)
description:
entry point: (index.js)
```

2. **npm init -y** <br>
   npm init -y also creates a package.json file, but It automatically accepts all the default settings without asking us questions.

```
npm init -y
```

That's it! NPM immediately creates the package.json file.

# 3. What is package.json?

package.json is a file in a Node.js project that stores all the important information about our project.

```
npm init -y
```

NPM automatically creates a file named **package.json**.<br>

Inside this file, you will find information about your project.

```json
{
  "name": "myproject",
  "version": "1.0.0",
  "description": "My first Node.js project",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

1. Name: Name of your project.
2. Version: Current version of your project.
3. Description: Short information about your project.
4. Main: The main entry JavaScript file of your project.
5. Scripts: Commands used to run different tasks.
6. Dependencies: Packages (libraries) installed in your project.

**Why do we need package.json?**

- It keeps project information in one place.
- It keeps track of installed packages.
- It helps us manage project dependencies.
- It allows us to define commands for running our project.

# 4. What is package-lock.json?

package-lock.json is a file that stores the exact versions of packages installed in our Node.js project and their dependencies.<br>

Suppose you install Express in your project:

```
npm install express
```

When you install Express, NPM automatically creates a file named: `package-lock.json`

**package.json contains:**
```json
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```
But your **package-lock.json** can store the exact installed version, for example:
```json
{
  "node_modules/express": {
    "version": "5.1.0"
  }
}
```


**Why do we need package-lock.json?**
We need package-lock.json to save the exact versions of installed packages so that the same package versions can be installed again in the future. if we share our project with our friend.

 - We need package-lock.json to maintain a record of exact package versions and make project installations consistent.


# 5. What is node_modules?
