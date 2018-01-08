# Tipos de Projetos suportados pelo plugin: 
* APPLICATION, 
* LIBRARY, 
* SHAREDLIBRARY, 
* BARFILES,
* JAVA

# NatureType dos Projetos:
* APPLICATION("com.ibm.etools.msgbroker.tooling.applicationNature"), 
* LIBRARY("com.ibm.etools.msgbroker.tooling.libraryNature"), 
* SHAREDLIBRARY("com.ibm.etools.msgbroker.tooling.sharedLibraryNature"), 
* BARFILES("com.ibm.etools.mft.bar.ext.barnature"), 
* JAVA("org.eclipse.jdt.core.javanature");

# Tipo de retorno dos projetos(packaging do pom.xml):
* application   => iib-bar
* library       => iib-zip
* sharedlibrary	=> iib-bar
* java		=> jar

# Fases do ciclo por packaging gerado:
## iib-zip: Projetos do tipo library possue as phases:
### `<phases>`
###### `<package>ch.sbb.maven.plugins:iib-maven-plugin:package-zip</package>`
###### `<install>ch.sbb.maven.plugins:iib-maven-plugin:install-zip</install>`
###### `<deploy>ch.sbb.maven.plugins:iib-maven-plugin:deploy-zip</deploy>`
### `</phases>`
			
## iib-bar: Projetos dos tipos application e sharedlibrary possuem as phases:
### `<phases>`
###### `<initialize>ch.sbb.maven.plugins:iib-maven-plugin:initialize-bar-build-workspace</initialize>`
###### `<generate-resources>ch.sbb.maven.plugins:iib-maven-plugin:prepare-bar-build-workspace</generate-resources>`
###### `<process-resources>ch.sbb.maven.plugins:iib-maven-plugin:validate-bar-build-workspace</process-resources>`
###### `<compile>ch.sbb.maven.plugins:iib-maven-plugin:package-bar</compile>`
###### `<test-compile>org.apache.maven.plugins:maven-compiler-plugin:3.3:testCompile</test-compile>	   `
###### `<process-classes>ch.sbb.maven.plugins:iib-maven-plugin:apply-bar-overrides,ch.sbb.maven.plugins:iib-maven-`
###### `plugin:validate-classloader-approach</process-classes>`
###### `<pre-integration-test>ch.sbb.maven.plugins:iib-maven-plugin:mqsideploy</pre-integration-test>`
###### `<integration-test>org.apache.maven.plugins:maven-failsafe-plugin:2.19.1:integration-test</integration-test>`
###### `<verify>org.apache.maven.plugins:maven-failsafe-plugin:2.19.1:verify</verify>`
###### `<deploy>ch.sbb.maven.plugins:iib-maven-plugin:deploy-bar</deploy>`
### `</phases>`
      
## jar: Projetos do tipo java:
### `<phases>`
###### `<process-resources>org.apache.maven.plugins:maven-resources-plugin:resources</process-resources>`
###### `<compile>org.apache.maven.plugins:maven-compiler-plugin:compile</compile>`
###### `<process-test-resources>org.apache.maven.plugins:maven-resources-plugin:testResources</process-test-resources>`
###### `<test-compile>org.apache.maven.plugins:maven-compiler-plugin:testCompile</test-compile>`
###### `<test>org.apache.maven.plugins:maven-surefire-plugin:test</test>`
###### `<package>org.apache.maven.plugins:maven-jar-plugin:jar,ch.sbb.maven.plugins:iib-maven-plugin:package-iib-src</package>  			`
###### `<install>org.apache.maven.plugins:maven-install-plugin:2.4:install</install>`
###### `<deploy>org.apache.maven.plugins:maven-deploy-plugin:2.7:deploy</deploy>`
## `</phases>`
	
## iib-classloader:
## `<phases>`
###### `<generate-sources>ch.sbb.maven.plugins:iib-maven-plugin:prepare-iib-classloader-packaging</generate-sources>`
###### `<package>ch.sbb.maven.plugins:iib-maven-plugin:package-iib-classloader</package>`
###### `<install>org.apache.maven.plugins:maven-install-plugin:2.4:install</install>`
###### `<deploy>org.apache.maven.plugins:maven-deploy-plugin:2.7:deploy</deploy>`
## `</phases>`
	
## iib-src:
## `<phases>`
###### `<validate>ch.sbb.maven.plugins:iib-maven-plugin:validate-project</validate>`
###### `<package>ch.sbb.maven.plugins:iib-maven-plugin:package-iib-src</package>`
###### `<install>org.apache.maven.plugins:maven-install-plugin:2.4:install</install>`
###### `<deploy>org.apache.maven.plugins:maven-deploy-plugin:2.7:deploy</deploy>`
## `</phases>`
			
## iib-par:
## `<phases>`
###### `<generate-sources>ch.sbb.maven.plugins:iib-maven-plugin:prepare-iib-par-packaging</generate-sources>`
###### `<process-resources>org.apache.maven.plugins:maven-resources-plugin:resources</process-resources>`
###### `<compile>org.apache.maven.plugins:maven-compiler-plugin:compile</compile>`
###### `<process-test-resources>org.apache.maven.plugins:maven-resources-plugin:testResources</process-test-resources>`
###### `<test-compile>org.apache.maven.plugins:maven-compiler-plugin:testCompile</test-compile>		`
###### `<test>org.apache.maven.plugins:maven-surefire-plugin:test</test>`
###### `<package>ch.sbb.maven.plugins:iib-maven-plugin:package-par</package>`
###### `<install>org.apache.maven.plugins:maven-install-plugin:2.4:install</install>`
###### `<deploy>org.apache.maven.plugins:maven-deploy-plugin:2.7:deploy</deploy>`
## `</phases>`

#  Para pular fase: 
* skip = pre-integration-test, integration-test, verify

#  Comando mavenize => Transforma um projeto eclipse em maven.
* groupId =>
* version =>
* distribution.repository =>
* overwrite => se true e se existir um pom.xml será sobrescrito.	 
* mqsiprofile =>
* iibDependenciesLocal => flag usada para defenir se as dependencias do iib ficam local ou adicionadas no repo (false)