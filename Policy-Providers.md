(draft)

Policy Providers are PDP extensions to get policies for evaluation from various kinds of policy repositories: local filesystem, remote services, databases, etc. 

# Out-of-the-box Policy Providers
The following Policy Providers are provided out-of-the-box in open source: 

ID | Description | XML schema URL |Required Maven dependency|Implementation class
--- | --- | --- | --- | ---
`{http://authzforce.github.io/core/xmlns/pdp/5.0}` `StaticRefPolicyProvider` | Gets policies from a list of URLs to XACML Policy(Set) documents, each URL using any of the following schemes: `http`, `https`, `file`, `jar`, `classpath`.| [classpath:pdp.xsd](../../blob/master/pdp-engine/src/main/resources/pdp.xsd)|`org.ow2.authzforce`/`authzforce-ce-core-pdp-engine`/`9.0.1` (and later)|[org.ow2.authzforce.core.pdp.impl.policy.CoreRefPolicyProviderModule](../../blob/master/pdp-engine/src/main/java/org/ow2/authzforce/core/pdp/impl/policy/CoreRefPolicyProviderModule.java)
`{http://authzforce.github.io/core/xmlns/test/3}` `MongoDBBasedPolicyProvider` | Gets policies from a MongoDB database. | [classpath:org.ow2.authzforce.core.pdp.testutil.ext.xsd](../../blob/master/pdp-testutils/src/main/resources/org.ow2.authzforce.core.pdp.testutil.ext.xsd)|`org.ow2.authzforce`/`authzforce-ce-core-pdp-testutils`/`9.0.1` (and later)|[org.ow2.authzforce.core.pdp.testutil.ext.MongoDBRefPolicyProviderModule](../../blob/master/pdp-testutils/src/main/java/org/ow2/authzforce/core/pdp/testutil/ext/MongoDBRefPolicyProviderModule.java)

Column info:
* ID: XML {namespace}type to use to instantiate the extension in a PDP configuration file. The namespace is used in the PDP extensions schema to enable the extension, i.e. in the schema whose location is passed as `extensionXsdLocation` argument to `BasePdpEngine.getInstance(...)`, you must have an entry: `<xs:import namespace="http://authzforce.github.io/core/xmlns/test/3" />` (where `xs` would be the prefix associated to namespace `http://www.w3.org/2001/XMLSchema`), except for extensions implemented in package `org.ow2.authzforce.core.pdp.impl`;
* XML schema URL: `uri` value to be used in the XML catalog entry, i.e. in the XML catalog whose location is passed as `catalogLocation` argument to `BasePdpEngine.getInstance(...)`, you must have an entry: `<uri name="{the XML namespace in *ID* column}" uri="{the XML schema location}" />` , except for extensions implemented in package `org.ow2.authzforce.core.pdp.impl`. Follow the link to go to the XML schema where the extension's configuration format (XML type definition) is defined.
* Implementation class: Java implementation class.

# Using Policy Providers
If and only if the implementation class of the Policy Provider you want to use is in package `org.ow2.authzforce.core.pdp.impl`, jump to step 4 (skip 1 to 3).
1. Make sure the JAR corresponding to the *Required Maven dependency* in table above for the Policy Provider you wish to use, and its own dependencies, if any, are on the classpath.
1. Import the schema of the Policy Provider into the *extension activation* XSD file, e.g. `pdp-ext.xsd`, by adding a XSD `import` with `namespace` attribute only for each one - see *ID* column in table above for examples - like in [this example](../../blob/master/pdp-testutils/src/test/resources/pdp-ext.xsd). This *extension activation* XSD file is an XML schema that imports the schemas of all extensions you want to enable on the PDP, except for the ones in `org.ow2.authzforce.core.pdp.impl`. Therefore, if all extensions are in `org.ow2.authzforce.core.pdp.impl` package, you do not need such a file; else if you don't have such a `pdp-ext.xsd` yet, just create one from the example.
1. For each extension's schema imported in `pdp-ext.xsd`, add a `uri` entry mapping the namespace to the actual XML schema URL - see *XML schema URL* column in table above for examples - to the XML catalog file, e.g. `catalog.xml`, like in [this example](../../blob/master/pdp-testutils/src/test/resources/catalog.xml). If you don't have an XML catalog yet, just create one from the example.
1. In PDP configuration file, e.g. `pdp.xml`, sets the `refPolicyProvider` element to the wanted Policy Provider's XML type - see *ID* column in previous table - and the `rootPolicyProvider` element to type `{http://authzforce.github.io/core/xmlns/pdp/5.0}StaticRefBasedRootPolicyProvider` in order to make the PDP's root policy provided by the `refPolicyProvider` itself, like in [this example](../../blob/master/pdp-testutils/src/test/resources/org/ow2/authzforce/core/pdp/testutil/test/pdp.xml). If you don't have a PDP configuration file, just create one from the example.
1. Finally, in your code, in order to instantiate a PDP engine, use method `org.ow2.authzforce.core.pdp.impl.BasePdpEngine getInstance(final String confLocation, final String catalogLocation, final String extensionXsdLocation)` with aforementioned `pdp.xml`, `catalog.xml` and `pdp-ext.xsd` as `confLocation`, `catalogLocation`, and `extensionXsdLocation` arguments respectively.  

# Implementing new Policy Providers
If the Policy Providers listed in table above do not satisfy you, you may implement your own.
TODO: explain the process
<!--

The steps to make your own PDP Attribute Provider extension for AuthZForce go as follows:

#. Create a Maven project with ``jar`` packaging type.

#. Create an XML schema file with ``.xsd`` extension in the ``src/main/resources`` folder of your Maven project. Make
   sure this filename is potentially unique on a Java classpath, like your usual Java class names. One way to make sure
   is to use a filename prefix following the same conventions as the
   `Java package naming conventions <https://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html>`_. In this
   schema file, define an XML type for your attribute provider configuration format. This type must extend
   ``AbstractAttributeProvider`` from namespace ``http://authzforce.github.io/xmlns/pdp/ext/3``. You may use the
   `schema of AuthZForce Test Attribute Provider <https://github.com/authzforce/core/blob/release-5.0.2/src/test/resources/org.ow2.authzforce.core.test.xsd>`_
   (used for AuthZForce unit tests only) as an example. In this example, the XSD filename is
   ``org.ow2.authzforce.core.test.xsd`` and the defined XML type extending ``AbstractAttributeProvider`` is
   ``TestAttributeProvider``.

#. Copy the files ``bindings.xjb`` and ``catalog.xml``
   `from Authzforce source code <https://github.com/authzforce/core/blob/release-5.0.2/src/main/jaxb>`_ into the
   ``src/main/jaxb`` folder (you have to create this folder first) of your Maven project.

#. Add the following Maven dependency and build plugin configuration to your Maven POM:
  
   .. code-block:: xml
      :linenos:
 
      ...
      <dependencies>
       <dependency>
        <groupId>org.ow2.authzforce</groupId>
        <artifactId>authzforce-ce-core-pdp-api</artifactId>
        <version>7.1.1</version>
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
            <version>3.4.0</version>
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

TODO: mention the issue with unwanted generation of xacml objectfactory, to be excluded from jar.

#. Run Maven ``generate-sources``. This will generate the JAXB-annotated class(es) from the XML schema into the
   folder ``target/generated-sources/xjc``, one of which corresponds to your attribute provider XML type defined in the
   second step, therefore has the same name and also extends
   ``org.ow2.authzforce.xmlns.pdp.ext.AbstractAttributeProvider`` class corresponding to ``AbstractAttributeProvider``
   type in the XML schema. For example, in the case of the Authzforce *Test Attribute Provider* aforementioned, the corresponding generated class is
   ``org.ow2.authzforce.core.xmlns.test.TestAttributeProvider``. In your case and in general, we will refer to it as your
   *Attribute Provider Model Class*.

#. Create your Attribute Provider factory and concrete implementation class (as in the *Factory* design pattern). The factory class must be public, and extend
   ``org.ow2.authzforce.core.pdp.api.CloseableAttributeProviderModule.FactoryBuilder<APM>``, where ``APM`` stands for
   your *Attribute Provider Model Class*; and the factory class must have a public no-argument constructor or no constructor. You may use the
   `AuthZForce TestAttributeProviderModule class <https://github.com/authzforce/core/blob/release-5.0.2/src/test/java/org/ow2/authzforce/core/test/custom/TestAttributeProviderModule.java>`_
   (used for AuthZForce unit tests only) as an example. In this example, the static nested class ``Factory`` is the one
   extending ``CloseableAttributeProviderModule.FactoryBuilder<TestAttributeProvider>``. Such a class has a factory
   method ``getInstance(APM configuration)`` (``getInstance(TestAttributeProvider conf)`` in the example) that, from an
   instance of your ``APM`` representing the XML input (``TestAttributeProvider`` in the example), creates an instance
   of your Attribute Provider implementation class (``TestAttributeProviderModule`` in the example). Indeed, your Attribute Provider implementation class must implement the interface ``CloseableAttributeProviderModule`` (package ``org.ow2.authzforce.core.pdp.api``). To facilitate the implementation process, 
   instead of implementing this interface directly, you should extend ``BaseAttributeProviderModule`` (same package) in your implementation class, whenever possible. This class already implements the required interface. There are cases where it is not possible; for instance, since ``BaseAttributeProviderModule`` is an abstract class, if your implementation needs to extend another abstract class, you have no choice but to implement the interface directly, because a Java class cannot extend multiple abstract classes. In any case, as mandated by the interface, your implementation class must implement the method
   ``get(attributeGUID, attributeDatatype, context))`` in charge of actually retrieving the extra attributes
   (``TestAttributeProviderModule#get(...)`` in the example). The ``attributeGUID`` identifies an XACML attribute
   category, ID and Issuer that the PDP is requesting from your attribute provider; the ``attributeDatatype`` is the expected attribute datatype;
   and ``context`` is the request context, including the content from the current XACML Request and possibly extra
   attributes retrieved so far by other Attribute Providers.

#. When your implementation class is ready, create a text file ``org.ow2.authzforce.core.pdp.api.PdpExtension`` in
   folder ``src/main/resources/META-INF/services`` (you have to create the folder first) and put the fully qualified
   name of your implementation class on the first line of this file, like in the
   `example from Authzforce source code <https://github.com/authzforce/core/blob/release-5.0.2/src/test/resources/META-INF/services/org.ow2.authzforce.core.pdp.api.PdpExtension>`_.
   

#. Run Maven ``package`` to produce a JAR from the Maven project.

Now you have an Attribute Provider extension ready for integration into AuthZForce Server, as explained in the next section.

-->