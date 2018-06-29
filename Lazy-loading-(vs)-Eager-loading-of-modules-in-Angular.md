<img src="https://pbs.twimg.com/media/C7enwtwVUAEAEem.jpg">

```
{ path: 'customers', loadChildren: 'app/customers/customers.module#CustomersModule' }
//                   Lazy Load   «  FolderNames  / FileName       #Class Name

{ path: 'Users', component: UsersComponent }
// Eager | Pre Load « Module exported components are imported in other Module directly.
```

```typescript
// AppModule
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

// CustomersModule
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { HttpClientModule } from '@angular/common/http';
```

[SlideShare](https://www.slideshare.net/EyalV/angular-2-ngmodule)

| Core | Feature | Shared |
| :--: | :--: | :--: |
| ![](https://image.slidesharecdn.com/ngmodule-161018112926/85/angular-2-ngmodule-5-320.jpg?cb=1476790214) | ![](https://image.slidesharecdn.com/ngmodule-161018112926/85/angular-2-ngmodule-6-320.jpg?cb=1476790214) | ![](https://image.slidesharecdn.com/ngmodule-161018112926/85/angular-2-ngmodule-7-320.jpg?cb=1476790214) |

----

```
src
├── app 
│   ├────────────────────────── Services
│   │                              └──
│   ├────────────────────────── Components
│   │                              └──
│   ├────────────────────────── Modules
│   ├── app.component.css          ├──Feature/PreLoad/EagerModule
│   ├── app.component.html         ├──Feature/LazyLoad/LazyModule
│   ├── app.component.spec.ts      ├──Shared/SharedModule
│   ├── app.component.ts           ├── 
│   └── app.module.ts              ├── Login/
├── favicon.ico                    ├── DashBoard/
└── index.html                     └── ...
```
#### [Dynamic Form](https://v2.angular.io/docs/ts/latest/cookbook/dynamic-form.html)

NOTE:
> * A class member cannot have the 'const' keyword.
> * If you want to use component templeate in some other module. Then you can use the component selector: 'my-component'.
But you can't use that selector in the same component. Example: [`Angular 4 with service`](https://stackblitz.com/edit/workshop-angular-modules-example-with-services?file=app%2Fapp.component.html)
> * If you want to use routerLink attribute for an HTML Element in Component the you need to import RouterModule in Module we use that component.
> Eg:
>	```
>	<a routerLink="/users/{{student.id}}">
>	/*
>	compiler.es5.js:1694 Uncaught Error: Template parse errors:
>	Can't bind to 'routerLink' since it isn't a known property of 'a'. ("
>	*/
>	import { RouterModule } from '@angular/router';
>	```