#### [Angular 1 vs Angular 2](https://medium.com/@angularminds/comparison-between-angular-1-vs-angular-2-vs-angular-4-62fe79c379e3)

_Angular 2 is not an upgrade of Angular 1 but it is completely rewritten. Angular 2 uses TypeScript which is a superset of JavaScript (It doesn't mean only TypeScript but dart also). Angular 1.x was not built with mobile support in mind, where Angular 2 is mobile-oriented._

> **Angular 2 is a re-written version of Angular1 and not an update.**

| Angular1 | Angular2 |
| :-- | :-- |
| JavaScript | TypeScript<sup>[infoq.com](https://www.infoq.com/articles/Angular2-TypeScript-High-Level-Overview) [yakovfain.com](https://yakovfain.com/2016/02/19/angular-2-high-level-overview/)</sup> |
| MVC framework | component-based framework |
| <img src="https://image.slidesharecdn.com/angularforjavadevsunit2-151210115347/95/overview-of-the-angularjs-framework-13-638.jpg?cb=1449748603" width="500" height="300"> | <img src="https://yakovfain.files.wordpress.com/2016/02/ch1_angular2_workflow.png" width="500" height="300"> |
| Angular1 was based on controllers whose scope is now over. | Nowadays, the controllers are replaced by components and Angular 2 is completely component based. |

##### Component-based UI

The controller concept which was present in Angular v1.0 is eliminated in Angular v2.0. Angular v2.0 has changed to component based UI. This helps a developer to divide the applications in terms of components with desired features and enable to call required UI. These have helped to improve the flexibility and reusability as compared to Angular v1.0

<img src="https://res.infoq.com/articles/Angular2-TypeScript-High-Level-Overview/en/resources/img1.jpg"  height="300">
<img src="https://res.infoq.com/articles/Angular2-TypeScript-High-Level-Overview/en/resources/img2.jpg" height="300">

##### Performance improvements:

Performance improved in Angular 2.0 as compared to Angular 1.x. Bootstrap is now platform specific in angular 2.o. So if application is bootstrap from browser it will call different bootstrap as compare to mobile app. So for browser bootstrap package:angular2/platform/browser.dart is used.

For mobile loading [Apache Cordova](https://cordova.apache.org/) can be used to reduce loading time.

##### [Mobile Support](https://www.quora.com/What-is-the-difference-between-AngularJs-and-Angular-2)

Angular 2.0 has made it possible to accomplish the native applications for a mobile platform like React Native. Angular 2.0 provides application layer and the rendering layer. As need, any view can be rendered in runtime for the required component.

Angular 1.x was made for responsive and two way binding app. There was no mobile support. Although there are other libraries which make angular 1.x run on mobile. Angular 2.0 is made keeping in mind mobile oriented architecture. There are libraries i.e. Native script which help mobile Angular 2 mobile development fast. [Build Truly Native Mobile Apps with Angular | NativeScript](https://www.nativescript.org/nativescript-is-how-you-build-native-mobile-apps-with-angular). It also render same code in different way on browser as well as on mobile app.

![](https://d2odgkulk9w7if.cloudfront.net/images/default-source/default-album/cross-platform-rendering-angular.png?sfvrsn=3f0f09fe_0)

##### Goals

Separate [Angular 2 runtime into two layers](https://docs.google.com/document/d/1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E/mobilebasic) application layer and render layer. The application layer contains APIs and runtime that application code interacts with directly. The rendering layer provides a common protocol for performing UI updates. The split will allow Angular 2 applications to run in different environments/platforms while providing the same set of abstractions to application developers (or as Reactjs team likes to say: “learn once, write anywhere”).

[Growable form example:](https://www.manning.com/books/angular-2-development-with-typescript)

![](https://manning-content.s3.amazonaws.com/download/4/c92fcf1-f9cc-47dc-9dce-fda5afff9866/fig07-03_growable_form.gif)

##### [Angular 2 Rendering Architecture](https://docs.google.com/document/d/1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E/mobilebasic)

[Detailed Design](https://docs.google.com/document/d/1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E/edit#heading=h.nhg64961z5gu) « Angular is split into the following parts:

 * core: contains classes and behavior that execute in the application layer. These classes do not depend on platform APIs, such as HTML DOM.
 * render/api: provides the vocabulary and the protocol for the application layer to talk to the render layer. The main interfaces are the RenderCompiler and the Renderer. This API also has no dependencies on platform APIs.
 * renderer/proxy: Contains proxies that allow to use RenderCompilers and Renderers in other locations (e.g. WebWorkers, …).
 * render/dom/dom_renderer: is a renderer  implementation for the web browser. Each platform will provide its own renderer implementation.

The initial refactoring of the architecture won't include a proxy for the web-worker scenario.

<img alt="" src="https://docs.google.com/drawings/d/sE34__ICVqjX_nLigoMjnYg/image?parent=1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E&rev=268&h=450&w=522&ac=1" >
<img alt="" src="https://docs.google.com/drawings/d/sQTwJ3U-ccYUqiP0BOhRGVQ/image?parent=1M9FmT05Q6qpsjgvH1XvCm840yn2eWEg0PMskSQz7k4E&rev=1617&h=569&w=329&ac=1">

---

<img src="https://i.ytimg.com/vi/YtZLLtLoyOw/maxresdefault.jpg"  height="300">

