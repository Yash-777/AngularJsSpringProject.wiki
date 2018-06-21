#### [What is Angular?](https://angular.io/docs#what-is-angular)

_Angular is a platform that makes it easy to build applications with the web. Angular combines declarative templates, dependency injection, end to end tooling, and integrated best practices to solve development challenges. Angular empowers developers to build applications that live on the web, mobile, or the desktop_

| Mobile & desktop. | DEVELOP ACROSS ALL PLATFORMS |
| :--: | :-- |
| <img height="222" width="1000" src="https://angular.io/generated/images/marketing/home/responsive-framework.svg"> | Learn one way to build applications with Angular and reuse your code and abilities to build apps for any deployment target. For web, mobile web, native mobile and native desktop. |

> [_**TypeScript**_](https://www.typescriptlang.org/index.html) is a typed superset of JavaScript that compiles to plain JavaScript.

TypeScript compiles to clean, simple JavaScript code which runs on any browser, in Node.js, or in any JavaScript engine that supports ECMAScript 3 (or newer).

AngularJS 2 « The code samples are written using TypeScript. Most Angular code can be written with just the latest JavaScript, using [types](https://www.typescriptlang.org/docs/handbook/classes.html) for dependency injection, and using [decorators](https://www.typescriptlang.org/docs/handbook/decorators.html) for metadata.

---

> Responsive Single Page Application

[Image](https://medium.mybridge.co/top-10-angular-2-articles-for-the-past-month-v-june-37bb96b667a3) <img height="500" src="https://cdn-images-1.medium.com/max/1600/1*EnPWC_GnPfFcoiUYvLlDTw.jpeg">

#### [Node.js®](https://nodejs.org/en/) is a JavaScript runtime built on Chrome's V8 JavaScript engine.

Node allows you to spin up a lightweight web server to host your application locally in your system. NPM (Node Package Manager) comes with node.js by default. NPM allows you to manage your dependencies.

* To check if you have Node.js installed, run this command in your terminal: [Node and V8 versions](https://nodejs.org/en/docs/es6/#how-do-i-find-which-version-of-v8-ships-with-a-particular-version-of-node-js).
> NOTE: Set it's system path to installation folder « `C:\Program Files\nodejs\;`

```cmd
C:\Users\yashwanth.m>node --version
v6.10.2

C:\Users\yashwanth.m>node -p process.versions.v8
5.1.281.98
```

#### [_**npm javascript package manager**_](https://docs.npmjs.com/getting-started/what-is-npm)

npm makes it easy for JavaScript developers to share and reuse code, and makes it easy to update the code that you’re sharing, so you can build amazing things.

> _**npm is installed with Node.js**_
>
> npm is distributed with Node.js- which means that when you download Node.js, you automatically get npm installed on your computer.
> > To confirm that you have npm installed you can run this command in your terminal: [npm versions](https://www.npmjs.com/get-npm)
> >
> >```cmd
> >C:\Users\yashwanth.m>npm --version
> >3.10.10
> >```

To install and Remove a package use this commands « [npm-install](https://docs.npmjs.com/cli/install), [npm-uninstall](https://docs.npmjs.com/cli/uninstall)

npm consists of three distinct components:

 * Use the [**website**](https://npmjs.com/) to discover packages, set up profiles, and manage other aspects of your npm experience.<br /> For example, you can set up [Orgs](https://www.npmjs.com/features) (organizations) to manage access to public or private packages.
 * The [**registry**](https://docs.npmjs.com/misc/registry) is a large public database of JavaScript software and the meta-information surrounding it.
<br />[Associating a scope with a registry](https://docs.npmjs.com/misc/scope#associating-a-scope-with-a-registry)
```
npm login --registry=http://reg.example.com --scope=@myco
npm config set @myco:registry http://reg.example.com
```
 * The [**CLI**](https://docs.npmjs.com/cli/npm) runs from a terminal. This is how most developers interact with npm.

npm is the package manager for the Node JavaScript platform. It puts modules in place so that node can find them, and manages dependency conflicts intelligently.
<br />
_It is extremely configurable to support a wide variety of use cases. Most commonly, it is used to publish, discover, install, and develop node programs._

**npm puts stuff in** [**npm-folders**](https://docs.npmjs.com/files/folders). Packages are dropped into the **`node_modules folder`** under the prefix.
<br />
&nbsp;&nbsp;&nbsp;&nbsp;« Local install (default): puts stuff in ./node_modules of the current package root.<br />
&nbsp;&nbsp;&nbsp;&nbsp;« Global install (with -g): puts stuff in /usr/local or wherever node is installed.

Scoped packages are installed the same way, except they are grouped together in a sub-folder of the relevant node_modules folder with the name of that scope prefix by the **@** symbol, <br />e.g. `npm install @myorg/package` would place the package in `{prefix}/node_modules/@myorg/package`.

_**The scope folder (@myorg) is simply the name of the scope preceded by an @ symbol, and can contain any number of scoped packages.**_

A [scoped package]() is installed by referencing it by name, preceded by an **@** symbol, in npm install:
```cmd
npm install @myorg/mypackage
```
Or in [**`package.json`**](https://docs.npmjs.com/files/package.json):
```javascript
{
    "dependencies": {
      "@myorg/mypackage": "^1.3.0"
    }
}
```
Note that if the **@** symbol is omitted, in either case, npm will instead attempt to install from GitHub; `see npm-install.`

---

[Semantic Versioning](https://docs.npmjs.com/misc/semver)

As a consumer, you can specify which kinds of updates your app can accept in the package.json file.

Semantic Versioning uses three-part version number.

| 3	| . | 9 | . | 2 |
| :--: | :--: | :--: | :--: | :--: |
| major	| | minor | | patch |

| [bytearcher](https://bytearcher.com/articles/semver-explained-why-theres-a-caret-in-my-package-json/) | [jontejada](http://www.jontejada.com/blog/galvanize/talk/2016/01/18/semver/) |
| :--: | :--: |
| <img height="150" src="https://bytearcher.com/goodies/semantic-versioning-cheatsheet/wheelbarrel-only-w500.png" > | <img height="150" src="http://www.jontejada.com/blog/assets/semver05.png" > |

If you were starting with a package 3.9.2, this is how you would specify the ranges:

| Release | symbol | package.json | version range |
| :--: | :--: | :--: | :--: |
| Patch releases | tilde (~) | 3.9 or 3.9.x or ~3.9.4 | 3.9.* |
| Minor releases | caret (^) | 3 or 3.x or ^3.9.2 | 3.*.* |
| Major releases | | * or x | *.*.* |

#### _**[WIKI](https://en.wikipedia.org/wiki/Angular_(application_platform)) Google pledged to do twice-a-year upgrades. Major version will be released every six months because of Semantic Versioning.**_

##### Version 2.0.0

Angular 2.0 was announced at the ng-Europe conference 22-23. October 2014. The drastic changes in the 2.0 version created considerable controversy among developers. On April 30, 2015, the Angular developers announced that Angular 2 moved from Alpha to Developer Preview. Angular 2 moved to Beta in December 2015, and the first release candidate was published in May 2016. The final version was released on September 14, 2016.

##### Version 4.0.0

On 13 December 2016 Angular 4 was announced, skipping 3 to avoid a confusion due to the misalignment of the router package's version which was already distributed as v3.3.0. The final version was released on March 23, 2017. Angular 4 is backward compatible with Angular 2.
<br />
Angular version 4.3 is a minor release, meaning that it contains no breaking changes and that it is a drop-in replacement for 4.x.x.

Features in version 4.3

 * Introducing HttpClient, a smaller, easier to use, and more powerful library for making HTTP Requests.
 * New router life cycle events for Guards and Resolvers. Four new events: GuardsCheckStart, GuardsCheckEnd, ResolveStart, ResolveEnd join the existing set of life cycle event such as NavigationStart.
 * Conditionally disable animations.

---

[Updating Angular CLI](https://github.com/angular/angular-cli/blob/master/packages/angular/cli/README.md#updating-angular-cli)

NPM package [@angular/cli](https://www.npmjs.com/package/@angular/cli).

```
npm uninstall -g @angular/cli
npm install -g @angular/cli@1.2.6
```

cmd observed msg
```
C:\Users\yashwanth.m>ng --version
You are running version v6.10.2 of Node.js, which is not supported by Angular CLI v6.
The official Node.js version that is supported is 8.9 and greater.
```
