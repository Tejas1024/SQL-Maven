# Maven-POM-Repos.md

# POM.xml, Repositories, and Maven Features

## What is pom.xml?
Project Object Model file. Contains:
- Project settings (name, version)
- Dependencies (libraries/JARs)
- Plugins and build settings

### Example
<project> <modelVersion>4.0.0</modelVersion> <groupId>com.example</groupId> <artifactId>myapp</artifactId> <version>1.0.0</version> <dependencies> <dependency> <groupId>org.springframework.boot</groupId> <artifactId>spring-boot-starter-web</artifactId> <version>3.0.2</version> </dependency> </dependencies> </project> ```
Maven Repository Types
Repo Type	Where Is It?	Description	Analogy
Local Repository	Your computer ~/.m2	Maven caches dependencies here	Your kitchen
Central Repository	Online/public URL	Main source for dependencies	Supermarket
Remote Repository	Company/private URL	Store private/paid dependencies	Private vendor
Maven vs. Ant vs. XML/HTML (for context)
Feature	HTML	XML
Full Form	HyperText Markup Language	eXtensible Markup Language
Purpose	Display web content	Store/transport data
Tags	Predefined (<p>, <div>, etc)	User-defined/custom
Example	<p>Hello</p>	<name>Tejas</name>
Nature	Focus on appearance	Focus on structure/data
text

***

```markdown
# Maven-Lifecycle.md

# Maven Lifecycle and Commands

## What is a Maven Build Lifecycle?
_The sequence of steps Maven runs when building your project (cleaning, compiling, testing, packaging, deploying)._

### Main Lifecycles in Maven

| Lifecycle  | Purpose                  | Main Phases                                            |
|------------|--------------------------|--------------------------------------------------------|
| Default    | Build & Deploy           | validate → compile → test → package → verify → install → deploy |
| Clean      | Remove old build files   | pre-clean → clean → post-clean                         |
| Site       | Documentation/Reporting  | pre-site → site → post-site → site-deploy              |

### Default Lifecycle Explained

| Phase      | Description                                                  | Command          |
|------------|--------------------------------------------------------------|------------------|
| validate   | Check project is correct and complete                        | mvn validate     |
| compile    | Compile source code                                          | mvn compile      |
| test       | Run unit tests                                               | mvn test         |
| package    | Package as JAR/WAR                                           | mvn package      |
| verify     | Check quality/integration                                    | mvn verify       |
| install    | Add package to local repo                                    | mvn install      |
| deploy     | Publish to remote repo/server                                | mvn deploy       |

### Clean Lifecycle

| Phase      | Description                                  | Command      |
|------------|----------------------------------------------|--------------|
| pre-clean  | Run tasks before cleaning                    | mvn pre-clean|
| clean      | Delete /target and temp build files          | mvn clean    |
| post-clean | Run tasks after cleaning                     | mvn post-clean|

### Site Lifecycle

| Phase        | Description                                 | Command         |
|--------------|---------------------------------------------|-----------------|
| pre-site     | Run tasks before generating docs/reports    | mvn pre-site    |
| site         | Generate HTML documentation                 | mvn site        |
| post-site    | Run tasks after site generation             | mvn post-site   |
| site-deploy  | Publish HTML docs to server                 | mvn site-deploy |

## Example Quick-Reference Table

| Command         | What It Does                  |
|-----------------|------------------------------|
| mvn validate    | Check project structure       |
| mvn compile     | Compile source code           |
| mvn test        | Run tests                     |
| mvn package     | Build JAR/WAR                 |
| mvn verify      | Run verification/integration  |
| mvn install     | Store locally (other projects can use) |
| mvn deploy      | Publish to remote repository   |
| mvn clean       | Remove built files             |
| mvn site        | Generate docs                  |

## Analogy
- Clean: Clean the kitchen/workspace before cooking.
- Default: Cooking the dish/building the app.
- Site: Writing out the recipe after you’re done.

_Maven: One command automates all steps for Java/Spring/JVM projects and their dependencies._