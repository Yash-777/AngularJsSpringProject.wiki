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
<img src="https://angular.io/generated/images/guide/architecture/compilation-context.png" height="150">

```node
D:\AngularProjects\Version2>ng new MyFirstApp --routing
```

_**Angular apps** are modular and Angular has its own modularity system called `NgModules`. Every **Angular app** has at least one `NgModule class`, the `root module`, which is conventionally named `AppModule` and resides in a file named **`app.module.ts`**. You launch your app by bootstrapping the root NgModule. An NgModule describes how the application parts fit together which are basic building blocks of an Angular application._
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_While a small application might have only one NgModule, most apps have many more feature modules. The root NgModule for an app is so named because it can include child NgModules in a hierarchy of any depth._

##### NgModules and JavaScript modules
The NgModule system is different from and unrelated to the JavaScript (ES2015) module system for managing collections of JavaScript objects. These are two different and complementary module systems. You can use them both to write your apps.
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_In JavaScript **each file is a module** and all objects defined in the file belong to that module. The module declares some objects to be public by marking them with the `export` key word. Other JavaScript modules use `import` statements to access public objects from other modules._

##### NgModule metadata
An NgModule is defined as a class decorated with `@NgModule`. The @NgModule decorator is a function that takes a single metadata object, whose properties describe the module. The most important properties are as follows.

`src/app/app.module.ts` _An app can have [any No.Of `@NgModule`](https://stackblitz.com/edit/multiple-ngmodules?file=src/app/app.component.ts) but Only in the root NgModule we should set bootstrap property._
```javascript
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent }  from './app.component';
import { AppRoutingModule } from './app-routing.module';

@NgModule({
  imports:      [ BrowserModule, AppRoutingModule ], // NgModule
  providers:    [ Logger ],        // Services to access in all parts of the app
  declarations: [ AppComponent ],  // The components, directives, and pipes that belong to this NgModule.
  // exports:      [ AppRoutingModule ],
  bootstrap:    [ AppComponent ]   // bootstrapped entry component
  // The main application view, called the root component, which hosts all other app views.
})
export class AppModule { }
```
`src/app/app-routing.module.ts`
```javascript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

const routes: Routes = [
  { path: 'customers', loadChildren: 'app/customers/customers.module#CustomersModule' },
  { path: 'orders',    loadChildren: 'app/orders/orders.module#OrdersModule' },
  { path: '', redirectTo: '', pathMatch: 'full' }
];

@NgModule({
  imports: [
    RouterModule.forRoot(routes)
  ],
  exports: [RouterModule], // routing details is maintained in other module and exported.
  providers: []
})
export class AppRoutingModule { }
```

NgModules provide a compilation context for their components. A root NgModule always has a root component that is created during bootstrap, but any NgModule can include any number of additional components, which can be loaded through the router or created through the template. The components that belong to an NgModule share a compilation context.

##### [Entry Components](https://angular.io/guide/entry-components)

 An entry component is any component that Angular loads imperatively. (An imperative sentence gives a command or make a polite request. eg: `Please be quiet the baby is sleeping`, `Go to work!`)
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There are two main kinds of entry components:
 * The bootstrapped root component.<br />
    Angular loads a root `AppComponent` dynamically because it's listed by type in **`@NgModule.bootstrap`**. ( Dynamic loading is a mechanism by which a computer program can, at run time, load a library into memory)
    ```javascript
    @NgModule({
        bootstrap: [AppComponent] // bootstrapped entry component
    });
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

##### Angular libraries 

<img src="https://angular.io/generated/images/guide/architecture/library-module.png" width="240" height="150">

Angular ships as a collection of JavaScript modules. You can think of them as library modules. Each Angular library name begins with the `@angular` prefix. Install them with the npm package manager and import parts of them with JavaScript import statements.

For example, import Angular's Component decorator from the @angular/core library like this:

```javascript
import { Component } from '@angular/core';
```
You also import NgModules from Angular libraries using JavaScript import statement add it to the `@NgModule` metadata `imports`

```javascript
import { BrowserModule } from '@angular/platform-browser';
@NgModule({
  imports:      [ BrowserModule ],
}
```

----

#### A component controls a patch of screen called a view.

| Class | Metadata | Template |
| :--: | :--: | :--: |
| <img src="https://angular.io/generated/images/guide/architecture/hero-component.png" alt="Component" width="200" height="115"> | <img src="https://angular.io/generated/images/guide/architecture/metadata.png" alt="Metadata"> | <img src="https://angular.io/generated/images/guide/architecture/template.png" alt="Template" width="200" height="114"> |

[Angular v2 Archive](https://v2.angular.io/docs/ts/latest/quickstart.html) « Angular applications are made up of components. A component is the combination of an HTML template and a component class that controls a portion of the screen.

`src/app/app.component.ts`
```javascript
import { Component } from '@angular/core';

@Component({
  selector: 'my-app',
  template: `<h1>Hello {{name}}</h1>`
})
export class AppComponent { name = 'Angular'; }

```
Every component begins with an @Component decorator function that takes a metadata object. The metadata object describes how the HTML template and component class work together.
<br />
The selector property tells Angular to display the component inside a custom <my-app> tag in the index.html.

`index.html (inside <body>)`
```html
  <body>
    <my-app>Loading AppComponent content here ...</my-app>
  </body>
```

##### [Feature Modules](https://angular.io/guide/feature-modules)
Feature modules are NgModules for the purpose of organizing code.

```node
D:\AngularProjects\Version2\MyFirstApp>ng generate module users
installing module
  create src\app\users\users.module.ts
  WARNING Module is generated but not provided, it must be provided to be used

D:\AngularProjects\Version2\MyFirstApp>ng generate component users/users
installing component
  create src\app\users\users\users.component.css
  create src\app\users\users\users.component.html
  create src\app\users\users\users.component.spec.ts
  create src\app\users\users\users.component.ts
  update src\app\users\users.module.ts

D:\AngularProjects\Version2\MyFirstApp>ng generate component users/user
installing component
  create src\app\users\user\user.component.css
  create src\app\users\user\user.component.html
  create src\app\users\user\user.component.spec.ts
  create src\app\users\user\user.component.ts
  update src\app\users\users.module.ts
```

##### [Lazy Loading Feature Modules](https://angular.io/guide/lazy-loading-ngmodules)

```node
D:\AngularProjects\Version2\MyFirstApp>ng generate module customers --routing
installing module
  create src\app\customers\customers-routing.module.ts
  create src\app\customers\customers.module.ts
  WARNING Module is generated but not provided, it must be provided to be used

D:\AngularProjects\Version2\MyFirstApp>ng generate component customers/customer-list
installing component
  create src\app\customers\customer-list\customer-list.component.css
  create src\app\customers\customer-list\customer-list.component.html
  create src\app\customers\customer-list\customer-list.component.spec.ts
  create src\app\customers\customer-list\customer-list.component.ts
  update src\app\customers\customers.module.ts
```
> My Observations
 * Feature Modules are **_created with out any routing_**, from the `*.module.ts` _export_ the **components**. So, that it can accessed in other Modules if it _import_ that `*.module`.
 * Lazy Loading Feature Modules are **_created with routing_**, these are routed as loadChildren as modeule.
 `app/LazyFeatur_Modules/moduleName.module#ModuleClassName`
```javascript
const routes: Routes = [
  {
    path: 'users',
    children: [
      { path: '', component: UsersComponent },
      { path: ':id', component: UserComponent, outlet: 'user-id' }
    ]
  },
  { path: 'customers', loadChildren: 'app/customers/customers.module#CustomersModule' },
  { path: '', redirectTo: '', pathMatch: 'full' }
];
```
`src/app/app.component.html`
```html
<h1>
  {{title}}
</h1>

<div>
  <button routerLink="">Home</button>
  <button routerLink="/customers">Customers</button>
  <button routerLink="/users">Users</button>
  <button routerLink="/users/:id">User</button>
  <div>
    <router-outlet></router-outlet>
  </div>
</div>
```

Last complication : if you lazy-load a module, which is now easy with Angular CLI.

```javascript
const routes: Routes = [
  { path: 'admin', loadChildren: './admin/admin.module#AdminModule' }
];
```

As it will be a different bundle and module, loaded only on demand by default, it’s not included in the global scope your app.
<br />
For components, it doesn’t change anything: you need to import again the CommonModule and other modules of components, like in any submodule.

For services, there is a difference:

 * you’ll still have access to services already provided in the app (like HttpClient and your own services),
 * but the services provided in your lazy-loaded module will only be available in this lazy-loaded module, not everywhere in your app.

```cmd
ng new customer-app --routing

// Navigate into the project
cd customer-app

// Create a feature module with routinglink, add a component.
ng generate module customers --routing
ng generate component customers/customer-list

ng generate module orders --routing
ng generate component orders/order-list

// Serve the application
ng serve
```

[`src/app/app.component.ts`](https://stackblitz.com/edit/multiple-ngmodules)
```javascript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root', // This content render in <app-root> element of src/index.html
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'Lazy loading feature modules';
}
```
`src/app/app.component.html` see above for this file content.
<br />
`src/index.html`
```html
<body>
  <app-root>Loading...</app-root>
</body>
```

A component and its template together define a view. A component can contain a view hierarchy, which allows you to define arbitrarily complex areas of the screen that can be created, modified, and destroyed as a unit. A view hierarchy can mix views defined in components that belong to different NgModules. This is often the case, especially for UI libraries.

<img src="https://angular.io/generated/images/guide/architecture/view-hierarchy.png" alt="View hierarchy" width="600" height="303">

_**When you create a component, it is associated directly with a single view, called the host view**. The host view can be the root of a view hierarchy, which can contain embedded views, which are in turn the host views of other components. Those components can be in the same NgModule, or can be imported from other NgModules. Views in the tree can be nested to any depth._

> The hierarchical structure of views is a key factor in the way Angular detects and responds to changes in the DOM and app data.

Exception Plunker [`tsconfig.json`](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) « TypeScript [Warning] transpiling to CommonJS, consider setting module: ["system" in typescriptOptions](https://embed.plnkr.co/?show=preview&show=app%2Fapp.component.ts) to transpile directly to System.register format, Its solution over [Stack](https://stackoverflow.com/a/42392398/5081877).

----

[Introduction to services and dependency injection](https://angular.io/guide/architecture-services)

| Service | [Dependency injection](https://v2.angular.io/docs/ts/latest/guide/dependency-injection.html) | services and dependency injection |
| :--: | :--: | :--: |
| <img src="https://angular.io/generated/images/guide/architecture/service.png" width="161" height="100"> | <img src="https://angular.io/generated/images/guide/architecture/dependency-injection.png" width="200" height="100"> |  <img src="https://angular.io/generated/images/guide/architecture/injector-injects.png" width="400" height="200"> |

----

[QuickStart](https://angular.io/guide/quickstart) « The Angular CLI is a command line interface tool that can create a project, add files, and perform a variety of ongoing development tasks such as testing, bundling, and deployment.

![CURD](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRPg-CWqdDvSZmEiXD76DeFwyjGFpsPr-HonVxx3l-Wjiw38g_-oQ)