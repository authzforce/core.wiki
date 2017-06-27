With AuthZForce *Request Filter* extensions, you can support new ways of processing XACML Requests before evaluation by the PDP engine (e.g. used for implementing [XACML v3.0 Multiple Decision Profile Version 1.0 - Repeated attribute categories](http://docs.oasis-open.org/xacml/3.0/multiple/v1.0/cs02/xacml-3.0-multiple-v1.0-cs02.html#_Toc388943334)).

Before you can use such extensions in Authzforce API,
you must implement one or get it from a third party as such; 
and then you deploy it on Authzforce server and enable it on a specific domain. 
Beware that AuthZForce already provides a Request Filter implementing the functionality identified by 
*urn:oasis:names:tc:xacml:3.0:profile:multiple:repeated-attribute-categories* 
in `XACML v3.0 Multiple Decision Profile Version 1.0 (§3.3)`_. 
More information in section `Policy Decision (PDP) Properties`_.
If you wish to make your own Request Filter extension, read on the next section.
If you wish to test the example provided by AuthZForce or if you have another one ready for use, you may jump to the section 
`Integrating a Request Filter extension into AuthZForce`_.

TODO: mention natively supported Request Filters and give example.

Making a Request Filter extension
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The steps to make your own Request Filter extension for AuthZForce go as follows:

#. Create a Maven project with ``jar`` packaging type and following Maven dependency:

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

#. Create a Java class implementing interface ``org.ow2.authzforce.core.pdp.api.RequestFilter.Factory``.    
   This class must have a public no-argument constructor or no constructor.
   This factory class's main goal is to create instances of ``org.ow2.authzforce.core.pdp.api.RequestFilter``.
   As the latter is an interface, you need a concrete subclass for your implementation. 
   Instead of implementing the interface ``RequestFilter`` directly to do so, you should extend class 
   ``org.ow2.authzforce.core.pdp.api.BaseRequestFilter`` to facilitate the process whenever possible.
   You may use AuthZForce 
   `DefaultRequestFilter.LaxFilterFactory (resp. DefaultRequestFilter.StrictFilterFactory) class <https://github.com/authzforce/core/blob/release-5.0.2/src/main/java/org/ow2/authzforce/core/pdp/impl/DefaultRequestFilter.java>`_
   as an example for *-lax* (resp. *-strict*) request filter. 
   This class implements the minimal XACML 3.0 Core-compliant request filter identified by 
   ``urn:ow2:authzforce:feature:pdp:request-filter:default-lax`` (resp. ``urn:ow2:authzforce:feature:pdp:request-filter:default-strict``).

#. When your implementation class is ready, create a text file ``org.ow2.authzforce.core.pdp.api.PdpExtension`` in
   folder ``src/main/resources/META-INF/services`` (you have to create the folder first) and put the fully qualified
   name of your implementation class on the first line of this file, like in the
   `example from Authzforce source code <https://github.com/authzforce/core/blob/release-5.0.2/src/test/resources/META-INF/services/org.ow2.authzforce.core.pdp.api.PdpExtension>`_.
   
#. Run Maven ``package`` to produce a JAR from the Maven project.

Now you have a Request Filter extension ready for integration into AuthZForce Server, as explained in the next section.

Enabling a Request Filter extension
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Set the requestFilter attribute value to the ID corresponding to your implementation in the PDP configuration file (XML).