# Overview
The "avm-archetype" provides a template project to generate a Java Smart contract project through maven. By default, it generates a HelloAvm contract with corresponding test cases. This archetype can be used from maven command line or IntelliJ IDEA to generate Java smart contract project.

But, in case you want to create your own avm archetype with your smart contract template, you can easily do so with the following steps.

You may also want to publish your new archetype to


  - **Maven Central** repository, so that it is publicly available to other developers. (The guidelines for publishing on Maven Central can be found here [https://central.sonatype.org/pages/ossrh-guide.html](https://central.sonatype.org/pages/ossrh-guide.html) )

  - Alternatively, if you want to publish it only inside your organization, you can publish it to your company's internal maven repository.

But if you are publishing it to Maven Central ([https://repo.maven.apache.org/maven2/](https://repo.maven.apache.org/maven2/)), there is an option to make your archetype available in IntelliJ IDE. Please follow the simple process in #10 to register your archetype through Aion4j IDEA plugin.
 
# Steps

1. Fork and clone avm-archetype project.
[ https://github.com/bloxbean/avm-archetype.git]( https://github.com/bloxbean/avm-archetype.git)

2. Open the project in an editor. (Example: IntelliJ)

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
   *  Change the defaultValue for "contractName" property to the contract name you want to use. This is the default file name for the generated contract project. Developers can pass their own value during project generation through `-DcontractName=<name>` parameter.
      
      Example:
      ```
        <requiredProperty key="contractName">
           <defaultValue>MyContract</defaultValue>
        </requiredProperty>
      ```
5.  Update contract / template source java files
   *  The archetype's template source java files are kept under `src/main/resources/archetype-resources/src/main/java`

   *  Update `__contractName__.java` file with your contract's content. You can use `${package}` and `${contractName}` variables to dynamically replace package and class name values during project generation.

   *  If your project needs additional java files, you can create other java files in the same folder or sub-folders. You can use `${package}` and `${contractName}` variables wherever required. During project generation, appropriate folders will be created based on the package in the source template. 

6.  Update contract's test source files
   *  The archetype's test source java files are kept under `src/main/resources/archetype-resources/src/test/java`.

   *  Similar to source template, you can use `${package}` and `${contractName}`  variables to dynamically replace package and contract name values during project generation.

   *  You can also add additional test java files under this folder.

7.  Build archetype project
   * `mvn clean install` to build your archetype project. This will install the archetype binary in the local maven repository on your computer.

8.  Test your custom archetype

   *  Now run the following maven command to generate a contract project.
   
   Example:
```
$> mvn archetype:generate -DarchetypeGroupId=org.aion4j -DarchetypeArtifactId=<your_archetype_artifactId> -DarchetypeVersion=<your_archetype_version> -DcontractName=TestContract
```

9. Once you are happy with your archetype project, now you can publish it to Maven central or your company's internal Maven repository. So that other developer can use your published archetype to generate project.

10. In case you are publishing your archetype in Maven Central repository, you may want to make it available in the IntelliJ IDEA through Aion4j IDEA plugin. To do so, you can create an issue in the following GitHub repository.

https://github.com/bloxbean/aion4j-release

Approved archetype will be then added to [https://github.com/bloxbean/aion4j-release/blob/master/archetypes](https://github.com/bloxbean/aion4j-release/blob/master/archetypes). Aion4j IDEA plugin gets the archetypes from this file. Your archetype will be then available to other developers through IntelliJ.

