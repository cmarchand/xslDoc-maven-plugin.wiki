# xslDoc-maven-plugin

Generate XSL documentation inside your maven project as you generate the java documentation.

## As a report plugin

Use **xslDoc-maven-plugin** as a report plugin, and make your XSL documentation appear in your project site :

    <reporting>
      <plugins>
        <plugin>
          <groupId>top.marchand.xml</groupId>
          <artifactId>xslDoc-maven-plugin</artifactId>
          <version>0.1</version>
        </plugin>
      </plugins>
    </reporting>

When you execute mvn site, it adds a new report, **XSL Documentation**.

xslDoc-maven-plugin uses [xsl-doc](https://github.com/cmarchand/xsl-doc/wiki) behind the scene to generate documentation. If you have problems with documentation (you will have !), please file issues to [xsl-doc issues](https://github.com/cmarchand/xsl-doc/issues) ; if you have other problems with plugin, file issues [here](https://github.com/cmarchand/xslDoc-maven-plugin/issues).

Have fun !

#Warning

It seems this release does not work under Windows. I have to improve this.