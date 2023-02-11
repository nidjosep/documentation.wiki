Spring is a popular, powerful and flexible Java framework that helps developers build robust and scalable Java applications quickly and effectively. It was first released in 2003 and has become one of the most widely used and well-regarded frameworks for building Java-based applications. One of the key benefits of using Spring is that it promotes modular, loosely coupled architecture, which can help developers to build highly maintainable and scalable applications.

# Inversion of Control (IoC) 
IoC is a design principle used in software engineering to invert control flow in a software application. The idea behind IoC is to allow the objects in an application to be loosely coupled. Traditionally, in a tightly-coupled system, objects call methods on other objects and control the flow of the application. With IoC, the control flow is inverted so that objects are given their dependencies rather than calling methods to obtain them.

IoC is often implemented using dependency injection, where dependencies are injected into an object by some external mechanism rather than the object is responsible for acquiring its dependencies. This can be done using various techniques, such as constructor injection, setter injection, or interface injection. Spring is an example of an IoC container.

# How Spring implements IoC

Inversion of Control (IoC) is implemented in the Spring framework through dependency injection. The Spring framework provides several ways to manage the dependencies between objects in an application, allowing you to achieve a high level of modularity and separation of concerns.

One of the main ways that Spring implements IoC is through the use of Beans. A Bean is a Java object managed by the Spring framework, and its dependencies are injected into it. You can define Beans in a configuration file or using annotations in your code.

E.g. Using XML configuration (traditional approach where the attribute **ref** (within the **property** tag) is used to refer to dependency beans)

```
<bean id="exampleBean" class="com.example.ExampleBean">
  <property name="dependency" ref="dependencyBean"/>
</bean>

<bean id="dependencyBean" class="com.example.DependencyBean"/>
```

E.g. implementing the same using annotations.
```
@Component
public class ExampleBean {
  @Autowired
  private DependencyBean dependency;
  // ...
}

@Component
public class DependencyBean {
  // ...
}
```

The ApplicationContext is a key interface in the Spring framework and provides access to the Spring container. It is responsible for creating and managing the lifecycle of beans and their dependencies, as well as providing a mechanism for resolving dependencies between beans. The ApplicationContext can be thought of as the heart of a Spring-based application and provides many important services to the application, such as:

* BeanFactory methods for accessing application components.
* Loading of configuration metadata such as bean definitions.
* Management of lifecycle events for beans.
* Access to message resources for internationalization purposes.
* The most common implementations of the ApplicationContext interface are the ClassPathXmlApplicationContext and the FileSystemXmlApplicationContext. These implementations allow you to specify the configuration metadata in an XML file, which is then loaded by the ApplicationContext at runtime.

In other words, the ApplicationContext is a superset of the BeanFactory and provides all of its features and additional ones as listed above.

# Spring - Main method

In the Spring framework, as the main method is static, we can use the application context to access required instances.
```
    public static void main(String[] args) {
        ApplicationContext context = new AnnotationConfigApplicationContext(ApplicationConfig.class);
        MyService myService = context.getBean(MyService.class);
        myService.greet();
    }
```

If we are using SpringBoot, we can use @SpringBootApplication:
```
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
```

The above-mentioned implementation is usually used for Restful implementations where @Controller, @Service annotated classes are expected to handle the rest. If we want the main to access Spring-managed instances and invoke methods on it:

```
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(Application.class, args);
        MyService myService = context.getBean(MyService.class);
        myService.greet();
    }
```

# @SpringBootApplication annotation
The @SpringBootApplication annotation combines several annotations commonly used in a Spring Boot application. It replaces the following annotations:

@Configuration: Indicates that the class contains one or more @Bean methods and serves as a source of bean definitions for the application context.

@EnableAutoConfiguration: Enables auto-configuration of the Spring Application Context, attempting to guess and configure beans that you are likely to need.

@ComponentScan: Enables component scanning, allowing Spring to find and register components, such as controllers, services, and repositories.

Additionally, when using the @SpringBootApplication annotation, you don't need to add the @PropertySource annotation, as it will automatically load properties from application.properties or application.yml in the classpath.

Using the @SpringBootApplication annotation, you can simplify your configuration and avoid adding the annotations one by one. The @SpringBootApplication annotation is a convenient way to start a new Spring Boot application, but if you need more fine-grained control over the configuration, you can use the individual annotations instead.

Without @SpringBootApplication, we might need a Configuration class with @Configuration and @ComponentScan annotations:
```
@Configuration
@ComponentScan(basePackages = "com.nidjosep.spring") //all beans defined inside the package will be managed by the framework
@PropertySource("classpath:application.properties") //load the resource file
public class ApplicationConfig {

    @Value("${greet.name}") //loads the property from the resource file
    private String name;
    @Bean
    @Profile("dev") //uses the bean if -Dspring.profiles.active is set as dev
    public MyService myServiceDev() {
        return new MyService(name);
    }

    @Bean
    @Profile("prod") //uses the bean if -Dspring.profiles.active is set as prod
    public MyService myServiceProd() {
        return new MyService("prod");
    }
}
```

# Bean Scopes
Spring provides several scopes for beans, which determine the lifecycle and visibility of a bean in the application context. The following are the most commonly used scopes in Spring:

* Singleton (default): The singleton scope means only one bean instance in the entire application context. This is the default scope for all beans.

* Prototype: The prototype scope means that a new instance of the bean is created every time it is requested from the application context.

* Request: The request scope is active only in the context of an HTTP request, and a new instance of the bean is created for each HTTP request. This scope is only available when using a web-aware ApplicationContext.

* Session: The session scope is active in the context of an HTTP session, and a new instance of the bean is created for each HTTP session. This scope is only available when using a web-aware ApplicationContext.

* Global session: The global session scope is similar to the session scope but is active across multiple web applications in a distributed environment. This scope is only available when using a web-aware ApplicationContext.
```
@Configuration
public class ApplicationConfig {

    @Bean
    @Scope("prototype")
    public MyBean myBean() {
        return new MyBean();
    }
}
```

# Spring AOP
Spring AOP is the aspect-oriented programming support in the Spring Framework. It provides a way to modularize cross-cutting concerns, such as logging, transaction management, and security, into reusable aspects. This can lead to a cleaner and more maintainable codebase and improved separation of concerns.

In Spring AOP, aspects are defined using plain Java classes and woven into the target object's bytecode at runtime using proxy-based or AspectJ-based approaches. The aspects can be applied to any object managed by the Spring IoC container, including POJOs (Plain Old Java Objects).

```
@Aspect
@Component
public class LoggingAspect {
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        System.out.println("Before method: " + joinPoint.getSignature().getName());
    }
}
```


