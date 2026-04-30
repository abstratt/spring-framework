# Migration Notes

False-positive analysis for `scan_usages.py` hits that were not real migration sites.

## buildSrc/src/main/java/org/springframework/build/CheckstyleConventions.java

All Cat-A entries processed (see commit). Remaining Cat-B hits are standard `Project` API calls — `project.getConfigurations()`, `project.getRootDir()`, `noHttp.getSource()`, `noHttp.getSource()` — not lazy-property getters.

## buildSrc/src/main/java/org/springframework/build/JavaConventions.java

All Cat-A entries processed (see commit). Remaining Cat-B hits: `compileTask.getName()` and `task.getName()` are lambda parameters in `matching()` / `forEach()` closures, not Gradle lazy-property getters.

## buildSrc/src/main/java/org/springframework/build/KotlinConventions.java

All Cat-B hits are standard Gradle API method calls: `sourceSet.getClasspath()` (SourceSet), `getOutput()` (SourceSetOutput), `project.getVersion()` (Project).

## buildSrc/src/main/java/org/springframework/build/TestConventions.java

All Cat-A entry processed (see commit). Remaining Cat-B hit: `project.getConfigurations()` is standard Project API.

## buildSrc/src/main/java/org/springframework/build/architecture/ArchitectureCheck.java

All Cat-B hits: `getName()` and `getOutputDirectory()` are inherited from `Task` base class or Project API, not lazy-property getters.

## buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java

All Cat-B hits: `javaPluginExtension.getSourceSets()` is Plugin API; `sourceSet.getName()` is SourceSet method; `task.setClasses(...)` is custom task method; `task.getResourcesDirectory()` and `task.getOutput()` are method chains on task/project references.

## buildSrc/src/main/java/org/springframework/build/hint/RuntimeHintsAgentPlugin.java

All Cat-A entries processed (see commit). Remaining Cat-B hits: `jvmTestSuite.getSources().getOutput()` is a method chain on TestSuite API; `project.getConfigurations()` is standard Project API.

## buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java

All Cat-A entry processed (see commit). Remaining Cat-B hits: `sourceSets.getByName(...).getOutput().getClassesDirs()` and `testSourceSet.getOutput()` / `sharedTestSourceSet.getOutput()` are SourceSetOutput method chains; `languageSourceSet.getOutput()` is SourceSetOutput; `testCompileOnly.getDependencies().add(...)` is DependencyHandler API.

## buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseJarPlugin.java

All Cat-B hits: `project.getConfigurations()` is standard Project API; `javaPluginExtension.getSourceSets()` is Plugin API.

## buildSrc/src/main/java/org/springframework/build/optional/OptionalDependenciesPlugin.java

All Cat-B hits: `project.getConfigurations()` and `project.getConfigurations().getByName(...)` are standard Project API; `getSourceSets()` is Plugin API.

## buildSrc/src/main/java/org/springframework/build/shadow/ShadowSource.java

All Cat-A entry processed (see commit). Remaining Cat-B hits: `sourceArtifact.getFile()` — receiver is `ResolvedArtifactResult`, not a Gradle publication type; `componentSelector.getModule()` and `componentSelector.getVersion()` — receiver is `ModuleComponentSelector` (Ivy API), not MavenPublication or IvyPublication.

## gradle/spring-module.gradle

All Cat-A entry processed (see commit).

## spring-aspects/spring-aspects.gradle

All Cat-C entries processed (see commit).

## spring-core/spring-core.gradle

All Cat-C entry processed (see commit).
