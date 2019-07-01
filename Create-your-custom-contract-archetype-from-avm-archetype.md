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
   *  You can create 

6.  Update contract test source files
   *  The archetype's test source java files are kept under src/main/resources/archetype-resources/src/test/java.
   *  Similar to source template, you can use ${package} and ${contractName}  variables to dynamically replace package and contract name values during project generation.
   *
   

