&emsp;["An Angular module class describes how the application parts fit together. Every application has at least one Angular module, the root module that you bootstrap to launch the application."](https://angular.io/docs/ts/latest/guide/appmodule.html)

&emsp;The Angular page detailing the module class explains a lot about it, however what was important for us was the RouterModule imports. This allowed us to do route configuration, letting the application change components. 
 
&emsp;General format is "{ path: '(something)', component: (a component) }"  
Path describes what's in the URL on that route. In our application, we found it useful to pass the ID of the teacher and student up into the URL so we could use it in future components. Component describes what component the route is to. The default path is the teacher one.