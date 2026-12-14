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

node_modules is a folder in our Node.js project where all the installed packages (libraries) are stored.<br>

when we run this command:

```
npm install express
```

NPM will:

1. Download the Express package.
2. Store Express and its required packages inside the **node_modules** folder.
3. Create or update **package.json** and **package-lock.json.**

**Difference between all three files**
| Name | Purpose |
| --- | --- |
| `package.json` | Stores project information and required packages. |
| `package-lock.json` | Stores exact package versions and dependency details. |
| `node_modules` | Stores the actual installed packages. |

# 6. Install, uninstall and update packages

### 1. Install Packages

Install means adding a package (library) to our Node.js project so we can use its features.

```
npm install express
```

When you run this command, NPM:

1. Downloads the Express package.
2. Stores it inside the node_modules folder.
3. Adds Express to the dependencies in package.json.
4. Updates package-lock.json.

**Remember**: `npm install` is used to install packages in our project.

### 2. Uninstall Packages

Uninstall means removing a package from our Node.js project when we don't need it anymore.

```
npm uninstall express
```

When you run this command, NPM:

1. Removes Express from the node_modules folder.
2. Removes Express from package.json.
3. Updates package-lock.json.

**Remember**: `npm uninstall` is used to remove packages from our project.

### 3. Update Packages

Update means installing a newer compatible version of an already installed package.

- Suppose you have an older version of Express installed in your project and you want to update it.

```
npm update express
```

When you run this command, NPM checks for a newer version allowed by the version range in **package.json** and updates the package if available.<br>
It also updates **node_modules** and **package-lock.json**.

**Remember**: `npm update` is used to update installed packages.

**Difference between all three**

| Command                 | Purpose                                        |
| ----------------------- | ---------------------------------------------- |
| `npm install express`   | Installs Express package.                      |
| `npm uninstall express` | Removes Express package.                       |
| `npm update express`    | Updates Express to a newer compatible version. |

# 7. Global vs Local packages

### 1. Local Packages

Local packages are installed inside a specific project and can be used in that project.

```
npm install express
```

This command installs Express locally by default.

**Where is it installed?**
Inside the project's node_modules folder.

### 2. Global Packages

Global packages are installed on your computer, so their commands can be used from different project folders.

```
npm install -g nodemon
```

Here:

- npm install = Install a package.
- -g = Install globally.
- nodemon = Package name.

**Where is it installed?**
global packages are stored in a common NPM folder on your computer.

# 8. Dependencies and DevDependencies

### Dependencies

Dependencies are packages (libraries) that our project needs to work properly.
**Example**

```
npm install express
```

**package.json file**

```json
{
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

Dependencies are packages that our project needs to run.

### DevDependencies

DevDependencies are packages that we need during development, but are not required to run our application in production.
**Example**

```
npm install nodemon --save-dev
```

**package.json file**

```json
{
  "devDependencies": {
    "nodemon": "^3.1.0"
  }
}
```

DevDependencies are packages that help us while developing our project.
