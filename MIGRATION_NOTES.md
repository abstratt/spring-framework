# Gradle 10 Migration Notes

## Disabled third-party plugin: `me.champeau.jmh` (JMH) 0.7.2

**Where:** `gradle/spring-module.gradle` — the `apply plugin: 'me.champeau.jmh'`
line and its accompanying `dependencies { jmh ... }`, `jmh { ... }`,
`processJmhResources`, and `jmhJar { ... }` configuration blocks have been
commented out.

**Why:** Under the Gradle 10 Provider API build, configuring the project fails
during `:spring-aop:jmhCompileGeneratedClasses` task creation with:

    > Self-referencing ConfigurableFileCollections are not supported.
    > Use the from() method to add to a ConfigurableFileCollection.

The stack trace points at
`me.champeau.jmh.JMHPlugin$_createJmhCompileGeneratedClassesTask_closure9`
(`JMHPlugin.groovy:166`). The plugin does a Groovy property assignment of the
form `classpath = classpath + ...` on the generated JavaCompile task. In Gradle
10 this now routes through `ConfigurableFileCollection.setFrom(...)`, and
because the union expression on the right-hand side still references the task's
own `classpath`, Gradle rejects it as a self-reference.

This is a plugin-side issue, not build-script code we own, so it cannot be
fixed by the per-property migration rules in `migration-reference/`.

**Follow-up:** upgrade to a JMH plugin version that avoids self-referencing
`classpath` assignment (or patches around Gradle 10's strict self-reference
check) and re-enable the plugin block in `gradle/spring-module.gradle`.

## Excluded subproject: `spring-aspects`

**Where:** `settings.gradle` — the `include "spring-aspects"` line is
commented out, removing the subproject from the build.

**Why:** `spring-aspects/spring-aspects.gradle` applies the
`io.freefair.aspectj` plugin (version 8.13.1). Under the Gradle 10 Provider
API build, task creation fails with:

    > Could not create task ':spring-aspects:compileAspectj'.
    >  > Could not create task of type 'AspectjCompile'.
    >     > Could not generate a decorated class for type AspectjCompile.
    >        > Cannot have abstract method
    >          AbstractCompile.getClasspath(): ConfigurableFileCollection.

`AbstractCompile.getClasspath()` became abstract and returns a
`ConfigurableFileCollection` in this distribution. The plugin's
`AspectjCompile` task class was compiled against the old signature
(`FileCollection getClasspath()` with a concrete field-backed
implementation) and so Gradle's decoration step cannot generate a subclass.

This is a plugin-side binary-compatibility issue, not something that can be
fixed from build scripts by the migration rules in `migration-reference/`.

**Follow-up:** upgrade `io.freefair.aspectj` to a version compiled against
the Gradle 10 Provider API (once published), re-enable `spring-aspects` in
`settings.gradle`, and re-migrate any lazy-property call sites that appear in
`spring-aspects/spring-aspects.gradle`.

