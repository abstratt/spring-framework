# Migration Notes

All entries below are confirmed false positives from `scan_usages.py`. Each names the actual receiver type at the call site and explains why that type is not one of the lazy-migrated Gradle properties.

Entries are grouped under `###` headings carrying the shared receiver context; per-entry reasons identify the specific call site. The original `apply_migrations.py` boilerplate has been replaced.

## Confirmed false positives

### `Project.getConfigurations()` — returns `ConfigurationContainer`, not `AbstractDependencyReportTask.configurations`

`Project.getConfigurations()` is the standard accessor returning the project's `ConfigurationContainer`. The scanner pairs it with the deprecated lazy property on `AbstractDependencyReportTask` solely on method-name match.

- line 56 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/CheckstyleConventions.java` — `project.getConfigurations().getByName("checkstyle")` inside `applyConventions`; receiver is `org.gradle.api.Project`
- line 86 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/TestConventions.java` — `project.getConfigurations().create("byteBuddyAgentConfig")` inside `configureByteBuddyAgent`
- line 89 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/hint/RuntimeHintsAgentPlugin.java` — `project.getConfigurations().create(CONFIGURATION_NAME, …)` inside `getOrCreateAgentConfiguration`
- line 57 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseJarPlugin.java` — `ConfigurationContainer configurations = project.getConfigurations()` declares the receiver type explicitly
- line 43 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/optional/OptionalDependenciesPlugin.java` — `project.getConfigurations().create(OPTIONAL_CONFIGURATION_NAME)` inside `apply`
- line 50 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/optional/OptionalDependenciesPlugin.java` — `project.getConfigurations().getByName(sourceSet.getCompileClasspathConfigurationName())` inside the `getSourceSets().all` lambda
- line 51 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/optional/OptionalDependenciesPlugin.java` — `project.getConfigurations().getByName(sourceSet.getRuntimeClasspathConfigurationName())` immediately below; distinct call for the runtime classpath wiring

### `JavaPluginExtension.getSourceSets()` — returns `SourceSetContainer`, not `CodeQualityExtension.sourceSets`

The scanner cannot disambiguate `JavaPluginExtension.getSourceSets()` from the deprecated `CodeQualityExtension.sourceSets` lazy property.

- line 45 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java` — `for (SourceSet sourceSet : javaPluginExtension.getSourceSets())` iterates the `SourceSetContainer` from `JavaPluginExtension`
- line 62 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseJarPlugin.java` — `javaPluginExtension.getSourceSets()` passed as a constructor argument when creating the `MultiReleaseExtension`
- line 48 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/optional/OptionalDependenciesPlugin.java` — `getSourceSets()` chained off `project.getExtensions().getByType(JavaPluginExtension.class)`; receiver is `JavaPluginExtension`

### `SourceSet.getOutput()` — returns `SourceSetOutput`, not `JacocoTaskExtension.output`

`SourceSet.getOutput()` is the unmigrated standard accessor that returns the source-set output. `JacocoTaskExtension.output` lives on a Jacoco task extension and is unrelated.

- line 69 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/KotlinConventions.java` — `.getOutput()` chained from `sourceSet` on the previous line; used to add classes to the Kotlin compile classpath
- line 53 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java` — `sourceSet.getOutput().getClassesDirs()` passed to `task.setClasses(...)`; the loop variable is a `SourceSet`
- line 54 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java` — `sourceSet.getOutput().getResourcesDir()` for the same `sourceSet`, distinct call providing the resources dir
- line 63 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/hint/RuntimeHintsAgentPlugin.java` — `jvmTestSuite.getSources().getOutput().getClassesDirs()`; `getSources()` returns a `SourceSet`, so `getOutput()` is the `SourceSet` accessor
- line 80 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java` — `sourceSets.getByName(MAIN_SOURCE_SET_NAME).getOutput().getClassesDirs()` builds the main-classes file collection
- line 101 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java` — `langSourceSet.getOutput().getClassesDirs()` for the language-specific `testCompileOnly` dependency
- line 102 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java` — `sharedSourceSet.getOutput().getClassesDirs()` for the shared-source `testCompileOnly` dependency
- line 114 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java` — `testSourceSet.getOutput()` appended to the `testClassesDirs` collection inside the per-version test task
- line 115 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java` — `sharedTestSourceSet.getOutput()` appended to the same `testClassesDirs` collection
- line 122 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java` — `testSourceSet.getOutput()` appended to the runtime `classpath` collection (distinct collection from line 114)
- line 133 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java` — `languageSourceSet.getOutput()` passed to `s.from(...)` inside the `jar.into("META-INF/versions/...")` configuration

### `Task.getName()` and `SourceSet.getName()` — return `String`, not `IvyArtifact.name`

`Task.getName()` is in the leave-alone Task accessors list; `SourceSet.getName()` is the standard read-only accessor returning the source-set name.

- line 100 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/JavaConventions.java` — `compileTask.getName().startsWith(JavaPlugin.COMPILE_JAVA_TASK_NAME)`; `compileTask` is `JavaCompile`
- line 107 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/JavaConventions.java` — `compileTask.getName().startsWith(JavaPlugin.COMPILE_TEST_JAVA_TASK_NAME)`; same `Task.getName()` accessor in the test compile selector
- line 108 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/JavaConventions.java` — `compileTask.getName().equals("compileTestFixturesJava")` continues the same `.matching` predicate
- line 127 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/JavaConventions.java` — `task.getName().contains("Java" + version)` inside `setJavaRelease`; `task` is the `JavaCompile` parameter
- line 64 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitectureCheck.java` — `getName()` on `this` (an `ArchitectureCheck` task instance) used to derive a build-dir subfolder name
- line 46 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java` — `sourceSet.getName().contains("test")` filters non-test source sets out of the architecture-check task registration
- line 56 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java` — `sourceSet.getName()` concatenated into `task.setDescription("Checks the architecture of the classes of the " + sourceSet.getName() ...)`
- line 70 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java` — `sourceSet.getName().substring(0, 1).toUpperCase()` capitalises the first letter for the task name
- line 71 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitecturePlugin.java` — `sourceSet.getName().substring(1)` appends the rest of the source-set name to the task name

### `noHttp.getSource()` — third-party `io.spring.nohttp` plugin extension

`noHttp` is the project extension contributed by the `io.spring.nohttp` Gradle plugin. Its `source` is configured via `getSource().exclude(...)` on `NoHttpExtension`, which is in the `io.spring.nohttp` package — outside `org.gradle`.

- line 66 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/CheckstyleConventions.java` — `noHttp.getSource().exclude("**/test-output/**", ...)` configures top-level NoHttp excludes
- line 74 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/CheckstyleConventions.java` — `noHttp.getSource().exclude(innerBuildDir + ...)` adds inner-build excludes inside the `subprojects` loop, distinct call site

### `Project.getRootDir()` — returns `File`, not `VersionControlRepository.rootDir`

- line 70 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/CheckstyleConventions.java` — `project.getRootDir().toPath()` invokes `File.toPath()` on the value returned by `Project.getRootDir()`; `VersionControlRepository.rootDir` is not used in this codebase

### `SourceSet.getClasspath()` — returns `FileCollection`, not `Checkstyle.classpath`

- line 65 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/KotlinConventions.java` — `sourceSet.getClasspath()` is the `SourceSet` accessor used to build the Kotlin compile classpath; receiver is `SourceSet`, not the `Checkstyle` task

### `Project.getVersion()` — returns `Object` (project version), not `MavenPublication.version`

`Project.getVersion()`/`setVersion(...)` are not migrated to lazy properties in Gradle 10 (Project accessors are in the leave-alone family).

- line 71 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/KotlinConventions.java` — `var springVersion = project.getVersion()` reads the Spring Framework version off the `Project` itself

### `ArchitectureCheck.getOutputDirectory()` — `@OutputDirectory` field on a custom buildSrc task

Per the leave-alone list, `@OutputDirectory`-annotated fields on custom task classes declared in `buildSrc` are out of scope for this task — they require a different migration path (declaring the field as `Property<T>` rather than rewriting call sites).

- line 83 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/architecture/ArchitectureCheck.java` — `getOutputDirectory().file("failure-report.txt").get().getAsFile()` reads the custom task's own annotated property, not `AntlrTask.outputDirectory`

### `ResolvedArtifactResult.getFile()` — resolution-result API, not `PublicationArtifact.file`

- line 98 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/shadow/ShadowSource.java` — `((ResolvedArtifactResult) sourceArtifact).getFile()` extracts the resolved artifact's `File` for the source-jar collector; `PublicationArtifact.file` is on the publishing side and is unrelated

### `ComponentSelector.getModule()` / `getVersion()` — selector API, not Ivy/Maven publications

- line 109 [Cat-B] (first hit) in `buildSrc/src/main/java/org/springframework/build/shadow/ShadowSource.java` — `componentSelector.getModule()` is `ModuleComponentSelector.getModule()`, used to look up the module name for the dependency-substitution rule
- line 109 [Cat-B] (second hit) in `buildSrc/src/main/java/org/springframework/build/shadow/ShadowSource.java` — `componentSelector.getVersion()` is `ModuleComponentSelector.getVersion()`; distinct accessor on the same line, used in the `forModule(group, module, version)` call

### `FileCopyDetails.getPath()` / `setPath(String)` — copy-spec API, not `EarModule.path`

- line 130 [Cat-B] in `buildSrc/src/main/java/org/springframework/build/shadow/ShadowSource.java` — `details.getPath()` reads the relative path of the file being copied; `details` is the `FileCopyDetails` parameter of `relocateFile`
- line 134 [Cat-A] in `buildSrc/src/main/java/org/springframework/build/shadow/ShadowSource.java` — `details.setPath(path)` writes the relative path back on the same `FileCopyDetails`; `EarModule.setPath` is unrelated and is not used in this codebase
