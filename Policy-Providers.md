Policy Providers are PDP extensions to get policies for evaluation from various kinds of policy repositories: local filesystem, remote services, databases, etc. 

# Out-of-the-box Policy Providers
The following Policy Providers are provided out-of-the-box in open source: 

ID | Description | XML schema URL |Required Maven dependency|Implementation class
--- | --- | --- | --- | ---
`{http://authzforce.github.io/core/xmlns/pdp/6.0}` `StaticRefPolicyProvider` | Gets policies from a list of URLs to XACML Policy(Set) documents, each URL using any of the following schemes: `http`, `https`, `file`, `jar`, `classpath`.| [classpath:pdp.xsd](../blob/master/pdp-engine/src/main/resources/pdp.xsd)|`org.ow2.authzforce`/`authzforce-ce-core-pdp-engine`/`13.2.0` (and later)|[org.ow2.authzforce.core.pdp.impl.policy.CoreRefPolicyProvider](../blob/master/pdp-engine/src/main/java/org/ow2/authzforce/core/pdp/impl/policy/CoreRefPolicyProvider.java)
`{http://authzforce.github.io/core/xmlns/test/3}` `MongoDBBasedPolicyProvider` | Gets policies from a MongoDB database. | [classpath:org.ow2.authzforce.core.pdp.testutil.ext.xsd](../blob/master/pdp-testutils/src/main/resources/org.ow2.authzforce.core.pdp.testutil.ext.xsd)|`org.ow2.authzforce`/`authzforce-ce-core-pdp-testutils`/`13.2.0` (and later)|[org.ow2.authzforce.core.pdp.testutil.ext.MongoDbRefPolicyProvider](../blob/master/pdp-testutils/src/main/java/org/ow2/authzforce/core/pdp/testutil/ext/MongoDbRefPolicyProvider.java)

Column info:
* ID: XML {namespace}type to use to instantiate the extension in a PDP configuration file. The namespace is used in the PDP extensions schema to enable the extension, i.e. in the schema whose location is passed as `extensionXsdLocation` argument to [PdpEngineConfiguration#getInstance(...)](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-engine/latest/org/ow2/authzforce/core/pdp/impl/PdpEngineConfiguration.html#getInstance-java.lang.String-java.lang.String-java.lang.String-), you must have an entry: `<xs:import namespace="http://authzforce.github.io/core/xmlns/test/3" />` (where `xs` would be the prefix associated to namespace `http://www.w3.org/2001/XMLSchema`), except for extensions implemented in package `org.ow2.authzforce.core.pdp.impl`;
* XML schema URL: `uri` value to be used in the XML catalog entry, i.e. in the XML catalog whose location is passed as `catalogLocation` argument to [PdpEngineConfiguration#getInstance(...)](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-engine/latest/org/ow2/authzforce/core/pdp/impl/PdpEngineConfiguration.html#getInstance-java.lang.String-java.lang.String-java.lang.String-), you must have an entry: `<uri name="{the XML namespace in *ID* column}" uri="{the XML schema location}" />` , except for extensions implemented in package `org.ow2.authzforce.core.pdp.impl`. Follow the link to go to the XML schema where the extension's configuration format (XML type definition) is defined.
* Implementation class: Java implementation class.

# Using Policy Providers
If and only if the implementation class of the Policy Provider you want to use is in package `org.ow2.authzforce.core.pdp.impl`, jump to step 4 (skip 1 to 3).
1. Make sure the JAR corresponding to the *Required Maven dependency* in table above for the Policy Provider you wish to use, and its own dependencies, if any, are on the classpath.
1. Import the schema of the Policy Provider into the *extension activation* XSD file, e.g. `pdp-ext.xsd`, by adding a XSD `import` with `namespace` attribute only for each one - see *ID* column in table above for examples - like in [this example](../blob/master/pdp-testutils/src/test/resources/pdp-ext.xsd). This *extension activation* XSD file is an XML schema that imports the schemas of all extensions you want to enable on the PDP, except for the ones in `org.ow2.authzforce.core.pdp.impl`. Therefore, if all extensions are in `org.ow2.authzforce.core.pdp.impl` package, you do not need such a file; else if you don't have such a `pdp-ext.xsd` yet, just create one from the example.
1. For each extension's schema imported in `pdp-ext.xsd`, in the XML catalog file, e.g. `catalog.xml`, add a `uri` entry mapping the namespace to the actual XML schema URL - see *XML schema URL* column in table above for examples - like in [this example](../blob/master/pdp-testutils/src/test/resources/catalog.xml). If you don't have an XML catalog yet, just create one from the example.
1. In PDP configuration file, e.g. `pdp.xml`, set the `refPolicyProvider` element to the wanted Policy Provider's XML type - see *ID* column in previous table - and the `rootPolicyProvider` element to type `{http://authzforce.github.io/core/xmlns/pdp/6.0}StaticRefBasedRootPolicyProvider` in order to make the PDP's root policy provided by the `refPolicyProvider` itself, like in [this example](../blob/master/pdp-testutils/src/test/resources/org/ow2/authzforce/core/pdp/testutil/test/pdp.xml). If you don't have a PDP configuration file, just create one from the example.
1. Finally, in your code, in order to instantiate a PDP engine, use method [PdpEngineConfiguration#getInstance(confLocation, catalogLocation, extensionXsdLocation)](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-engine/latest/org/ow2/authzforce/core/pdp/impl/PdpEngineConfiguration.html#getInstance-java.lang.String-java.lang.String-java.lang.String-) with aforementioned `pdp.xml`, `catalog.xml` and `pdp-ext.xsd` as `confLocation`, `catalogLocation`, and `extensionXsdLocation` arguments respectively; then use the result as `configuration` argument to [BasePdpEngine(configuration) constructor](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-engine/latest/org/ow2/authzforce/core/pdp/impl/BasePdpEngine.html#BasePdpEngine-org.ow2.authzforce.core.pdp.impl.PdpEngineConfiguration-).  

# Making new Policy Providers

If the Policy Providers listed in table above are not enough for you, you may provide your own in a JAR - e.g. built by Maven - expected to be on the classpath and expected to contain the following:

1. An XML schema (XSD) file that defines your Policy Provider's configuration format, i.e. XML type, like the ones in *XML schema URL* column of table above. This XML type must extend `{http://authzforce.github.io/xmlns/pdp/ext/3}AbstractPolicyProvider`, e.g. `MongoDBBasedPolicyProvider` in [org.ow2.authzforce.core.pdp.testutil.ext.xsd](../blob/master/pdp-testutils/src/main/resources/org.ow2.authzforce.core.pdp.testutil.ext.xsd). Make sure the XSD file imports schema namespace `http://authzforce.github.io/xmlns/pdp/ext/3` at least, and its name/path is unique on the classpath by using the name or folder of your Java implementation package as prefix, following the same conventions as the [Java package naming conventions](https://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html); e.g. if the package is `com.mydomain.mysubdomain`, your XSD location inside the JAR should be something like `com.mydomain.mysubdomain.my-authzforce-extensions.xsd` or `com/mydomain/mysubdomain/my-authzforce-extensions.xsd`. If using Maven to build the JAR, this file should be located in your Maven project at `src/main/resources/com.mydomain.mysubdomain.my-authzforce-extensions.xsd` or `src/main/resources/com/mydomain/mysubdomain/my-authzforce-extensions.xsd` depending on your favorite naming convention. 

1. The JAXB-annotated classes derived from the previous XSD. One of these classes must extend ``org.ow2.authzforce.xmlns.pdp.ext.AbstractPolicyProvider``, let's call it the *AbstractPolicyProvider extension class*. If using Maven to build the JAR, you may generate these XSD-derived JAXB classes automatically by copying the files ``bindings.xjb`` and ``catalog.xml`` from [there](../tree/master/pdp-testutils/src/main/jaxb) to a specific folder of your Maven project, say ``src/main/jaxb`` (you have to create it first); and adding these lines (change values where necessary to match your setup) to the Maven POM:
   
   ```xml
   ...
      <dependencies>
       <dependency>
        <groupId>org.ow2.authzforce</groupId>
        <artifactId>authzforce-ce-core-pdp-api</artifactId>
        <!-- WARNING: make sure this version matches the version used by your authzforce-ce-core-pdp-engine JAR version, as mentioned in its Maven POM file. -->
        <version>15.2.0</version>
        <scope>provided</scope>
       </dependency>
       ...
      </dependencies> 
      ...

      <build>
       ...
       <plugins>
       ...
       <plugin>
            <groupId>org.jvnet.jaxb2.maven2</groupId>
            <artifactId>maven-jaxb2-plugin</artifactId>
            <version>0.14.0</version>
            <configuration>
               <!-- debug=true will generate JAXBDebug class. More info: https://github.com/highsource/maven-jaxb2-plugin/wiki/Miscellaneous -->
               <debug>false</debug>
               <strict>false</strict>
               <verbose>true</verbose>
               <removeOldOutput>true</removeOldOutput>
               <extension>true</extension>
               <useDependenciesAsEpisodes>true</useDependenciesAsEpisodes>
               <catalog>src/main/jaxb/catalog.xml</catalog>
               <bindingDirectory>src/main/jaxb</bindingDirectory>
               <bindingIncludes>
                  <include>bindings.xjb</include>
               </bindingIncludes>
               <schemaDirectory>src/main/resources</schemaDirectory>
            </configuration>
            <executions>
		<execution>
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
  
   If your Policy Provider's XSD imports extra namespaces besides `http://authzforce.github.io/xmlns/pdp/ext/3`, you need to modify the `catalog.xml` (add the `uri` entry mapping the namespace to corresponding XSD URL) and maven-jaxb2-plugin configuration above (adding an `episode` for the Maven artifact that provides the corresponding JAXB classes) to tell the XSD-to-Java generation tool where to find the extra corresponding XML schemas and JAXB-derived classes. [More info](https://github.com/highsource/maven-jaxb2-plugin/wiki). Finally, run Maven ``generate-sources`` to generate the JAXB-annotated class(es) into the folder ``target/generated-sources/xjc``. <!--
TODO: mention the issue with unwanted generation of xacml objectfactory, to be excluded from jar if the extension XSD imports .
-->
1. The Policy Provider factory and concrete implementation classes (as in the *Factory* design pattern). The factory class must be public, and extend [CloseableRefPolicyProvider.Factory&lt;AEC&gt;](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/policy/CloseableRefPolicyProvider.Factory.html), where ``AEC`` is the previously mentioned *AbstractPolicyProvider Extension Class*; and the factory class must have either a public no-argument constructor or no constructor. See [MongoDbRefPolicyProvider class](../blob/master/pdp-testutils/src/main/java/org/ow2/authzforce/core/pdp/testutil/ext/MongoDbRefPolicyProvider.java) for an example. In this example, the static nested class ``Factory`` is the one extending [CloseableRefPolicyProvider.Factory&lt;AEC&gt;](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/policy/CloseableRefPolicyProvider.Factory.html) where `AEC` is `org.ow2.authzforce.core.pdp.testutil.ext.xmlns.MongoDBBasedPolicyProvider`. The factory class method [CloseableRefPolicyProvider.Factory#getInstance(...)](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/policy/CloseableRefPolicyProvider.Factory.html#getInstance-CONF_T-org.ow2.authzforce.core.pdp.api.XmlUtils.XmlnsFilteringParserFactory-int-org.ow2.authzforce.core.pdp.api.expression.ExpressionFactory-org.ow2.authzforce.core.pdp.api.combining.CombiningAlgRegistry-org.ow2.authzforce.core.pdp.api.EnvironmentProperties-) creates an instance of [CloseableRefPolicyProvider](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/policy/CloseableRefPolicyProvider.html) (e.g. ``MongoDBRefPolicyProvider``) from the AEC instance (e.g. ``MongoDBBasedPolicyProvider``), i.e. XML configuration. Whenever possible, to facilitate the implementation, your [CloseableRefPolicyProvider](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/policy/CloseableRefPolicyProvider.html) implementation class may extend abstract class [BaseStaticRefPolicyProvider](https://static.javadoc.io/org.ow2.authzforce/authzforce-ce-core-pdp-api/15.2.0/org/ow2/authzforce/core/pdp/api/policy/BaseStaticRefPolicyProvider.html) which already implements [CloseableRefPolicyProvider](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/policy/CloseableRefPolicyProvider.html) with stub implementation. In any case, as mandated by the [CloseableRefPolicyProvider](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/policy/CloseableRefPolicyProvider.html) interface, your implementation class must implement the method [get(policyType, policyId...)](https://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/policy/RefPolicyProvider.html#get-org.ow2.authzforce.core.pdp.api.policy.TopLevelPolicyElementType-java.lang.String-java.util.Optional-java.util.Deque-org.ow2.authzforce.core.pdp.api.EvaluationContext-) in charge of actually retrieving the policy, given . For your implementation classes, you need `authzforce-ce-core-pdp-api` dependency (and indirect dependencies). If using Maven, use this dependency info in your POM:
   ```xml
       <dependency>
        <groupId>org.ow2.authzforce</groupId>
        <artifactId>authzforce-ce-core-pdp-api</artifactId>
        <!-- WARNING: make sure this version matches the version used by your authzforce-ce-core-pdp-engine JAR version, as mentioned in its Maven POM file. -->
        <version>15.2.0</version>
        <scope>provided</scope>
       </dependency>
   ```

1. When your Policy Provider implementation class is ready, you create a configuration file to enable AuthzForce extension manager to discover this new extension dynamically at runtime. AuthzForce extension mechanism is based on [Java native extension mechanism](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html#register-service-providers). In this regard, the [PdpExtension interface](http://javadoc.io/page/org.ow2.authzforce/authzforce-ce-core-pdp-api/latest/org/ow2/authzforce/core/pdp/api/PdpExtension.html) is the SPI, and your Policy Provider implementation must be registered as one of the *Service Provider* for this SPI. In short, all you have to do is create a configuration file `org.ow2.authzforce.core.pdp.api.PdpExtension` in folder `src/main/resources/META-INF/services` (you may have to create the folder first) and put the fully qualified name of your implementation class on the first line of this file (or a new line if there are others already there), like in the
   [example from AuthzForce source code](https://github.com/authzforce/core/blob/master/pdp-testutils/src/main/resources/META-INF/services/org.ow2.authzforce.core.pdp.api.PdpExtension). [More info](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html#register-service-providers).
   
1. Build your project JAR with Maven, then you may [use it on the PDP](#using-policy-providers).