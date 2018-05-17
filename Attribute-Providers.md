These are PDP extensions that enable the PDP to get attributes from
other sources than PEPs' requests. Such sources may be remote services, databases, etc. 
The AuthzForce project also provides a separate Attribute Provider example, for testing and documentation purposes only.
If you wish to make your own attribute provider, read on the next section.

# Making an Attribute Provider

The steps to make your own PDP Attribute Provider extension for AuthzForce go as follows:

1. Create a Maven project with `jar` packaging type.

1. Create an XML schema file with `.xsd` extension in the `src/main/resources` folder of your Maven project. Make
   sure this filename is potentially unique on a Java classpath, like your usual Java class names. One way to make sure
   is to use a filename prefix following the same conventions as the
   [Java package naming conventions](https://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html). In this
   schema file, define an XML type for your attribute provider configuration format. This type must extend
   `AbstractAttributeProvider` from namespace `http://authzforce.github.io/xmlns/pdp/ext/3`. You may use the
   [schema of AuthzForce Test Attribute Provider](https://github.com/authzforce/core/blob/master/pdp-testutils/src/main/resources/org.ow2.authzforce.core.pdp.testutil.ext.xsd)
   (used for AuthzForce unit tests only) as an example. In this example, the XSD filename is
   `org.ow2.authzforce.core.pdp.testutil.ext.xsd` and the defined XML type extending `AbstractAttributeProvider` is
   `TestAttributeProvider`.

1. Copy the files `bindings.xjb` and `catalog.xml`
   from [AuthzForce source code](https://github.com/authzforce/core/tree/master/pdp-engine/src/main/jaxb) into the
   `src/main/jaxb` folder (you have to create this folder first) of your Maven project.

1. Add the following Maven dependency and build plugin configuration to your Maven POM:
  
   ```xml
      ...
      <dependencies>
       <dependency>
        <groupId>org.ow2.authzforce</groupId>
        <artifactId>authzforce-ce-core-pdp-api</artifactId>
        <version>15.0.0</version>
       </dependency>
       ...
      </dependencies> 
      ...

      <build>
       ...
       <plugins>
        <plugin>
         <groupId>org.jvnet.jaxb2.maven2</groupId>
         <artifactId>maven-jaxb2-plugin</artifactId>
         <version>0.13.0</version>
         <configuration>
          <debug>false</debug>
          <strict>false</strict>
          <verbose>false</verbose>
          <removeOldOutput>true</removeOldOutput>
          <extension>true</extension>
          <useDependenciesAsEpisodes>false</useDependenciesAsEpisodes>
          <episodes>
           <episode>
            <groupId>org.ow2.authzforce</groupId>
            <artifactId>authzforce-ce-pdp-ext-model</artifactId>
            <version>7.2.0</version>
           </episode>
          </episodes>
          <catalog>src/main/jaxb/catalog.xml</catalog>
          <bindingDirectory>src/main/jaxb</bindingDirectory>
          <schemaDirectory>src/main/resources</schemaDirectory>
         </configuration>
         <executions>
          <execution>
           <id>jaxb-generate-compile-sources</id>
           <phase>generate-sources</phase>
           <goals>
            <goal>generate</goal>
           </goals>
          </execution>
         </executions>
        </plugin>
        ...
       </plugins>
      </build>
      ...
   ```

1. Run Maven `generate-sources`. This will generate the JAXB-annotated class(es) from the XML schema into the
   folder `target/generated-sources/xjc`, one of which corresponds to your attribute provider XML type defined in the
   second step, therefore has the same name and also extends
   `org.ow2.authzforce.xmlns.pdp.ext.AbstractAttributeProvider` class corresponding to `AbstractAttributeProvider`
   type in the XML schema. For example, in the case of the AuthzForce *Test Attribute Provider* aforementioned, the corresponding generated class is
   `org.ow2.authzforce.core.pdp.testutil.ext.xmlns.TestAttributeProvider`. In your case and in general, we will refer to it as your
   *Attribute Provider Model Class*.

1. Create your Attribute Provider factory and concrete implementation class (as in the *Factory* design pattern). The factory class must be public, and extend
   `org.ow2.authzforce.core.pdp.api.CloseableDesignatedAttributeProvider.FactoryBuilder<APM>`, where `APM` stands for
   your *Attribute Provider Model Class*; and the factory class must have a public no-argument constructor or no constructor. You may use the
   [AuthzForce TestAttributeProvider implementation class](https://github.com/authzforce/core/blob/master/pdp-testutils/src/main/java/org/ow2/authzforce/core/pdp/testutil/ext/TestAttributeProvider.java)
   (used for AuthzForce unit tests only) as an example. In this example, the static nested class `Factory` is the one
   extending `CloseableDesignatedAttributeProvider.FactoryBuilder<TestAttributeProvider>`. Such a class has a factory
   method `getInstance(APM config, ...)` (`getInstance(TestAttributeProvider conf, ...)` in the example) that, from an
   instance of your `APM` representing the XML input (`org.ow2.authzforce.core.pdp.testutil.ext.xmlns.TestAttributeProvider` in the example), creates an instance
   of your Attribute Provider implementation class (`org.ow2.authzforce.core.pdp.testutil.ext.TestAttributeProvider` in the example). Indeed, your Attribute Provider implementation class must implement the interface `CloseableDesignatedAttributeProvider` (package `org.ow2.authzforce.core.pdp.api`). To facilitate the implementation process, 
   instead of implementing this interface directly, you should extend `BaseDesignatedAttributeProvider` (same package) in your implementation class, whenever possible. This class already implements the required interface. There are cases where it is not possible; for instance, since `BaseDesignatedAttributeProvider` is an abstract class, if your implementation needs to extend another abstract class, you have no choice but to implement the interface directly, because a Java class cannot extend multiple abstract classes. In any case, as mandated by the interface, your implementation class must implement the method
   `get(attributeFQN, datatype, context)` in charge of actually retrieving the extra attributes
   (`TestAttributeProvider#get(...)` in the example). The `attributeFQN` identifies an XACML attribute's fully qualified name, i.e. category, ID and optional Issuer that the PDP is requesting from your attribute provider; the `datatype` is the expected attribute datatype; and `context` is the request context, including the content from the current XACML Request and possibly extra attributes retrieved so far by other Attribute Providers.

1. When your implementation class is ready, create a text file `org.ow2.authzforce.core.pdp.api.PdpExtension` in
   folder `src/main/resources/META-INF/services` (you have to create the folder first) and put the fully qualified
   name of your implementation class on the first line of this file, like in the
   [example from AuthzForce source code](https://github.com/authzforce/core/blob/master/pdp-testutils/src/main/resources/META-INF/services/org.ow2.authzforce.core.pdp.api.PdpExtension).
   

1. Run Maven `package` to produce a JAR from the Maven project.

Now you have an Attribute Provider extension ready for use by AuthzForce PDP engine, as explained in the next section.


# Using Attribute Providers

This section assumes you have an Attribute Provider extension in form of a JAR, typically produced by the process in the previous section. 
You may use AuthzForce PDP Core Tests JAR if you only wish to test the examples in this documentation. 
This JAR is [available on Maven Central](http://repo1.maven.org/maven2/org/ow2/authzforce/authzforce-ce-core-pdp-testutils/10.3.0/authzforce-ce-core-pdp-testutils-10.3.0.jar).

The steps to enable the PDP to use the Attribute Provider go as follows:
1. Make sure the JAR containing your Attribute Provider implementation with schema file, and its own dependencies, if any, are on the classpath.
1. Import your attribute provider XML schema into the PDP extensions (XML) schema file that will be used as *extensionXsdLocation* argument to method `PdpEngineConfiguration#getInstance(String,String,String)`, say `pdp-ext.xsd`, using `namespace` **only** (no `schemaLocation`), like in the [example from AuthzForce code](https://github.com/authzforce/core/blob/master/pdp-testutils/src/test/resources/pdp-ext.xsd)
   with this schema import for AuthzForce `TestAttributeProvider`:

   ```xml
      <xs:import namespace="http://authzforce.github.io/core/xmlns/test/3" />
   ```

1. Add a `uri` element to the XML catalog file `catalog.xml` that will be used as *catalogLocation* argument to method `PdpEngineConfiguration#getInstance(String,String,String)`, with your attribute provider XML namespace as `name` attribute value, and, the location of your XML schema
   file within the JAR, as `uri` attribute value, prefixed by `classpath:`. For example, in the
   [sample XML catalog from AuthzForce source code](https://github.com/authzforce/core/blob/master/pdp-testutils/src/test/resources/catalog.xml),
   we add the following line for AuthzForce `TestAttributeProvider`:

   ```xml
      <uri name="http://authzforce.github.io/core/xmlns/test/3" uri="classpath:org.ow2.authzforce.core.pdp.testutil.ext.xsd" />
   ```

1. In PDP configuration file that will be used as *confLocation* argument to method `PdpEngineConfiguration#getInstance(String,String,String)`, e.g. `pdp.xml`, add an `attributeProvider` element with the Attribute Provider's XML type as defined in its XML schema. How to add the element exactly is defined by [PDP configuration schema](https://github.com/authzforce/core/blob/master/pdp-engine/src/main/resources/pdp.xsd). If you don't have a PDP configuration file, just create one from [the test example](https://github.com/authzforce/core/blob/master/pdp-testutils/src/test/resources/org/ow2/authzforce/core/pdp/testutil/test/pdp.xml).
1. Finally, in your code, in order to instantiate a PDP engine, use method `org.ow2.authzforce.core.pdp.impl.PdpEngineConfiguration#getInstance(confLocation, catalogLocation, extensionXsdLocation)` with aforementioned `pdp.xml`, `catalog.xml` and `pdp-ext.xsd` as `confLocation`, `catalogLocation`, and `extensionXsdLocation` arguments respectively. Then refer to the [Java API section of the README](https://github.com/authzforce/core/blob/master/README.md#evaluating-requests-in-authzforce-native-api-most-efficient) for more information.