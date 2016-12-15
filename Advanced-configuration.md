#xslDoc-maven-plugin

##Advanced configuration

By default, **xslDoc-maven-plugin** searches for xsl files in src/main/xsl. If your xsl are in another folder, you can define this like this :

    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xslDoc-maven-plugin</artifactId>
      <version>0.2-SNAPSHOT</version>
      <configuration>
        <xslDirectory>src/main/program1/xsl</xslDirectory>
      </configuration>
    </plugin>

If you have many folders that contains xsl, you can define this like this :

    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xslDoc-maven-plugin</artifactId>
      <version>0.2-SNAPSHOT</version>
      <configuration>
        <xslDirectories>
          <xslDirectory>src/main/program1/xsl</xslDirectory>
          <xslDirectory>src/main/program2/xsl</xslDirectory>
        </xslDirectories>
      </configuration>
    </plugin>

You **can not** use both _xslDirectory_ and _xslDirectories_ ; if you do so, only xslDirectories will be used.

If you want to debug, and see the generated [gaulois-pipe](https://github.com/cmarchand/gaulois-pipe/wiki) config file, you can ask the plugin to not remove it :

    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xslDoc-maven-plugin</artifactId>
      <version>0.2-SNAPSHOT</version>
      <configuration>
        <keepConfigFile>true</keepConfigFile>
      </configuration>
    </plugin>

If you want to skip documentation generation, just define the same property that skips javadoc generation :

    mvn -Dmaven.javadoc.skip=true ...

Have fun !