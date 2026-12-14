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

# 9. What are NPM Scripts?

NPM Scripts are commands that we define inside the package.json file to perform different tasks in our Node.js project.

- Instead of writing long commands again and again, we save them in **package.json** and run them using simple NPM commands.

**EXAMPLE** Normally, you can run it using:

```
node index.js
```

But NPM allows us to save this command inside package.json so we can run it easily using an NPM command.

**How to create an NPM Script?**

in your **package.json** file You will see a **scripts** section.

- add your this `node index.js` command into **scripts** section

```json
{
  "scripts": {
    "start": "node index.js"
  }
}
```

Here:

- "scripts" → Section where we define commands.
- "start" → Name of our script.
- "node index.js" → Actual command that will execute.

**How to run an NPM Script?**<br>
Now instead of writing:

```
node index.js
```

You can simply write:

```
npm start
```

### Another Example: Dev Script

- **start**, **test**, and **restart** are **special NPM script names** that can be executed without writing run.
- But **dev**, **build**, and other custom script names normally require `run`.

```json
{
  "scripts": {
    "start": "node index.js", // special shortcuts in NPM
    "dev": "nodemon index.js" // Custom scripts
  }
}
```

Now you can run:

```
npm run dev
```

# 10. npm start and npm run

### npm start

`npm start` is a command used to run the start script defined inside our **package.json** file.

```json
{
  "scripts": {
    "start": "node index.js"
  }
}
```

### npm run

`npm run` is used to execute scripts that we define inside the scripts section of **package.json**.

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "build": "vite build"
  }
}
```

**We can execute these scripts using:**

```
npm start
npm run dev
npm run build
```

# 11. What is NPX?

NPX is a tool that comes with NPM. It allows us to execute Node.js packages without manually installing them globally.

### How does NPX work?

Suppose you want to use a package but don't want to install it globally.<br>

You can use NPX to execute it directly.<br>

NPX checks whether the package is available locally. If it isn't, it can fetch the package from NPM and execute it without requiring a global installation.

# 12. Semantic Versioning and package versions

### Semantic Versioning

**Semantic Versioning (SemVer)** is a standard system that represents package versions using numbers. <br>

**Example:**

```
"express": "4.18.2"
```

**This version has three parts:** <br>

**4 . 18 . 2**

| Version | Type      | Purpose          |
| ------- | --------- | ---------------- |
| **4**   | **Major** | Breaking changes |
| **18**  | **Minor** | New features     |
| **2**   | **Patch** | Bug fixes        |

#### Major, Minor and Patch

**Major Version (4)** -> When changes are made to a package that are not compatible with older code, meaning the existing code may break.<br>
**Example**: **4**.18.2 → **5**.0.0

**Minor Version (18)** -> When new features are added to a package, but the existing code continues to work normally.<br>
**Example**: 4.**18**.2 → 4.**19**.0

**Patch Version (2)** -> When bugs are fixed in a package without adding any new features.<br>
**Example**: 4.18.**2** → 4.18.**3**

### Package Versions

A package version refers to a specific release or update of a package.
**For example:**

```
npm install express@4.18.2
```

This command will install the specific version 4.18.2 of Express.<br>
And if you write:

```
npm install express
```

Then, NPM will normally install the latest compatible published version of Express.

**What does ^ and ~ mean?**
You may have seen versions like these in `package.json`:

```json
{
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "~8.0.0"
  }
}
```

These symbols are used to control package version updates.

- `^` → Allows Minor and Patch updates.
- `~` → Allows only Patch updates.
- No symbol → Installs the exact version.
  These version ranges tell NPM which versions are acceptable during future installations or updates. The already installed package does not update automatically.

# 13. Some Important NPM Commands

### 1. npm install

Installs all packages (dependencies) listed in your package.json file.

- If you accidentally delete your `node_modules` folder but still have all your package information in `package.json`, simply run the `npm install` command. NPM will reinstall all the required packages and recreate the `node_modules` folder.

```
npm install
```

### 2. npm list

Shows all installed packages in your project, including their dependencies.

```
npm list
```

### 3. npm view express

Shows information about the Express package available on the npm registry.

```
npm view express
```

### 4. rmdir ./node_modules

Removes the node_modules directory from your project.

```
rmdir ./node_modules
```

Deleting the folder does not delete package.json or package-lock.json. You can reinstall the dependencies later by running npm install.

### 5. npm list -a

Shows the complete dependency tree, including nested dependencies.

```
npm list -a
```

### 6. npm view <package-name> <package.json property>

Shows a specific property or information about a package.

```
npm view express version
```

```
npm view express description
```

### 7. npm view <package-name> versions

Shows all published versions of a package.

```
npm view express versions
```

## 8. npm install <package-name>@<version>

Installs a specific version of a package.

```
npm install express@4.18.2
```

### 9. npm outdated

Checks which installed packages have newer versions available.

```
npm outdated
```

### 10. npm remove <package-name>

Removes an installed package from your project.

```
npm remove express
```

`npm remove` and `npm uninstall` both perform the same function.

### 11. npx npm-check-updates

Checks which packages have newer versions available, including versions outside your current version ranges.

```
npx npm-check-updates
```

If you find any package that needs to be updated, use this command. It will update all your project packages within the allowed version ranges.

```
 npx npm-check-updates -u
```

This command only updates `package.json`. To install or update the actual packages, run the following command afterward:

```
npm install
```

### 12. npm list express

Checks whether Express is installed and shows its installed version.

```
npm list express
```

### 13. npm outdated -g

Checks which globally installed packages have newer versions available.

```
npm outdated -g
```

### 14. npm update -g <package-name>

Updates a globally installed package.

```
npm update -g nodemon
```

### 15. npm remove -g <package-name>

Removes a globally installed package from your system.

```
npm remove -g nodemon
```

### 16. npm install --production

Installs only production dependencies and skips development dependencies.

```
npm install --production
```

| Command                      | Purpose                                                 |
| ---------------------------- | ------------------------------------------------------- |
| `npm install`                | Installs project dependencies.                          |
| `npm list`                   | Shows installed packages.                               |
| `npm view express`           | Shows Express package information.                      |
| `rmdir /s /q node_modules`   | Deletes the node_modules folder (Windows CMD).          |
| `npm list -a`                | Shows the complete dependency tree.                     |
| `npm view express version`   | Shows the latest Express version.                       |
| `npm view express versions`  | Shows all published Express versions.                   |
| `npm install express@4.18.2` | Installs a specific version.                            |
| `npm outdated`               | Checks for outdated project packages.                   |
| `npm remove express`         | Removes Express from the project.                       |
| `npm update`                 | Updates project packages within allowed version ranges. |
| `npx npm-check-updates`      | Checks for newer package versions.                      |
| `npm list express`           | Shows the installed Express version.                    |
| `npx npm-check-updates -u`   | Updates package versions in package.json.               |
| `npm outdated -g`            | Checks for outdated global packages.                    |
| `npm update -g nodemon`      | Updates a global package.                               |
| `npm remove -g nodemon`      | Removes a global package.                               |
| `npm install --production`   | Installs production dependencies only.                  |

# 14. Environment Variables

Environment Variables are variables that store sensitive or important information outside our source code.<br>
**For example:**

- Database password
- API keys
- Secret keys
- Port number
- Database URL

Instead of writing these values directly in our JavaScript code, we store them in a .env file.

### dotenv package

For use Environment Variables in Node.js we need to install dotenv package.

```
npm install dotenv
```

after that you need to create .env file.

### Create a .env file

Create a .env file in your project's root folder. <br>

**in .env file**

```js
PORT = 5000;
PASSWORD = mySecret123;
USERNAME = Atruba;
```

Access Environment Variables where you need, like this:

```js
require("dotenv").config();

console.log(process.env.PORT); // 5000
console.log(process.env.PASSWORD); //  mySecret123
console.log(process.env.USERNAME); //  Atruba
```

| Code          | Meaning                                                           |
| ------------- | ----------------------------------------------------------------- |
| `.env`        | A file where we store environment variables.                      |
| `dotenv`      | A package that loads variables from the `.env` file into Node.js. |
| `process.env` | Used to access environment variables in Node.js.                  |

# 15 .gitignore

**Important**: Add **.env** to **.gitignore**. This means Git will not upload the `.env` file to GitHub.

in **.gitignore**

```
.env
```

Environment variables are not automatically secret. You must add your `.env` file to `.gitignore` to prevent it from being uploaded to GitHub.
