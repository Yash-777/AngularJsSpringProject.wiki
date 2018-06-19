>  Note « You can Login|Authorize with GitHub account.

* [Angular University](https://angular-university.io/my-courses) <img src="https://angular-academy.s3.amazonaws.com/main-logo/main-page-logo-small-hat.png" height='30'> <sup>[Youtube](https://www.youtube.com/channel/UC3cEGKhg3OERn-ihVsJcb7A)</sup>

 * [Routing & Navigation](https://angular.io/guide/router), My [_Angular projects over `stackblitz`_](https://stackblitz.com/@Yash-777)
<br />The full source for the final version of the app can be seen and downloaded from the [live example](https://angular.io/generated/live-examples/router/stackblitz.html) / [download example](https://angular.io/generated/zips/router/router.zip).

---



Angular CLI form [NPM `@angular/cli`](https://www.npmjs.com/package/@angular/cli#generating-and-serving-an-angular-project-via-a-development-server) <sup>[packages depending on @angular/cli](https://www.npmjs.com/browse/depended/@angular/cli)</sup>

#### Installation
```
npm install -g @angular/cli
```

#### Updating Angular CLI
If you're using Angular CLI 1.0.0-beta.28 or less, you need to uninstall angular-cli package. It should be done due to changing of package's name and scope from angular-cli to @angular/cli:
```
npm uninstall -g angular-cli
npm uninstall --save-dev angular-cli
```
To update Angular CLI to a new version, you must update both the global package and your project's local package.

 * Global package:
```
npm uninstall -g @angular/cli
npm cache verify
# if npm version is < 5 then use `npm cache clean` 
npm install -g @angular/cli@latest
```
 * Local project package:
```
rm -rf node_modules dist # use rmdir /S/Q node_modules dist in Windows Command Prompt; use rm -r -fo node_modules,dist in Windows PowerShell 
npm install --save-dev @angular/cli@latest
npm install
```

----

<details open="">
  <summary> Sample Projects over GitHub « <a href="https://github.com/valor-software/angular2-quickstart" rel="nofollow">angular2-quickstart</a></summary>
  <p>
    Sample of how easy and fast to start hacking with Angular2 and ng2-bootstrap.
  </p>
</details>
