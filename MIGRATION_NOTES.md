# Gradle 10 Migration Notes

## Summary

The migration to Gradle 10 lazy property API was partially successful. The following build scripts were migrated:

- `gradle/spring-module.gradle` - Migrated `setOutputLevel()` to `outputLevel.set()`
- `spring-aspects/spring-aspects.gradle` - Migrated `compilerArgs +=` to `compilerArgs.add()`
- `spring-core/spring-core.gradle` - Migrated `jvmArgs +=` to `jvmArgs.add()`

## Issues

The following buildSrc files could not be migrated due to the custom Gradle Provider API not being properly applied to buildSrc:

1. `buildSrc/src/main/java/org/springframework/build/hint/RuntimeHintsAgentPlugin.java`
   - `test.setTestClassesDirs()` - Could not migrate to `test.testClassesDirs.set()`
   - `test.setClasspath()` - Could not migrate to `test.classpath.setFrom()`

2. `buildSrc/src/main/java/org/springframework/build/TestConventions.java`
   - `test.setSystemProperties()` - Could not migrate to `test.systemProperties.set()`

3. `buildSrc/src/main/java/org/springframework/build/CheckstyleConventions.java`
   - `checkstyle.setToolVersion()` - Could not migrate to `checkstyle.toolVersion.set()`

4. `buildSrc/src/main/java/org/springframework/build/JavaConventions.java`
   - `compileTask.getOptions().setCompilerArgs()` - Could not migrate to `compileTask.getOptions().getCompilerArgs().set()`
   - `compileTask.getOptions().setEncoding()` - Could not migrate to `compileTask.getOptions().getEncoding().set()`

5. `buildSrc/src/main/java/org/springframework/build/multirelease/MultiReleaseExtension.java`
   - `test.setTestClassesDirs()` - Could not migrate to `test.testClassesDirs.set()`
   - `test.setClasspath()` - Could not migrate to `test.classpath.setFrom()`

## Root Cause

The custom Gradle Provider API from `gradle-dev-distributions` is supposed to add lazy properties to Gradle types at runtime. However, the buildSrc code is being compiled against the standard Gradle 9.4 API, not the custom one. This means:

1. The `set*` methods have been removed from Gradle 10
2. The new lazy properties don't exist in the standard Gradle 9.4 API
3. The custom Provider API isn't being applied to buildSrc

## Recommendation

To complete the migration, the custom Gradle Provider API needs to be properly applied to buildSrc. This requires:

1. Configuring buildSrc to use the custom Gradle Provider API
2. Ensuring the lazy properties are available at compile time for buildSrc
3. Re-applying the migration to buildSrc files

This is beyond the scope of the current migration workflow and requires manual intervention.
