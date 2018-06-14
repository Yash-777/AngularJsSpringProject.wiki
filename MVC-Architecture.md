###### Model View Controller (MVC) software architecture pattern for developing web applications.

_**[Design patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book/) are important to write maintainable and reusable code. A pattern is a reusable solution that can be applied to commonly occurring problems in software design**_


###### MVC pattern overview <sup>[Chrome](https://developer.chrome.com/apps/app_frameworks#mvc)</sup>
MVC offers architectural benefits over standard JavaScript — it helps you write better organized, and therefore more maintainable code. This pattern has been used and extensively tested over multiple languages and generations of programmers.

MVC is commonly used for developing software that divides an application into three interconnected parts. _MVC is composed of three components:_
 * **Model** − The lowest level of the pattern which is responsible for maintaining data.
<br />Model is where the application’s data objects are stored. The model doesn’t know anything about views and controllers. When a model changes, typically it will notify its observers that a change has occurred.
 * **View** − This is responsible for displaying all or a portion of the data to the user.
<br />View is what's presented to the users and how users interact with the app. The view is made with HTML, CSS, JavaScript and often templates.
 * [**Controller**](https://developer.mozilla.org/en-US/Apps/Fundamentals/Modern_web_app_architecture/Controllers) − Software Code that controls the interactions between the Model and View.
<br />The controller is the decision maker and the glue between the model and view. The controller updates the view when the model changes. It also adds event listeners to the view and updates the model when the user manipulates the view.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/200px-MVC-Process.svg.png)
![](https://developer.chrome.com/static/images/mvc.png)

