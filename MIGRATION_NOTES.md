# Migration notes — Gradle 10 Provider API distribution

## Third-party plugin incompatibilities requiring manual workarounds

### `me.champeau.jmh` (disabled)

**Symptom:** Configuring any project that applies the JMH plugin fails with:

    > Could not create task ':<module>:jmhCompileGeneratedClasses'.
       > Self-referencing ConfigurableFileCollections are not supported.
         Use the from() method to add to a ConfigurableFileCollection.

**Cause:** The plugin's internal closure on the `jmhCompileGeneratedClasses`
`JavaCompile` task does `task.classpath = ... + task.classpath`. In
Gradle 10, `task.classpath` is a `ConfigurableFileCollection`, and `+` on
the right-hand side produces a union that still references the left-hand
collection. The new setter rejects the self-reference at configuration time.

**Upstream status:** Still present in the latest released version, 0.7.3.

**Workaround applied:** Commented out `apply plugin: 'me.champeau.jmh'`
and the associated `jmh {}` / `processJmhResources` / `jmhJar {}` blocks
in `gradle/spring-module.gradle`. JMH benchmarks are not part of the
standard build (`help`, `assemble`) so disabling the plugin does not
affect the migration target. Re-enable once the plugin ships a
Gradle-10-compatible release.

### `io.freefair.aspectj` (disabled → `spring-aspects` excluded)

**Symptom:** Configuring `spring-aspects` fails with:

    > Could not create task ':spring-aspects:compileAspectj'.
       > Could not generate a decorated class for type AspectjCompile.
          > Cannot have abstract method AbstractCompile.getClasspath():
            ConfigurableFileCollection.

**Cause:** Gradle 10's `AbstractCompile.getClasspath()` is now
`abstract ConfigurableFileCollection`. The plugin's `AspectjCompile`
subclass declares a concrete `public FileCollection getClasspath()`
that does not override the new abstract method (return type is wider,
not covariant). The Gradle decorator therefore cannot implement the
abstract method and aborts class generation.

**Upstream status:** Present in the latest release, 9.2.0.

**Workaround applied:**

- Excluded `spring-aspects` from `settings.gradle`.
- Removed the `implementation(project(":spring-aspects"))` dependency
  from `framework-docs/framework-docs.gradle`.
- Removed the `springAspectsOutput` classpath contribution to the
  aggregated javadoc task in `framework-api/framework-api.gradle`.
- Excluded `org/springframework/docs/core/aop/aopatconfigurable/**`
  from the `framework-docs` `main` source set (Java + Kotlin). Those
  two `ApplicationConfiguration` doc snippets import
  `org.springframework.context.annotation.aspectj.EnableSpringConfigured`,
  which lives in `spring-aspects`. The other `@aspectj` doc examples
  depend only on the third-party `org.aspectj:aspectjweaver` types
  (already a declared dependency) and still compile.

Re-include once the freefair plugin ships a Gradle-10-compatible release.
