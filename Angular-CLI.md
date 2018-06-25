### [Use the CLI tool to quickly build Angular applications](https://v2.angular.io/docs/ts/latest/cli-quickstart.html).

Good tools make application development quicker and easier to maintain than if you did everything by hand.
<br />
_The Angular CLI is a command line interface tool that can create a project, add files, and perform a variety of ongoing development tasks such as testing, bundling, and deployment._

An Angular CLI project is the foundation for both quick experiments and enterprise solutions.

#### [Generating and serving an Angular project via a development server](https://github.com/angular/angular-cli/blob/master/packages/angular/cli/README.md#generating-and-serving-an-angular-project-via-a-development-server)
```node
ng new PROJECT-NAME
cd PROJECT-NAME
ng serve
```
Navigate to http://localhost:4200/. The app will automatically reload if you change any of the source files.

You can configure the default HTTP host and port used by the development server with two command-line options :
```node
ng serve --host 0.0.0.0 --port 4201
```

#### Generating Components, Directives, Pipes and Services

You can use the `ng generate` (or just `ng g`) command to generate Angular components:
<br />
_**You can find all possible blueprints in the table below:**_

| Scaffold | Usage |
| :-- | :-- |
| Component | `ng g component my-new-component` |
| Directive | `ng g directive my-new-directive` |
| Pipe | `ng g pipe my-new-pipe` |
| Service | `ng g service my-new-service` |
| Class | `ng g class my-new-class` |
| Guard | `ng g guard my-new-guard` |
| Interface | `ng g interface my-new-interface` |
| Enum | `ng g enum my-new-enum` |
| Module | `ng g module my-module` |

angular-cli will add reference to components, directives and pipes automatically in the `app.module.ts`. If you need to add this references to another custom module, follow this steps:

 1. `ng g module new-module` to create a new module
 2. call `ng g component new-module/new-component`

This should add the new component, directive or pipe reference to the new-module you've created.

----

#### [Angular CLI](https://cli.angular.io/) <sup>[QuickStart](https://angular.io/guide/quickstart)</sup>

A command line interface for Angular. The Angular CLI is a tool to initialize, develop, scaffold and maintain Angular applications
<br />
To install the Angular CLI:

![](https://cli.angular.io/images/cli-logo.svg)

The Angular CLI installs the necessary npm packages, creates the project files, and populates the project with a simple default app.

<details>
 <summary>Summary Goes Here</summary>
 ...this is hidden, collapsable content...
</details>

##### Why [skipped Angular 3](https://medium.com/@angularminds/comparison-between-angular-1-vs-angular-2-vs-angular-4-62fe79c379e3)

To prevent conflict of the router package version, the Angular team decided to skip the version 3 go straight for Angular v4. In this way again, all the core packages are aligned which will be easier to maintain and help avoid confusion in the future.

Angular Libraries

| NPM Packages | version | release |
| :-- | :--: | :--: |
| @angular/core | 2.3.0 | Minor |
| @angular/compiler | 2.3.0 | Minor |
| @angular/http | 2.3.0 | Minor |
| @angular/router | **3.3.0** | Majour |

> _**Angular 4 «**_ _In order to align this versions and avoid confusion in the future Angular team decided to go stright to Angular version 4._

----

ng serve builds the application and starts a web server.
```
ng serve [project]
```

Options:

<details open="">
  <summary>prod</summary>
  <p>
    <code>--prod</code>
  </p>
  <p>
    Flag to set configuration to "prod".
  </p>
</details>
<details>
  <summary>configuration</summary>
  <p>
    <code>--configuration</code> (alias: <code>-c</code>)
  </p>
  <p>
    Specify the configuration to use.
  </p>
</details>
<details>
  <summary>browser-target</summary>
  <p>
    <code>--browser-target</code>
  </p>
  <p>
    Target to serve.
  </p>
</details>
<details>
  <summary>port</summary>
  <p>
    <code>--port</code>
  </p>
  <p>
    Port to listen on.
  </p>
</details>
<details>
  <summary>host</summary>
  <p>
    <code>--host</code>
  </p>
  <p>
    Host to listen on.
  </p>
</details>
<details>
  <summary>proxy-config</summary>
  <p>
    <code>--proxy-config</code>
  </p>
  <p>
    Proxy configuration file.
  </p>
</details>
<details>
  <summary>ssl</summary>
  <p>
    <code>--ssl</code>
  </p>
  <p>
    Serve using HTTPS.
  </p>
</details>
<details>
  <summary>ssl-key</summary>
  <p>
    <code>--ssl-key</code>
  </p>
  <p>
    SSL key to use for serving HTTPS.
  </p>
</details>
<details>
  <summary>ssl-cert</summary>
  <p>
    <code>--ssl-cert</code>
  </p>
  <p>
    SSL certificate to use for serving HTTPS.
  </p>
</details>
<details>
  <summary>open</summary>
  <p>
    <code>--open</code> (alias: <code>-o</code>)
  </p>
  <p>
    Opens the url in default browser.
  </p>
</details>
<details>
  <summary>live-reload</summary>
  <p>
    <code>--live-reload</code>
  </p>
  <p>
    Whether to reload the page on change, using live-reload.
  </p>
</details>
<details>
  <summary>public-host</summary>
  <p>
    <code>--public-host</code>
  </p>
  <p>
    Specify the URL that the browser client will use.
  </p>
</details>
<details>
  <summary>serve-path</summary>
  <p>
    <code>--serve-path</code>
  </p>
  <p>
    The pathname where the app will be served.
  </p>
</details>
<details>
  <summary>disable-host-check</summary>
  <p>
    <code>--disable-host-check</code>
  </p>
  <p>
    Don't verify connected clients are part of allowed hosts.
  </p>
</details>
<details>
  <summary>hmr</summary>
  <p>
    <code>--hmr</code>
  </p>
  <p>
    Enable hot module replacement.
  </p>
</details>
<details>
  <summary>watch</summary>
  <p>
    <code>--watch</code>
  </p>
  <p>
    Rebuild on change.
  </p>
</details>
<details>
  <summary>hmr-warning</summary>
  <p>
    <code>--hmr-warning</code>
  </p>
  <p>
    Show a warning when the --hmr option is enabled.
  </p>
</details>
<details>
  <summary>serve-path-default-warning</summary>
  <p>
    <code>--serve-path-default-warning</code>
  </p>
  <p>
    Show a warning when deploy-url/base-href use unsupported serve path values.
  </p>
</details>
<details>
  <summary>optimization</summary>
  <p>
    <code>--optimization</code>
  </p>
  <p>
    Defines the optimization level of the build.
  </p>
</details>
<details>
  <summary>aot</summary>
  <p>
    <code>--aot</code>
  </p>
  <p>
    Build using Ahead of Time compilation.
  </p>
</details>
<details>
  <summary>source-map</summary>
  <p>
    <code>--source-map</code>
  </p>
  <p>
    Output sourcemaps.
  </p>
</details>
<details>
  <summary>eval-source-map</summary>
  <p>
    <code>--eval-source-map</code>
  </p>
  <p>
    Output in-file eval sourcemaps.
  </p>
</details>
<details>
  <summary>vendor-chunk</summary>
  <p>
    <code>--vendor-chunk</code>
  </p>
  <p>
    Use a separate bundle containing only vendor libraries.
  </p>
</details>
<details>
  <summary>common-chunk</summary>
  <p>
    <code>--common-chunk</code>
  </p>
  <p>
    Use a separate bundle containing code used across multiple bundles.
  </p>
</details>
<details>
  <summary>base-href</summary>
  <p>
    <code>--base-href</code>
  </p>
  <p>
    Base url for the application being built.
  </p>
</details>
<details>
  <summary>deploy-url</summary>
  <p>
    <code>--deploy-url</code>
  </p>
  <p>
    URL where files will be deployed.
  </p>
</details>
<details>
  <summary>verbose</summary>
  <p>
    <code>--verbose</code>
  </p>
  <p>
    Adds more details to output logging.
  </p>
</details>
<details>
  <summary>progress</summary>
  <p>
    <code>--progress</code>
  </p>
  <p>
    Log progress to the console while building.
  </p>
</details>