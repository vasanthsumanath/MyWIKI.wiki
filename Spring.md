### Error

 Failed to execute goal org.springframework.boot:spring-boot-maven-plugin:2.2.4.RELEASE:repackage (repackage) on project <projectName>: Execution repackage of goal org.springframework.boot:spring-boot-maven-plugin:2.2.4.RELEASE:repackage failed: Unable to find main class -> [Help 1]
[ERROR] 

### Fix 

In the parent POM add the tag into the spring-boot-maven-plugin



				<configuration>
					<skip>true</skip>
				</configuration>
