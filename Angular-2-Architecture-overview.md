#### [Architecture overview](https://angular.io/guide/architecture)
Angular is a platform and framework for building client applications in HTML and TypeScript. Angular is itself written in TypeScript. It implements core and optional functionality as a set of TypeScript libraries that you import into your apps.

 * [Modules](https://angular.io/guide/architecture-modules)
 * Components
    * _Templates_
    * _Metadata_
    * _Data binding_
    * _Directives_
    * _Pipes_
 * Services and dependency injection

---

<img src="https://angular.io/generated/images/guide/architecture/module.png" width="240" height="150">
<img src="https://angular.io/generated/images/guide/architecture/library-module.png" width="240" height="150">
<img src="https://angular.io/generated/images/guide/architecture/compilation-context.png" height="150">


_**Angular apps** are modular and Angular has its own modularity system called `NgModules`. Every **Angular app** has at least one `NgModule class`, the `root module`, which is conventionally named `AppModule` and resides in a file named **`app.module.ts`**. You launch your app by bootstrapping the root NgModule. An NgModule describes how the application parts fit together which are basic building blocks of an Angular application._
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_While a small application might have only one NgModule, most apps have many more feature modules. The root NgModule for an app is so named because it can include child NgModules in a hierarchy of any depth._

##### NgModules and JavaScript modules
The NgModule system is different from and unrelated to the JavaScript (ES2015) module system for managing collections of JavaScript objects. These are two different and complementary module systems. You can use them both to write your apps.
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_In JavaScript **each file is a module** and all objects defined in the file belong to that module. The module declares some objects to be public by marking them with the `export` key word. Other JavaScript modules use `import` statements to access public objects from other modules._

##### NgModule metadata
An NgModule is defined as a class decorated with @NgModule. The @NgModule decorator is a function that takes a single metadata object, whose properties describe the module. The most important properties are as follows.


```javascript
// src/app/app.module.ts
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent }  from './app.component';
@NgModule({
  imports:      [ BrowserModule ], // NgModule
  providers:    [ Logger ],        // Services to access in all parts of the app
  declarations: [ AppComponent ],  // The components, directives, and pipes that belong to this NgModule.
  exports:      [ AppComponent ],
  bootstrap:    [ AppComponent ]   // bootstrapped entry component
  // The main application view, called the root component,
  // which hosts all other app views. Only the root NgModule should set this bootstrap property.
})
export class AppModule { }
```

NgModules provide a compilation context for their components. A root NgModule always has a root component that is created during bootstrap, but any NgModule can include any number of additional components, which can be loaded through the router or created through the template. The components that belong to an NgModule share a compilation context.

##### [Entry Components](https://angular.io/guide/entry-components)

 An entry component is any component that Angular loads imperatively. (An imperative sentence gives a command or make a polite request. eg: `Please be quiet the baby is sleeping`, `Go to work!`)
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There are two main kinds of entry components:
 * The bootstrapped root component.<br />
    Angular loads a root `AppComponent` dynamically because it's listed by type in **`@NgModule.bootstrap`**. ( Dynamic loading is a mechanism by which a computer program can, at run time, load a library into memory)
    ```javascript
    {    bootstrap: [AppComponent] // bootstrapped entry component  }
    ```
 * A component you specify in a route definition.
    ```javascript
    const routes: Routes = [
      {
        path: '',
        component: CustomerListComponent
      }
    ];
    ```
    All router components must be entry components. Because this would require you to add the component in two places (router and entryComponents) the Compiler is smart enough to recognize that this is a router definition and automatically add the router component into entryComponents.


----

#### A component controls a patch of screen called a view.

<img src="https://angular.io/generated/images/guide/architecture/template.png" alt="Template" width="200" height="114">

A component and its template together define a view. A component can contain a view hierarchy, which allows you to define arbitrarily complex areas of the screen that can be created, modified, and destroyed as a unit. A view hierarchy can mix views defined in components that belong to different NgModules. This is often the case, especially for UI libraries.