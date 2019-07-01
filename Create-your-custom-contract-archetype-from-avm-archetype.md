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