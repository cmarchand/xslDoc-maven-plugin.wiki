#xslDoc-maven-plugin

##Advanced configuration

By default, **xslDoc-maven-plugin** searches for xsl files in src/main/xsl. If your xsl are in another folder, you can define this like this :

    <plugin>
                <groupId>top.marchand.xml</groupId>
                <artifactId>xslDoc-maven-plugin</artifactId>
                <version>0.2-SNAPSHOT</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>xsl-doc</goal>
                        </goals>
                        <configuration>
                            <keepConfigFile>false</keepConfigFile>
                            <xslDirectories>
                                <xslDirectory>src/main/xsl</xslDirectory>
                                <xslDirectory>src/main/resources</xslDirectory>
                            </xslDirectories>
                        </configuration>
                    </execution>
                </executions>
            </plugin-->
