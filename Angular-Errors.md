#### Can’t bind to [‘ngModel’ since it isn’t a known property of ‘input’](http://jsconfig.com/solution-cant-bind-ngmodel-since-isnt-known-property-input/) <sup>[StackPost](https://stackoverflow.com/a/38892752/5081877)</sup>

Now, it is the time to update the code according to RC5 update of angular2, you just have to import FormsModule in your app.module.ts & your issue will get resolved. Let’s see how the updated code will look like:

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';
import { AppComponent } from './app.component';

@NgModule({
    imports: [ BrowserModule, FormsModule ],
    declarations: [ AppComponent ],
    bootstrap: [ AppComponent ]
})

export class AppModule { }
```

----

#### [ts] Module '"d:/AngularProjects/Version2/MyFirstApp/node_modules/rxjs/Rx"' [has no exported member 'of'](https://stackoverflow.com/a/50231643/5081877).

```typescript
import { of } from 'rxjs/observable/of';

my-first-app@0.0.0 D:\AngularProjects\Version2\MyFirstApp
+-- @angular/cli@1.2.6
  `-- rxjs@5.5.11

```

----

##### ERROR Error: Uncaught (in promise): Error: No provider for StudentDetailsService!

From a Module which is using a Service, Must provide service Name
<br />
`@NgModule({ providers: [ StudentDetailsService ] })`

```typescript
@NgModule({
  imports: [
    CommonModule,
    RouterModule,
    FormsModule
  ],
  providers: [ StudentDetailsService ],
  declarations: [UsersComponent, UserComponent],
  exports : [UsersComponent, UserComponent]
})
export class UsersModule {

}
```




