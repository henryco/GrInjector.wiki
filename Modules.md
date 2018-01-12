#### Module declaration
The first thing you should know is that the dependency injector needs to declare at least one root module. In order to declare a class a module, it's enough just to add the `@Module` annotation. Modules can also include other modules and get dependencies on them, for this case annotation has field: 
``` Class<?>[] include() default {}; ```


#### Components binding
GrInjector allows you to automatically create and link components and provide them required dependencies. For this, the class component should be marked with the `@Component` annotation, and added to the module. For this case, `@Module` annotation has the following fields:
```
Class<?>[] components() default {};
Class<?>[] componentsRootClass() default {};
String[] componentsRootPath() default {};
```

#### Injection
To comply with the control inversion, that where it is necessary to introduce dependence should indicate where these dependencies are created and processed - in the module. For this, the annotation has fields: 
``` 
Class<?>[] targets() default {};           // eg. {ClassA.class, ClassB.class, ClaccC.class}
Class<?>[] targetsRootClass() default {};  // eg. net.henryco.some.package.SomeClass.class
String[] targetsRootPath() default {};     // eg. "net.henryco.some.package"
```
<br>

##### Example module class
![](https://raw.githubusercontent.com/henryco/GrInjector/master/DOC/Screenshot%20from%202018-01-12%2015-21-03.png)
