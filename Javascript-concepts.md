During our classes we got taught some Javascript concepts:
# Progressive enhancement

This means that when certain elements of the website don't work anymore, the website is still functioning. A good website should always have fallbacks to fallback to when certain elements don't work anymore. 
Always start by building your application with semantic HTMl then add the CSS onto it. Now you will be adding Javascript to enhance your application.
![image](https://user-images.githubusercontent.com/76910947/163269510-b2a0b2b4-5302-4e75-9c44-515bd9dd7b37.png)

Pro's 

* Better usability
* Maintainable
* Better end results

# API

With API's you can fetch data from and to your client side server. You would do this with javscript. For instance: I used the PokeAPI to always load a different pokemon when a user refreshes their page.

![image](https://user-images.githubusercontent.com/76910947/163270242-f281d611-e99f-44fe-b450-d3939e1cfa63.png)

# Hoisting
When programming in Javascript, variables can be declared after they have been used. In other words, a variable can be used before it has been declared. This is what is meant by Hoisting in Javascript.
Javascript only hoists declarations not initializations.
The rule is to declare your variables at the top to avoid bugs.

# Scopes
Scope determines the accessibility of variables
### Block scope

The blockscope was added when ES6 (2015) made it's first appearance. This introduced two ney keywords: const and let. var cannot have block scope from this point

### Local scope

Local variables can only be accessed from within the function. local variables have 
Local variables are created when a function starts, and deleted when the function is completed.

### Function scope

Javascript has a function scope: Each function creates a new scope Variables inside the function are not visible from outside the function



# Sources
https://www.w3schools.com/js/js_scope.asp