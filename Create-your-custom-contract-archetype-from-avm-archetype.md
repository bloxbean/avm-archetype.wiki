# Overview
The "avm-archetype" provides an template project to generate a Java Smart contract project through maven. By default, it generates a HelloAvm contract with corresponding test cases. This archetype is used from maven command line and IntelliJ IDEA to generate Java smart contract project.

But, in case you want to create your own avm archetype with your smart contract template, you can easily do so with the following steps.

You also may want to publish your archetype to 
      * Maven Central repository, so that other developers in Aion ecosystems can use it. 
      * Alternatively, if you only want to publish it only inside your organization, you can publish it to your company's internal maven repository.

But if you are publishing it to Maven Central, there is an option to make your archetype available in IntelliJ IDE. Please follow the simple process in #10 to register your archetype through Aion4j IDEA plugin.
 
1. Fork and clone avm-archetype project.
https://github.com/bloxbean/avm-archetype.git

2. Open the project in editor.
3. Edit project's pom.xml
   * Change groupId  and artifactId tags

     Example:
     ```
       <groupId>com.xxxx</groupId>
       <artifactId>mycontract</artifactId>
       <version>0.1-SNAPSHOT</version>
     ```

   *  Change "developers" and "license" sections.
   *  Change "scm" section to point to your git repository.
   *  If you are not planning to publish your archetype in maven central, you can comment or remove "profiles" section.

4. Edit src/main/resources/META-INF/maven/archetype-metadata.xml
   *  Change the defaultValue for "contractName" property to the contract name you want to use.
      
      Example:
      ```
        <requiredProperty key="contractName">
           <defaultValue>MyContract</defaultValue>
        </requiredProperty>
      ```
5.  Update contract / template source java files
   *  The archetype's template source java files are kept under src/main/resources/archetype-resources/src/main/java

   *  Update __contractName__.java file with your content. You can use ${package} and ${contractName} variables to dynamically replace package and class name values during project generation.
   *  If your project needs additional java files, you can create other java files in the same folder or sub-folders. You can use the ${package} and ${contractName} variable wherever required. During project generation, appropriate folders will be created based on the package in the source template. 

6.  Update contract test source files
   *  The archetype's test source java files are kept under src/main/resources/archetype-resources/src/test/java.
   *  Similar to source template, you can use ${package} and ${contractName}  variables to dynamically replace package and contract name values during project generation.
   *  You can also add additional test java files under this folder.

7.  Build archetype project
   * "mvn clean install" to build your archetype project. This will also install the archetype in the local maven repository on your computer.

8.  Test your custom archetype

   *  Now run the following maven command to generate a contract project.
   
   Example:
```
$> mvn archetype:generate -DarchetypeGroupId=org.aion4j -DarchetypeArtifactId=my-archetype -DarchetypeVersion=0.1-SNAPSHOT -DcontractName=TestContract
```

9. Once you are happy with your archetype project, now you can publish it to Maven central or your company's internal Maven repository. So that other can use your published archetype to generate project.

10. Incase you are publishing your archetype in Maven Central repository, you may want to make it available in the IntelliJ IDEA through Aion4j IDEA plugin. To do so, you can create an issue in the following GitHub repository.

https://github.com/bloxbean/aion4j-release

Approved archetype will be then added to https://github.com/bloxbean/aion4j-release/blob/master/archetypes. Aion4j IDEA plugin gets the archetypes from this file.

