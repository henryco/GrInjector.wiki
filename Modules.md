### Module declaration
The first thing you should know is that the dependency injector needs to declare at least one root module. In order to declare a class a module, it's enough just to add the `@Module` annotation. Modules can also include other modules and get dependencies on them, for this case annotation has field: 
`Class<?>[] include() default {}; `

<br>

![](https://raw.githubusercontent.com/henryco/GrInjector/master/DOC/Screenshot%20from%202018-01-12%2015-21-03.png)

<br> 
The necessary module, before it will be used, should be added to the main library of dependencies of the library via static method call `GrInjector.addModules()` as example is shown below.

```java
public final class SomeMainClass {

	public static void main(String[] args) {
		GrInjector.addModules(ModuleGA.class);
		//Some application code below
	}
}
```

<br>

### Dependency recipients
To comply with the control inversion, that where it is necessary to introduce dependence should indicate where these dependencies are created and processed - in the module. For this, the annotation has fields: 
```java 
Class<?>[] targets() default {};           // eg. {ClassA.class, ClassB.class, ClaccC.class}
Class<?>[] targetsRootClass() default {};  // eg. net.henryco.some.package.SomeClass.class
String[] targetsRootPath() default {};     // eg. "net.henryco.some.package"
```
Instead of the fields listed above, you can use the `@TargetInterface` annotation which should note the interface in which dependency recipients are specified. The class of this interface should be passed to the module in the `@Module` annotation through its `targets` field. In order to specify the dependency receiver(s) in the interface, you should create a method marked with an `@Inject` annotation, in which case the recipients (targets) well be arguments of this method. The number of methods, as well as their names, do not matter.
An example of such an interface below.
```java
@TargetInterface
public interface ExampleTargetInterface {

	@Inject void inject(
		SomeControllerA target1,
		SomeControllerB target2
		// .
		// .
		// .
		// Other targets
	);
}
```

<br>


### Providing dependencies (beans)
To create your own bean, simply create a method in the module and mark it with `@Provide` annotation. Such a method can have arguments - dependencies that will be automatically provided to it. To create your own bean, just create a method in the module and mark it with `@Provide` annotation. Such a method can have arguments - dependencies that will be automatically created or found and provided to it. You should be careful to avoid self injecting otherwise you will fall into an infinite loop of recursive self-instancing.

<br>

### Components binding
Components are like beans that already defined outside the module (and also can be can be marked with `@Singleton`). GrInjector allows you to automatically create and link components and provide them required dependencies. For this, the class component should be marked with the `@Component` annotation, and added to the module. For this case, `@Module` annotation has the following fields:
```java
Class<?>[] components() default {};
Class<?>[] componentsRootClass() default {};
String[] componentsRootPath() default {};
```
<br>

### Singletons
To make the necessary component (or bean) a singleton, it's enough to mark it with `@Singleton` annotation and its instance will be created only once.

<br>

### Injection
