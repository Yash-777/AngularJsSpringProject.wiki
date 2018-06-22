```node
D:\AngularProjects\Version2>ng new MyFirstApp --routing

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

D:\AngularProjects\Version2\MyFirstApp>ng serve
** NG Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200 **
Hash: 3ae4403f12d6f715fb31
Time: 7717ms
chunk    {0} polyfills.bundle.js, polyfills.bundle.js.map (polyfills) 195 kB {4} [initial] [rendered]
chunk    {1} main.bundle.js, main.bundle.js.map (main) 6.57 kB {3} [initial] [rendered]
chunk    {2} styles.bundle.js, styles.bundle.js.map (styles) 10.5 kB {4} [initial] [rendered]
chunk    {3} vendor.bundle.js, vendor.bundle.js.map (vendor) 2.53 MB [initial] [rendered]
chunk    {4} inline.bundle.js, inline.bundle.js.map (inline) 0 bytes [entry] [rendered]
webpack: Compiled successfully.

```