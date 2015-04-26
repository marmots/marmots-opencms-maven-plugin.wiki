1. Create the module in opencms
![Create the module in opencms](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image001.png)
![Module information](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image003.png)

2. Create resource type(s)
![Create a resource type](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image005.png)
![Resource type creation output](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image007.png)
![Create a resource type](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image009.png)
![Resource type creation output](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image011.png)

3. Publish and Export newly created module
![Export newly created module](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image013.png)
![Module export output](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image015.png)

4. Unzip exported module to a file system folder
![Unzip exported module to a file system folder](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image017.png)
![File system folder](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image021.png)

5. Open eclipse and create a new maven project
![New maven project](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image023.png)
![Simple project, skip archetype selection](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image025.png)
![Enter project information](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image029.png)

6. Create /src/main/opencms folder and copy all content from previous module unzip destination folder
![project layout](https://github.com/marmots/marmots-opencms-maven-plugin/blob/master/wiki-img/image039.png)
(NOTE: to view module configuration file - .config - in elcipse you can rename it to module-config.xml, the plugin will rename this file when publishing or generating module package)

7.- Edit pom.xml

`
	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>
	
	  <groupId>org.marmots.opencms.samplesite</groupId>
	  <artifactId>marmots-sample-site</artifactId>
	  <version>0.0.1-SNAPSHOT</version>
	
	  <name>marmots-sample-site</name>
	  <description>marmots-sample-site</description>
	
	  <properties>
	    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
	    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
	    <java.version>1.8</java.version>
	  </properties>
	
	  <dependencies>
	    <dependency>
	      <groupId>org.marmots.opencms</groupId>
	      <artifactId>marmots-opencms-maven-plugin</artifactId>
	      <version>0.0.1-SNAPSHOT</version>
	      <type>maven-plugin</type>
	    </dependency>
	  </dependencies>
	  
	  <build>
	    <plugins>
	      <plugin>
	        <groupId>org.apache.maven.plugins</groupId>
	        <artifactId>maven-compiler-plugin</artifactId>
	        <version>3.3</version>
	        <configuration>
	          <source>${java.version}</source>
	          <target>${java.version}</target>
	          <compilerArgument>-Xlint:all</compilerArgument>
	          <showWarnings>true</showWarnings>
	          <showDeprecation>true</showDeprecation>
	        </configuration>
	      </plugin>
	
	      <plugin>
	        <groupId>org.apache.maven.plugins</groupId>
	        <artifactId>maven-dependency-plugin</artifactId>
	        <version>2.10</version>
	        <executions>
	          <execution>
	            <id>copy-dependencies</id>
	            <phase>package</phase>
	            <goals>
	              <goal>copy-dependencies</goal>
	            </goals>
	            <configuration>
	              <outputDirectory>${project.build.directory}/lib</outputDirectory>
	              <overWriteReleases>false</overWriteReleases>
	              <overWriteSnapshots>false</overWriteSnapshots>
	              <overWriteIfNewer>true</overWriteIfNewer>
	              <excludeTransitive>true</excludeTransitive>
	              <excludeArtifactIds>marmots-opencms-maven-plugin</excludeArtifactIds>
	            </configuration>
	          </execution>
	        </executions>
	      </plugin>
	
	      <plugin>
	        <groupId>org.marmots.opencms</groupId>
	        <artifactId>marmots-opencms-maven-plugin</artifactId>
	        <version>0.0.1-SNAPSHOT</version>
	        <executions>
	          <execution>
	            <id>publish</id>
	            <phase>compile</phase>
	            <goals>
	              <goal>publish</goal>
	            </goals>
	            <configuration>
	              <url>smb://Admin:admin@localhost:1446/OPENCMS/</url>
	              <module>org.marmots.opencms.samplesite</module>
	            </configuration>
	          </execution>
	          <execution>
	            <id>module</id>
	            <phase>package</phase>
	            <goals>
	              <goal>module</goal>
	            </goals>
	            <configuration>
	              <module>org.marmots.opencms.samplesite</module>
	            </configuration>
	          </execution>
	        </executions>
	      </plugin>
	    </plugins>
	
	    <pluginManagement>
	      <plugins>
	        <!--This plugin's configuration is used to store Eclipse m2e settings only. It has no influence on the Maven build itself. -->
	        <plugin>
	          <groupId>org.eclipse.m2e</groupId>
	          <artifactId>lifecycle-mapping</artifactId>
	          <version>1.0.0</version>
	          <configuration>
	            <lifecycleMappingMetadata>
	              <pluginExecutions>
	                <pluginExecution>
	                  <pluginExecutionFilter>
	                    <groupId>
	                      org.marmots.opencms
	                    </groupId>
	                    <artifactId>
	                      marmots-opencms-maven-plugin
	                    </artifactId>
	                    <versionRange>
	                      [0.0.1-SNAPSHOT,)
	                    </versionRange>
	                    <goals>
	                      <goal>module</goal>
	                    </goals>
	                  </pluginExecutionFilter>
	                  <action>
	                    <ignore></ignore>
	                  </action>
	                </pluginExecution>
	                <pluginExecution>
	                  <pluginExecutionFilter>
	                    <groupId>
	                      org.marmots.opencms
	                    </groupId>
	                    <artifactId>
	                      marmots-opencms-maven-plugin
	                    </artifactId>
	                    <versionRange>
	                      [0.0.1-SNAPSHOT,)
	                    </versionRange>
	                    <goals>
	                      <goal>publish</goal>
	                    </goals>
	                  </pluginExecutionFilter>
	                  <action>
	                    <execute>
	                      <runOnIncremental>true</runOnIncremental>
	                    </execute>
	                  </action>
	                </pluginExecution>
	              </pluginExecutions>
	            </lifecycleMappingMetadata>
	          </configuration>
	        </plugin>
	      </plugins>
	    </pluginManagement>
	  </build>
	</project>
`