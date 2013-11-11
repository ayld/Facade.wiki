### Overview

The main feature of Facade is library minimization. It generally finds the classes your sources actually use and packages them in a single Jar.

### Usage

Like this:

```java
final JarFile jar = Minimizer
    .sources("/abs/path/to/java/sources")
    .libs("/abs/path/to/jar/dependencies") // this can be your Maven repo
    .getJar();

System.out.println("minimized jar is at: " + jar.getName());
```

You can also specify an output folder:

```java
final JarFile jar = Minimizer
    .sources("/abs/path/to/java/sources")
    .libs("/abs/path/to/jar/dependencies")
    .output("/abs/path/to/out/dir")
    .getJar();
```

#### Runtime Dependencies

Since your runtime dependencies can't be detected through source or `.class` files you can force the minimizer to explicitly include them:

```java
final JarFile jar = Minimizer
    .sources("/abs/path/to/java/sources")
    .libs("/abs/path/to/jar/dependencies")
    .forceInclude(
        new ClassName("com.sun.faces.config.ConfigureListener"),
        new ClassName("org.springframework.security.web.session.HttpSessionEventPublisher")
    )
    .getJar();
```

The classes you specify in `forceInclude` must be present in a Jar in the lib folder specified in the `libs` method.

You can also include whole jars if you're unsure which exact classes you need:

```java
final JarFile servletImpl = new JarFile(new File("/home/me/lib/specific-servlet-impl.jar"));
final JarFile jsfImpl = new JarFile(new File("/home/me/lib/javax.faces-2.2.4.jar"));

final JarFile jar = Minimizer
    .sources("/abs/path/to/java/sources")
    .libs("/home/me/lib")
    .forceInclude(
        serlvetImpl,
        jsfImpl
    )
    .getJar();
```

The jars specified in `forceInclude` have to again be in the directory specified in `libs`.