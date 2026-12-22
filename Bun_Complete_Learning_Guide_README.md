# Bun.js --- Complete Learning Guide (Beginner to Advanced)

> A practical guide to understanding Bun, using it in Node.js projects,
> and deciding when to use it.

## Table of Contents

1.  [What is Bun?](#1-what-is-bun)
2.  [JavaScript, Engine, Runtime --- the basic
    concepts](#2-javascript-engine-runtime--the-basic-concepts)
3.  [What comes with Bun?](#3-what-comes-with-bun)
4.  [Bun vs Node.js](#4-bun-vs-nodejs)
5.  [How Bun works in a project](#5-how-bun-works-in-a-project)
6.  [Install Bun on Windows](#6-install-bun-on-windows)
7.  [Create your first Bun project](#7-create-your-first-bun-project)
8.  [Use Bun in an existing Node.js
    project](#8-use-bun-in-an-existing-nodejs-project)
9.  [Build an Express + TypeScript API with
    Bun](#9-build-an-express--typescript-api-with-bun)
10. [Important Bun commands](#10-important-bun-commands)
11. [Understanding package.json and
    bun.lock](#11-understanding-packagejson-and-bunlock)
12. [Environment variables and
    configuration](#12-environment-variables-and-configuration)
13. [Testing with Bun](#13-testing-with-bun)
14. [Bundling and building](#14-bundling-and-building)
15. [TypeScript: an important
    warning](#15-typescript-an-important-warning)
16. [Compatibility and common
    problems](#16-compatibility-and-common-problems)
17. [Security and production best
    practices](#17-security-and-production-best-practices)
18. [When should you choose Bun?](#18-when-should-you-choose-bun)
19. [Practice tasks](#19-practice-tasks)
20. [Quick revision](#20-quick-revision)
21. [Official resources](#21-official-resources)

------------------------------------------------------------------------

## 1. What is Bun?

**Bun is an all-in-one JavaScript and TypeScript toolkit.** It includes:

-   **Runtime:** runs JavaScript and TypeScript code outside the
    browser.
-   **Package manager:** installs and manages project dependencies.
-   **Test runner:** executes automated tests.
-   **Bundler:** combines application files and dependencies into build
    output.
-   **Additional tools:** includes utilities such as a formatter, linter
    and TypeScript checking tools.

Bun is designed to be compatible with much of the Node.js ecosystem. You
can use its package manager in an existing Node.js project, or run a
compatible project with the Bun runtime.

### A simple analogy

Think of a web development project as a restaurant:

  Development concept       Restaurant analogy
  ------------------------- ---------------------------------------------------
  JavaScript / TypeScript   The recipe
  Runtime                   The kitchen where the recipe is executed
  Package manager           The person who brings required ingredients
  Dependencies              Ingredients and equipment
  Test runner               The quality checker
  Bundler                   The process of preparing the final packaged order

Bun provides several of these tools in one installation.

## 2. JavaScript, Engine, Runtime --- the basic concepts

To understand Bun, first understand these three terms.

### 2.1 JavaScript

JavaScript is a programming language. It defines syntax and language
features such as variables, functions, objects, promises and classes.

Example:

``` js
const greeting = "Hello from JavaScript!";
console.log(greeting);
```

JavaScript itself does not define every feature needed to operate a
server, read a file or access the operating system.

### 2.2 JavaScript engine

A JavaScript engine reads and executes JavaScript code.

Examples:

-   **V8:** used by Node.js and Chromium-based browsers.
-   **JavaScriptCore (JSC):** used by Safari and by Bun.

An engine executes the language, but a server-side application also
needs APIs for networking, files, processes and other system tasks.

### 2.3 Runtime

A runtime combines a JavaScript engine with APIs and other facilities
that let JavaScript programs work in a particular environment.

For example:

-   Browser runtime: provides `window`, DOM APIs and browser features.
-   Node.js runtime: provides `process`, `Buffer`, filesystem APIs and
    server-side networking APIs.
-   Bun runtime: provides JavaScript execution plus Web APIs and many
    Node.js-compatible APIs.

### 2.4 How Node.js and Bun execute code

**Node.js (simplified):**

``` text
Your JavaScript / TypeScript
            |
            v
       Node.js runtime
            |
            v
        V8 engine
            |
            v
     Operating system
```

**Bun (simplified):**

``` text
Your JavaScript / TypeScript
            |
            v
         Bun runtime
            |
            v
    JavaScriptCore engine
            |
            v
     Operating system
```

Bun also has a built-in transpiler that can transform TypeScript and JSX
syntax so the runtime can execute it. This does not mean Bun
automatically performs full TypeScript type checking.

## 3. What comes with Bun?

### 3.1 Bun Runtime

Runs application files and package scripts.

``` bash
bun run src/index.ts
bun run dev
```

### 3.2 Bun Package Manager

Installs, updates and removes dependencies.

``` bash
bun install
bun add express
bun add -d typescript
bun remove express
```

### 3.3 Bun Test Runner

Runs tests without requiring a separate test runner for basic use.

``` bash
bun test
```

### 3.4 Bun Bundler

Bundles application code and dependencies.

``` bash
bun build ./src/index.ts --outdir ./dist
```

### 3.5 Other development tools

Depending on your Bun version, the CLI also provides tools for
formatting, linting and TypeScript checking. Check the official
documentation for the exact commands supported by your installed
version.

## 4. Bun vs Node.js

  -----------------------------------------------------------------------
  Topic                   Node.js                 Bun
  ----------------------- ----------------------- -----------------------
  JavaScript engine       V8                      JavaScriptCore

  Runtime                 Yes                     Yes

  TypeScript execution    Usually needs a tool or Built-in transpilation
                          build step, depending   
                          on setup                

  Package manager         npm is commonly         Bun package manager
                          included                

  Test runner             Node test runner or     Built-in Bun test
                          external tools          runner

  Bundler                 Usually external        Built-in Bun bundler
                          tooling                 

  Node.js API             Native environment      Broad, but not
  compatibility                                   identical

  Ecosystem               Very mature             Compatible with much of
                                                  the Node ecosystem
  -----------------------------------------------------------------------

### Is Bun always faster?

No runtime or package manager is fastest for every workload. Results
depend on the application, dependencies, operating system, configuration
and benchmark method. Bun is designed for speed, but you should
benchmark your own workload before making a production decision.

### Should Bun replace Node.js?

Not automatically. Node.js remains a mature, widely deployed runtime
with broad ecosystem support. Bun is a strong alternative, but
compatibility should be tested for your actual dependencies and
deployment environment.

## 5. How Bun works in a project

Imagine a backend project:

``` text
my-api/
├── src/
│   ├── app.ts
│   └── server.ts
├── tests/
│   └── app.test.ts
├── node_modules/
├── .env
├── .gitignore
├── package.json
├── bun.lock
└── tsconfig.json
```

Here is the role of each important item:

-   `src/`: your application source code.
-   `node_modules/`: installed dependency packages.
-   `.env`: local environment variables; do not commit secrets.
-   `package.json`: project metadata, scripts and dependency
    declarations.
-   `bun.lock`: exact dependency resolution recorded by Bun.
-   `tsconfig.json`: TypeScript compiler and editor configuration.

### What happens when you run `bun install`?

1.  Bun reads `package.json`.
2.  It resolves the required package versions.
3.  It downloads packages that are not already available in its cache.
4.  It installs dependencies into the project.
5.  It creates or updates `bun.lock`.

### What happens when you run `bun run dev`?

1.  Bun reads the `dev` script in `package.json`.
2.  It starts the command defined by that script.
3.  Your application code runs in the selected runtime.
4.  The server listens for incoming requests if your code starts an HTTP
    server.

## 6. Install Bun on Windows

Open PowerShell and run the official Windows installation command:

``` powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

After installation, close and reopen the terminal if necessary.

Check the installation:

``` bash
bun --version
bun --help
```

If `bun` is not recognized:

1.  Restart your terminal.
2.  Check whether Bun's installation directory is included in your PATH.
3.  Follow the official Windows installation troubleshooting guide.

Official installation guide: https://bun.com/docs/installation

## 7. Create your first Bun project

### Step 1 --- Create a directory

``` bash
mkdir bun-learning
cd bun-learning
```

### Step 2 --- Initialize the project

``` bash
bun init
```

Follow the prompts. Bun creates a basic project structure and a
`package.json`.

### Step 3 --- Create a TypeScript file

Create `index.ts`:

``` ts
const name: string = "Sohan";

function greet(user: string): string {
  return `Hello, ${user}! Welcome to Bun.`;
}

console.log(greet(name));
```

### Step 4 --- Run the file

``` bash
bun run index.ts
```

You can also run:

``` bash
bun index.ts
```

### Step 5 --- Add a script

In `package.json`, define a script:

``` json
{
  "scripts": {
    "dev": "bun --watch run index.ts",
    "start": "bun run index.ts"
  }
}
```

Then run:

``` bash
bun run dev
```

The watch option restarts the process when watched files change. For
larger applications, understand the exact watch behavior and configure
your workflow accordingly.

## 8. Use Bun in an existing Node.js project

One of Bun's useful features is that its package manager can work with
an existing project that has a `package.json`.

Suppose your current Node.js project uses npm:

``` text
my-node-api/
├── src/
├── package.json
├── package-lock.json
└── tsconfig.json
```

You can try Bun without rewriting your application.

### Step 1 --- Open the existing project

``` bash
cd my-node-api
```

### Step 2 --- Install dependencies with Bun

``` bash
bun install
```

Bun can read common npm, Yarn and pnpm lockfiles and migrate dependency
resolution to its own lockfile format.

### Step 3 --- Run an existing script

If `package.json` contains:

``` json
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

You can run:

``` bash
bun run dev
bun run build
bun run start
```

**Important:** Running `bun run dev` does not necessarily mean your
application is running on the Bun runtime. If the script explicitly
invokes `node`, it uses Node.js. If it invokes `tsx`, that tool is
involved. To run the application with Bun, define a script that invokes
Bun, for example:

``` json
{
  "scripts": {
    "dev": "bun --watch src/server.ts"
  }
}
```

Test the project carefully before changing the runtime used in
production.

## 9. Build an Express + TypeScript API with Bun

This example shows how Bun can run a familiar Node.js backend framework.

### Step 1 --- Initialize

``` bash
mkdir bun-express-api
cd bun-express-api
bun init
```

### Step 2 --- Install Express

``` bash
bun add express
bun add -d @types/express typescript
```

### Step 3 --- Create the source file

Create `src/server.ts`:

``` ts
import express from "express";

const app = express();

app.use(express.json());

app.get("/", (_req, res) => {
  res.json({
    success: true,
    message: "Express API running with Bun!",
  });
});

app.get("/users/:id", (req, res) => {
  res.json({
    userId: req.params.id,
  });
});

const PORT = Number(Bun.env.PORT) || 5000;

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

### Step 4 --- Add scripts

In `package.json`:

``` json
{
  "scripts": {
    "dev": "bun --watch src/server.ts",
    "start": "bun run src/server.ts"
  }
}
```

### Step 5 --- Start the API

``` bash
bun run dev
```

Open these URLs:

``` text
http://localhost:5000/
http://localhost:5000/users/123
```

Expected response from `/`:

``` json
{
  "success": true,
  "message": "Express API running with Bun!"
}
```

**Note:** This is a learning example. For a real API, add input
validation, centralized error handling, authentication, logging,
security headers, rate limiting and graceful shutdown as appropriate.

## 10. Important Bun commands

  --------------------------------------------------------------------------------------------------
  Purpose                 npm equivalent                Bun command
  ----------------------- ----------------------------- --------------------------------------------
  Initialize project      `npm init`                    `bun init`

  Install all packages    `npm install`                 `bun install`

  Add dependency          `npm install express`         `bun add express`

  Add dev dependency      `npm install -D typescript`   `bun add -d typescript`

  Remove package          `npm uninstall express`       `bun remove express`

  Run script              `npm run dev`                 `bun run dev`

  Run source file         `node index.js`               `bun run index.js`

  Run tests               Depends on test tool          `bun test`

  Execute package binary  `npx cowsay hello`            `bunx cowsay hello`

  Build bundle            Depends on bundler            `bun build ./src/index.ts --outdir ./dist`
  --------------------------------------------------------------------------------------------------

More useful commands:

``` bash
bun --version
bun --help
bun install --frozen-lockfile
bun update
bun outdated
bun remove package-name
bun test --watch
bun run
```

## 11. Understanding package.json and bun.lock

### package.json

This file describes your project and declares which packages it needs.

Example:

``` json
{
  "name": "bun-learning",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "bun --watch src/server.ts",
    "start": "bun run src/server.ts",
    "test": "bun test"
  },
  "dependencies": {
    "express": "^5.0.0"
  },
  "devDependencies": {
    "@types/express": "^5.0.0",
    "typescript": "^5.0.0"
  }
}
```

The version ranges above are examples, not recommendations for the
newest releases.

### bun.lock

`bun.lock` records the resolved dependency graph and package versions.
Commit it to Git so teammates and CI can install a consistent dependency
tree.

For reproducible installation:

``` bash
bun install --frozen-lockfile
```

Do not manually edit the lockfile unless you have a specific reason and
understand the format.

### Should I keep package-lock.json and bun.lock together?

For a project that has chosen Bun as its package manager, normally
commit `bun.lock` and avoid maintaining competing lockfiles. For teams
using npm or pnpm, agree on one package manager and its lockfile to
avoid inconsistent installs.

## 12. Environment variables and configuration

Bun can load `.env` files automatically in common project workflows.

Example `.env`:

``` env
PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
JWT_SECRET=replace-with-a-long-random-secret
```

Read a variable:

``` ts
const port = Bun.env.PORT;
const databaseUrl = Bun.env.DATABASE_URL;

console.log(port);
```

You can also use `process.env` in compatible code:

``` ts
const port = process.env.PORT;
```

### Security rules

-   Add `.env` to `.gitignore`.
-   Never commit real passwords, API keys or JWT secrets.
-   Provide a safe `.env.example` with placeholder values.
-   Validate required environment variables at application startup.
-   Use your hosting provider's secret/environment-variable manager in
    production.

Example `.gitignore`:

``` gitignore
node_modules/
.env
.env.*
!.env.example
dist/
coverage/
```

## 13. Testing with Bun

Bun includes a test runner with a Jest-like API.

Create `math.ts`:

``` ts
export function add(a: number, b: number): number {
  return a + b;
}
```

Create `math.test.ts`:

``` ts
import { describe, expect, test } from "bun:test";
import { add } from "./math";

describe("add()", () => {
  test("adds two numbers", () => {
    expect(add(2, 3)).toBe(5);
  });
});
```

Run:

``` bash
bun test
```

Run in watch mode:

``` bash
bun test --watch
```

Tests help verify that your functions and application behavior work as
expected. They do not replace integration, security or load testing.

## 14. Bundling and building

A bundler combines modules and dependencies into one or more output
files.

For example:

``` bash
bun build ./src/server.ts --outdir ./dist
```

The output can be used as part of a deployment workflow, depending on
the project and target environment.

**Important distinction:**

-   Running source code: `bun run src/server.ts`
-   Bundling code: `bun build ./src/server.ts --outdir ./dist`
-   Type checking: use TypeScript's compiler (`tsc --noEmit`) or a
    suitable checker

Bundling is not the same as type checking.

## 15. TypeScript: an important warning

This is one of the most important concepts to understand.

Bun can execute TypeScript by removing/transpiling TypeScript-specific
syntax. That does **not** mean it checks every type in your project
before running it.

Example:

``` ts
const age: number = "twenty";
```

This is a TypeScript type error. A transpilation-based runtime may still
execute the emitted JavaScript because type annotations are not runtime
validation.

For type checking, install TypeScript:

``` bash
bun add -d typescript
```

Then run:

``` bash
bunx tsc --noEmit
```

You can add a script:

``` json
{
  "scripts": {
    "typecheck": "tsc --noEmit"
  }
}
```

Run:

``` bash
bun run typecheck
```

Remember:

-   TypeScript types help during development.
-   Runtime validation checks actual incoming data.
-   A TypeScript type does not validate an HTTP request body.
-   Use a validation library such as Zod when validating external input.

## 16. Compatibility and common problems

Bun aims for broad Node.js compatibility, but compatibility is not
perfect in every package or environment.

Potential trouble areas include:

-   Packages that depend on undocumented Node.js behavior.
-   Native addons and platform-specific binaries.
-   Dependencies with complex install scripts.
-   Tools that assume a specific Node.js version or package manager.
-   Deployment environments that only support Node.js.

### Problem 1 --- A package does not install or work

Try:

1.  Read the package's installation documentation.
2.  Check whether it supports Bun.
3.  Check whether it requires a lifecycle script.
4.  Review the error from `bun install --verbose`.
5.  Test the same project with Node.js to identify whether the issue is
    Bun-specific.

Bun intentionally does not execute arbitrary dependency lifecycle
scripts by default. If a trusted package requires one, review it first
and configure `trustedDependencies` in `package.json` where appropriate.

Example:

``` json
{
  "trustedDependencies": ["some-native-package"]
}
```

Do not blindly trust unknown packages.

### Problem 2 --- TypeScript errors are not detected

Run:

``` bash
bunx tsc --noEmit
```

The runtime transpiler and TypeScript type checker have different
responsibilities.

### Problem 3 --- The project works in Node.js but fails in Bun

Check:

-   Node.js API compatibility.
-   Native dependencies.
-   Package installation scripts.
-   Module resolution and ESM/CommonJS behavior.
-   Environment variables and filesystem paths.

If the application depends on a feature Bun does not support reliably,
keep using Node.js for that project.

## 17. Security and production best practices

Bun does not automatically make an application secure. Application
security still depends on your code, dependencies, configuration and
deployment.

Recommended practices:

1.  Keep dependencies updated.
2.  Commit the lockfile.
3.  Use `bun install --frozen-lockfile` in CI.
4.  Review dependency lifecycle scripts before trusting packages.
5.  Keep secrets out of source control.
6.  Validate request data at runtime.
7.  Use parameterized database queries.
8.  Implement authentication and authorization correctly.
9.  Configure CORS, rate limits and security headers based on your
    application.
10. Add automated tests and monitor production errors.
11. Test your exact deployment target before switching runtimes.

### Example CI installation

``` bash
bun install --frozen-lockfile
bun run typecheck
bun test
```

Add a build command if your project needs one.

## 18. When should you choose Bun?

### Bun can be a good choice when:

-   You want a fast package installation workflow.
-   You want to run TypeScript directly during development.
-   Your dependencies are compatible with Bun.
-   You want an integrated runtime, package manager and test runner.
-   You are starting a project and can test the complete toolchain.

### Node.js can be a better choice when:

-   Your production environment specifically requires Node.js.
-   A dependency relies on Node-specific behavior that Bun does not
    support.
-   Your team already has a stable Node.js workflow.
-   You need the broadest possible compatibility with established
    tooling.

### Practical recommendation

You do not need to abandon Node.js to learn Bun.

A sensible learning path is:

1.  Keep your existing Node.js projects working.
2.  Install Bun alongside Node.js.
3.  Use `bun install` in a small test project.
4.  Run a simple TypeScript API with Bun.
5.  Test your database driver, authentication libraries and other
    dependencies.
6.  Compare behavior and performance under the same conditions.
7.  Choose a runtime based on compatibility, maintainability and
    measured results.

## 19. Practice tasks

Try these tasks in order.

### Beginner

-   [ ] Install Bun on Windows.
-   [ ] Check `bun --version`.
-   [ ] Create a project using `bun init`.
-   [ ] Run a JavaScript file.
-   [ ] Run a TypeScript file.
-   [ ] Create and run a `dev` script.

### Intermediate

-   [ ] Install Express using `bun add express`.
-   [ ] Create a GET API endpoint.
-   [ ] Add environment variables using `.env`.
-   [ ] Add TypeScript type checking using `tsc`.
-   [ ] Write tests using `bun:test`.
-   [ ] Generate and commit `bun.lock`.

### Advanced

-   [ ] Run an existing Node.js + Express project using Bun.
-   [ ] Test PostgreSQL connectivity using your chosen driver.
-   [ ] Test JWT authentication and password hashing dependencies.
-   [ ] Check native package compatibility.
-   [ ] Create a CI workflow that uses `bun install --frozen-lockfile`.
-   [ ] Benchmark the same API under Node.js and Bun with identical
    conditions.

## 20. Quick revision

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  What is Bun?                        An all-in-one JavaScript/TypeScript
                                      toolkit

  Is Bun a programming language?      No

  Is Bun a runtime?                   Yes

  Which engine does Bun use?          JavaScriptCore

  Which engine does Node.js use?      V8

  Can Bun run TypeScript?             Yes, through built-in transpilation

  Does that guarantee type checking?  No

  Can Bun install npm packages?       Yes, through its compatible package
                                      manager

  Can Bun run Express?                Yes, subject to compatibility

  What is `bun.lock`?                 Bun's dependency lockfile

  Does Bun make an API automatically  No
  secure?                             

  Must every Node.js project migrate  No
  to Bun?                             
  -----------------------------------------------------------------------

## 21. Official resources

Always prefer official documentation for current commands, compatibility
notes and installation instructions.

-   [Bun --- Official Documentation](https://bun.com/docs)
-   [Bun --- Installation](https://bun.com/docs/installation)
-   [Bun --- Runtime](https://bun.com/docs/runtime)
-   [Bun --- Package Manager](https://bun.com/docs/pm/cli/install)
-   [Bun --- Test Runner](https://bun.com/docs/test)
-   [Bun --- Bundler](https://bun.com/docs/bundler)
-   [Bun --- Node.js
    Compatibility](https://bun.com/docs/runtime/nodejs-apis)

------------------------------------------------------------------------

## Final takeaway

**Node.js and Bun are both JavaScript runtimes.** Node.js provides a
mature runtime ecosystem. Bun combines a runtime with an integrated
package manager, test runner and bundler.

The most important thing to remember is that Bun can be introduced
gradually into an existing Node.js project. You can first use Bun for
dependency installation and scripts, then test whether the application
itself is compatible with the Bun runtime.

Learn the concepts, experiment with a small API, test your dependencies,
and only then make a production decision.
