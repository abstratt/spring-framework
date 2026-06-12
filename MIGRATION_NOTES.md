# Migration Notes

Curated analysis of the scanner / `apply_migrations.py` deferrals for this repository
(distro pair `g94-to-PAPI-20260204`).

**Real transformations applied** (and removed from this list):
- Category A removed accessors auto-applied by `apply_migrations.py`: `CheckstyleExtension.setToolVersion` → `getToolVersion().set(...)`; two `Test.setTestClassesDirs`/`setClasspath` → `getTestClassesDirs().setFrom(...)` / `getClasspath().setFrom(...)`.
- Category A applied by hand: `CompileOptions.setCompilerArgs`/`setEncoding` (×4, JavaConventions), `Test.setClasspath` (MultiReleaseExtension:126), `MinimalJavadocOptions.setOutputLevel` (gradle/spring-module.gradle:73).
- Category C applied by hand: `test { jvmArgs += [...] }` → `jvmArgs.addAll([...])` in `spring-core/spring-core.gradle` (`JavaForkOptions.jvmArgs` → `ListProperty`).

Every entry below is a **false positive**: the matched property name collides with a getter/setter
on a non-migrated receiver. None is the Gradle property the scanner guessed.

## `Project` methods (receiver is `org.gradle.api.Project`, not a report/VCS/publication type)

### `buildSrc/src/main/java/org/springframework/build/CheckstyleConventions.java`
- line 56 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — `project.getConfigurations()` returns `ConfigurationContainer` (the checkstyle config's `DependencySet`); it is not a report task's `configurations` set
  - source: `			DependencySet checkstyleDependencies = project.getConfigurations().getByName("checkstyle").getDependencies();`
- line 70 [Cat-B]: `getRootDir` on `org.gradle.vcs.VersionControlRepository.rootDir` — `project.getRootDir()` is `Project.getRootDir()` returning a plain `File`, unrelated to a version-control repository's `rootDir`
  - source: `			Path rootPath = project.getRootDir().toPath();`

### `buildSrc/src/main/java/org/springframework/build/TestConventions.java`
- line 86 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — `project.getConfigurations().create("byteBuddyAgentConfig")` on the project's `ConfigurationContainer`, not a report task
  - source: `			Configuration byteBuddyAgentConfig = project.getConfigurations().create("byteBuddyAgentConfig");`

### `buildSrc/src/main/java/org/springframework/build/hint/RuntimeHintsAgentPlugin.java`
- line 89 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — `project.getConfigurations().create(CONFIGURATION_NAME, …)` factory call on `ConfigurationContainer`, not a report task's set
  - source: `		return project.getConfigurations().create(CONFIGURATION_NAME, configuration -> {`

### `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseJarPlugin.java`
- line 57 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — assigned to a `ConfigurationContainer` local from `project.getConfigurations()`, not a report task
  - source: `		ConfigurationContainer configurations = project.getConfigurations();`

### `buildSrc/src/main/java/org/springframework/build/optional/OptionalDependenciesPlugin.java`
- line 43 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — `project.getConfigurations().create(OPTIONAL_CONFIGURATION_NAME)` on `ConfigurationContainer`
  - source: `		Configuration optional = project.getConfigurations().create(OPTIONAL_CONFIGURATION_NAME);`
- line 50 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — `project.getConfigurations().getByName(compileClasspathConfigurationName)` lookup on `ConfigurationContainer`
  - source: `				project.getConfigurations().getByName(sourceSet.getCompileClasspathConfigurationName()).extendsFrom(optional);`
- line 51 [Cat-B]: `getConfigurations` on `org.gradle.api.tasks.diagnostics.AbstractDependencyReportTask.configurations` — `project.getConfigurations().getByName(runtimeClasspathConfigurationName)` lookup on `ConfigurationContainer`
  - source: `				project.getConfigurations().getByName(sourceSet.getRuntimeClasspathConfigurationName()).extendsFrom(optional);`

### `buildSrc/src/main/java/org/springframework/build/KotlinConventions.java`
- line 71 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — `project.getVersion()` returns the project's version `Object`, not a Maven publication's version string
  - source: `			var springVersion = project.getVersion();`

## `SourceSet.getOutput()` → `SourceSetOutput` (not `JacocoTaskExtension.output`)

### `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java`
- line 53 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `sourceSet.getOutput().getClassesDirs()` on a `SourceSet`; `getOutput()` is `SourceSetOutput`, not a Jacoco extension
  - source: `								task.setClasses(sourceSet.getOutput().getClassesDirs());`
- line 54 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `sourceSet.getOutput().getResourcesDir()` on a `SourceSet`'s `SourceSetOutput`
  - source: `								task.getResourcesDirectory().set(sourceSet.getOutput().getResourcesDir());`

### `buildSrc/src/main/java/org/springframework/build/hint/RuntimeHintsAgentPlugin.java`
- line 63 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `jvmTestSuite.getSources().getOutput()` resolves to the test suite source set's `SourceSetOutput`
  - source: `				test.getTestClassesDirs().setFrom(jvmTestSuite.getSources().getOutput().getClassesDirs());`

### `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java`
- line 80 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `sourceSets.getByName(MAIN_SOURCE_SET_NAME).getOutput()` is the main `SourceSetOutput`
  - source: `		FileCollection mainClasses = objects.fileCollection().from(sourceSets.getByName(SourceSet.MAIN_SOURCE_SET_NAME).getOutput().getClassesDirs());`
- line 101 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `langSourceSet.getOutput().getClassesDirs()` on a per-language `SourceSet`
  - source: `		testCompileOnly.getDependencies().add(dependencies.create(langSourceSet.getOutput().getClassesDirs()));`
- line 102 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `sharedSourceSet.getOutput().getClassesDirs()` on the shared `SourceSet`
  - source: `		testCompileOnly.getDependencies().add(dependencies.create(sharedSourceSet.getOutput().getClassesDirs()));`
- line 114 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `testSourceSet.getOutput()` feeding `testClassesDirs.from(...)`, a `SourceSetOutput`
  - source: `			testClassesDirs.from(testSourceSet.getOutput());`
- line 115 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `sharedTestSourceSet.getOutput()` feeding `testClassesDirs.from(...)`
  - source: `			testClassesDirs.from(sharedTestSourceSet.getOutput());`
- line 122 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `testSourceSet.getOutput()` feeding `classpath.from(...)`, a `SourceSetOutput`
  - source: `			classpath.from(testSourceSet.getOutput());`
- line 133 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — `languageSourceSet.getOutput()` copied into the versioned jar, a `SourceSetOutput`
  - source: `			jar.into("META-INF/versions/" + version, s -> s.from(languageSourceSet.getOutput()));`

### `buildSrc/src/main/java/org/springframework/build/KotlinConventions.java`
- line 69 [Cat-B]: `getOutput` on `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.output` — chained `…getByName(MAIN_SOURCE_SET_NAME).getOutput()` on a `SourceSetContainer`, yielding `SourceSetOutput`
  - source: `							.getOutput());`

## `*.getName()` → `String` (Task / SourceSet identity, not `IvyArtifact.name`)

### `buildSrc/src/main/java/org/springframework/build/JavaConventions.java`
- line 100 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `compileTask.getName()` is `Task.getName()` returning the task's name `String`
  - source: `					.matching(compileTask -> compileTask.getName().startsWith(JavaPlugin.COMPILE_JAVA_TASK_NAME))`
- line 107 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `compileTask.getName().startsWith(COMPILE_TEST_JAVA_TASK_NAME)`, a `Task` name comparison
  - source: `					.matching(compileTask -> compileTask.getName().startsWith(JavaPlugin.COMPILE_TEST_JAVA_TASK_NAME)`
- line 108 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `compileTask.getName().equals("compileTestFixturesJava")`, a `Task` name comparison
  - source: `							|| compileTask.getName().equals("compileTestFixturesJava"))`
- line 127 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `task.getName().contains("Java" + version)`, a `Task` name check
  - source: `			if (task.getName().contains("Java" + version)) {`

### `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java`
- line 46 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `sourceSet.getName().contains("test")` is `SourceSet.getName()` returning a `String`
  - source: `			if (sourceSet.getName().contains("test")) {`
- line 56 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `sourceSet.getName()` interpolated into the task description, a `SourceSet` name `String`
  - source: `								task.setDescription("Checks the architecture of the classes of the " + sourceSet.getName()`
- line 70 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `sourceSet.getName().substring(0,1)` building a task name, a `SourceSet` name `String`
  - source: `				+ sourceSet.getName().substring(0, 1).toUpperCase()`
- line 71 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `sourceSet.getName().substring(1)` continuing the same task-name build, a `String`
  - source: `				+ sourceSet.getName().substring(1);`

## `JavaPluginExtension.getSourceSets()` → `SourceSetContainer` (not `CodeQualityExtension.sourceSets`)

### `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java`
- line 45 [Cat-B]: `getSourceSets` on `org.gradle.api.plugins.quality.CodeQualityExtension.sourceSets` — `javaPluginExtension.getSourceSets()` iterates the `SourceSetContainer`, not a code-quality extension's list
  - source: `		for (SourceSet sourceSet : javaPluginExtension.getSourceSets()) {`

### `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseJarPlugin.java`
- line 62 [Cat-B]: `getSourceSets` on `org.gradle.api.plugins.quality.CodeQualityExtension.sourceSets` — `javaPluginExtension.getSourceSets()` passed as the project's `SourceSetContainer`
  - source: `				javaPluginExtension.getSourceSets(),`

### `buildSrc/src/main/java/org/springframework/build/optional/OptionalDependenciesPlugin.java`
- line 48 [Cat-B]: `getSourceSets` on `org.gradle.api.plugins.quality.CodeQualityExtension.sourceSets` — chained `…getByType(JavaPluginExtension).getSourceSets()`, a `SourceSetContainer`
  - source: `					.getSourceSets();`

## Custom `ArchitectureCheck` task — its own lazy properties / `Task.getName()`

### `buildSrc/src/main/java/org/springframework/build/architecture/ArchitectureCheck.java`
- line 64 [Cat-B]: `getName` on `org.gradle.api.publish.ivy.IvyArtifact.name` — `getName()` here is `DefaultTask.getName()` of this `ArchitectureCheck` task; `getOutputDirectory()` is its own `DirectoryProperty` (declared at line 123)
  - source: `		getOutputDirectory().convention(getProject().getLayout().getBuildDirectory().dir(getName()));`
- line 83 [Cat-B]: `getOutputDirectory` on `org.gradle.api.plugins.antlr.AntlrTask.outputDirectory` — `getOutputDirectory()` is this `ArchitectureCheck` task's own abstract `DirectoryProperty`, already lazy; not the Antlr task property
  - source: `		File outputFile = getOutputDirectory().file("failure-report.txt").get().getAsFile();`

## `noHttp.getSource()` → `SourceTask.getSource()` `FileTree` (not `MinimalJavadocOptions.source`)

### `buildSrc/src/main/java/org/springframework/build/CheckstyleConventions.java`
- line 66 [Cat-B]: `getSource` on `org.gradle.external.javadoc.MinimalJavadocOptions.source` — `noHttp` is the NoHttp checkstyle `SourceTask`; `getSource()` returns its `FileTree`, not a Javadoc options source
  - source: `		noHttp.getSource().exclude("**/test-output/**", "**/.settings/**", "**/.classpath",`
- line 74 [Cat-B]: `getSource` on `org.gradle.external.javadoc.MinimalJavadocOptions.source` — second `noHttp.getSource().exclude(...)` on the same NoHttp `SourceTask` `FileTree`
  - source: `				noHttp.getSource().exclude(innerBuildDir + File.separator + "**");`

## Other distinct receivers

### `buildSrc/src/main/java/org/springframework/build/KotlinConventions.java`
- line 65 [Cat-B]: `getClasspath` on `org.gradle.api.plugins.quality.Checkstyle.classpath` — `sourceSet` is a Dokka `DokkaSourceSet` (`org.jetbrains.dokka`, third-party); its `getClasspath()` is Dokka's own file collection, not a Gradle task classpath
  - source: `			sourceSet.getClasspath()`

### `buildSrc/src/main/java/org/springframework/build/shadow/ShadowSource.java`
- line 98 [Cat-B]: `getFile` on `org.gradle.api.publish.PublicationArtifact.file` — `((ResolvedArtifactResult) sourceArtifact).getFile()` returns the resolved artifact's `File`, not a publication artifact's read-only file provider
  - source: `						sourceJarFiles.add(((ResolvedArtifactResult) sourceArtifact).getFile());`
- line 109 [Cat-B]: `getModule` on `org.gradle.api.publish.ivy.IvyPublication.module` — `componentSelector.getModule()` is `ModuleComponentSelector.getModule()` returning a `String`, not an Ivy publication module
  - source: `				.forModule(componentSelector.getGroup(), componentSelector.getModule(), componentSelector.getVersion());`
- line 109 [Cat-B]: `getVersion` on `org.gradle.api.publish.maven.MavenPublication.version` — `componentSelector.getVersion()` is `ModuleComponentSelector.getVersion()` returning a `String`, not a Maven publication version
  - source: `				.forModule(componentSelector.getGroup(), componentSelector.getModule(), componentSelector.getVersion());`
- line 130 [Cat-B]: `getPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — `details` is a `FileCopyDetails`; `getPath()` returns the copy-relative path `String`, not an EAR module path
  - source: `		String path = details.getPath();`
- line 134 [Cat-A]: `setPath` on `org.gradle.plugins.ear.descriptor.EarModule.path` — `details` is a `FileCopyDetails`; `setPath(String)` rewrites the copy's relative path during a copy action. `FileCopyDetails.path` is not in the migration data (only `EarModule.path` is), so this setter is not removed and must stay as-is
  - source: `		details.setPath(path);`

### `spring-aspects/spring-aspects.gradle` (third-party freefair `ajcOptions`)
- line 9 [Cat-C]: `compilerArgs` on `org.gradle.api.tasks.compile.CompileOptions.compilerArgs` — `ajcOptions` is `io.freefair.gradle.plugins.aspectj.AspectJCompileOptions`; its `compilerArgs` is a plain `java.util.List<String>` (`getCompilerArgs()`/`setCompilerArgs(List)`), so `+= "-parameters"` stays valid and is not a Gradle lazy-property migration
  - source: `		compilerArgs += "-parameters"`
- line 16 [Cat-C]: `compilerArgs` on `org.gradle.api.tasks.compile.CompileOptions.compilerArgs` — same freefair `AspectJCompileOptions.compilerArgs` plain `List<String>` in the `compileTestAspectj` block; not the Gradle `CompileOptions` lazy property
  - source: `		compilerArgs += "-parameters"`
