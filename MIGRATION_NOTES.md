# Migration Notes

## Third-party plugin incompatibilities (Gradle 10)

### io.freefair.aspectj (8.13.1)
The AspectJ plugin is incompatible with Gradle 10 / the Provider API distribution.
Build fails with: `Cannot have abstract method AbstractCompile.getClasspath(): ConfigurableFileCollection`.
- Excluded `spring-aspects` from the build (`settings.gradle`).
- Commented out `apply plugin: 'me.champeau.jmh'` and all JMH dependencies/config in `gradle/spring-module.gradle`.
- Made `spring-aspects` dependency conditional in `framework-api/framework-api.gradle` and `framework-docs/framework-docs.gradle`.
- **Action required**: Re-enable `spring-aspects` when `io.freefair.aspectj` releases a Gradle 10-compatible version.

### me.champeau.jmh (0.7.2)
The JMH plugin is incompatible with Gradle 10 / the Provider API distribution.
Build fails with: `Self-referencing ConfigurableFileCollections are not supported`.
- Commented out `apply plugin: 'me.champeau.jmh'` and all JMH dependencies/config in `gradle/spring-module.gradle`.
- **Action required**: Update to a newer version of the JMH plugin that supports Gradle 10.

## spring-module.gradle

All Cat-A entries processed. JMH plugin line commented out (see above).
