#xslDoc-maven-plugin

##Advanced configuration

By default, **xslDoc-maven-plugin** searches for xsl files in src/main/xsl. If your xsl are in another folder, you can define this like this :

    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xslDoc-maven-plugin</artifactId>
      <version>0.5</version>
      <configuration>
        <xslDirEntries>
          <xslDirEntry>
            <xslDirectory>src/main/CopieEtCreationBase</xslDirectory>
          </xslDirEntry>
      </configuration>
    </plugin>

If you have many folders that contains xsl, you can define this like this :

    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xslDoc-maven-plugin</artifactId>
      <version>0.5</version>
      <configuration>
        <xslDirEntries>
          <xslDirEntry>
            <xslDirectory>src/main/CopieEtCreationBase</xslDirectory>
          </xslDirEntry>
          <xslDirEntry>
            <xslDirectory>src/main/CheckBC/xslt</xslDirectory>
          </xslDirEntry>
      </configuration>
    </plugin>

If you want to keep directories in index page generated, you can specify the number of directories level to keep ; it only affect the display on the index page.

    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xslDoc-maven-plugin</artifactId>
      <version>0.5</version>
      <configuration>
        <xslDirEntries>
          <xslDirEntry>
            <xslDirectory>src/main/CopieEtCreationBase</xslDirectory>
            <levelsToKeep>1</levelsToKeep>
          </xslDirEntry>
          <xslDirEntry>
            <xslDirectory>src/main/CheckBC/xslt</xslDirectory>
            <levelsToKeep>2</levelsToKeep>
          </xslDirEntry>
      </configuration>
    </plugin>

Hence, you will have a Directory CopieEtCreationBase, with its XSL undier, then a directory CheckBC/slt with its XSL under. If you do not, all XSL from various directories will be mixed under the same root.

If you want to debug, and see the generated [gaulois-pipe](https://github.com/cmarchand/gaulois-pipe/wiki) config file, you can ask the plugin to not remove it :

    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xslDoc-maven-plugin</artifactId>
      <version>0.5</version>
      <configuration>
        <keepConfigFile>true</keepConfigFile>
      </configuration>
    </plugin>

If you want to skip documentation generation, just define the same property that skips javadoc generation :

    mvn -Dmaven.javadoc.skip=true ...

Have fun !