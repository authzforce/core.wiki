The XACML 3.0 Core standard allows to use extra policy/rule combining algorithms not defined in the standard. 
Before you can use such algorithms in Authzforce,
you must implement and provide it as an Combining Algorithm extension, or get it from a third party as such. 
The AuthZForce project also provides a separate Combining Algorithm extension example for documentation and testing purposes.
If you wish to make your own Combining Algorithm extension, read on the next section.
If you wish to test the example provided by AuthZForce or if you have another one ready for use, you may jump to the section 
`Integrating a Combining Algorithm extension into AuthZForce`_.

Making a Combining Algorithm extension
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The steps to make your own Combining Algorithm extension go as follows:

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

#. Create the Java implementation class, either extending class *org.ow2.authzforce.core.pdp.api.combining.BaseCombiningAlg<D>* 
   or, as second resort, implementing interface *org.ow2.authzforce.core.pdp.api.combining.CombiningAlg<D>*,
   where the type parameter ``D`` represents the type of elements combined by the algorithm implementation (policy or rule), 
   more precisely ``D`` must be one of the following:
   
   * ``org.ow2.authzforce.core.pdp.api.Decidable`` (recommended option) for a policy/rule combining algorithm implementation, 
     i.e. combining policies and rules equally. 
     For example, although the XACML standard specifies two distinct identifiers for the policy combining version and rule combining version of
     the *deny-unless-permit* algorithm, the normative algorithm specification in pseudo-code is the same, 
     and is actually implemented by one single Java class in AuthZForce. 
     We strongly recommend this type parameter for your implementation as it makes it more generic and maximizes its reuse.  
   * ``org.ow2.authzforce.core.pdp.api.policy.PolicyEvaluator`` for a policy-only combining algorithm, 
     e.g. the XACML Core standard *only-one-applicable* algorithm, or
     the *on-permit-apply-second* policy combining algorithm from 
     `XACML 3.0 Additional Combining Algorithms Profile Version 1.0 <http://docs.oasis-open.org/xacml/xacml-3.0-combalgs/v1.0/xacml-3.0-combalgs-v1.0.html>`_.
     You may use 
     `AuthZForce TestOnPermitApplySecondCombiningAlg class <https://github.com/authzforce/core/blob/release-5.0.2/src/test/java/org/ow2/authzforce/core/test/custom/TestOnPermitApplySecondCombiningAlg.java>`_
     (used for AuthZForce unit tests) as an example of implementation for this algorithm.
    
   This class must have a public no-argument constructor or no constructor.

#. When your implementation class is ready, create a text file ``org.ow2.authzforce.core.pdp.api.PdpExtension`` in
   folder ``src/main/resources/META-INF/services`` (you have to create the folder first) and put the fully qualified
   name of your implementation class on the first line of this file, like in the
   `example from Authzforce source code <https://github.com/authzforce/core/blob/release-5.0.2/src/test/resources/META-INF/services/org.ow2.authzforce.core.pdp.api.PdpExtension>`_.
   
#. Run Maven ``package`` to produce a JAR from the Maven project.

Now you have a Combining Algorithm extension ready for integration into AuthZForce Server, as explained in the next section.

Integrating a Combining Algorithm extension into AuthZForce
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This section assumes you have a Combining Algorithm extension in form of a JAR, typically produced by the process described in the previous section. 
You may use AuthZForce PDP Core Tests JAR if you only wish to test the examples in this documentation. 
This JAR is `available on Maven Central <http://repo1.maven.org/maven2/org/ow2/authzforce/authzforce-ce-core/5.0.2/authzforce-ce-core-5.0.2-tests.jar>`_.

Enabling a Combining Algorithm extension on AuthzForce
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Add a combiningAlgorithm element with corresponding ID as value inside the pdp element of the PDP configuration file (XML).