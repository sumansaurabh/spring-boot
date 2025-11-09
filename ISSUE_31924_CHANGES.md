# GitHub Issue #31924: Auto-configure Jersey with JacksonJaxbXMLProvider

## Summary
This fix adds auto-configuration support for `JacksonJaxbXMLProvider` when using Jersey with Jackson for XML marshalling/unmarshalling. The configuration ensures that the `spring.jackson.*` properties are respected when serializing/deserializing XML through Jersey endpoints.

## Changes Made

### 1. JerseyAutoConfiguration.java
**File**: `/vercel/sandbox/module/spring-boot-jersey/src/main/java/org/springframework/boot/jersey/autoconfigure/JerseyAutoConfiguration.java`

Added a new nested configuration class `JacksonJaxbXMLProviderConfiguration` that:
- Activates when `com.fasterxml.jackson.jakarta.rs.xml.JacksonJaxbXMLProvider` is on the classpath
- Activates when an `XmlMapper` bean is available (auto-configured by `JacksonAutoConfiguration`)
- Creates a `JacksonJaxbXMLProvider` bean configured with the auto-configured `XmlMapper`
- Registers the provider with Jersey's `ResourceConfig` via a `ResourceConfigCustomizer`
- Backs off when a custom `JacksonJaxbXMLProvider` bean is already defined

### 2. build.gradle
**File**: `/vercel/sandbox/module/spring-boot-jersey/build.gradle`

Added optional dependencies:
- `com.fasterxml.jackson.jakarta.rs:jackson-jakarta-rs-xml-provider` - for the JacksonJaxbXMLProvider class
- `project(":module:spring-boot-jackson")` - for the XmlMapper auto-configuration

### 3. Test Files

#### JerseyAutoConfigurationJacksonJaxbXMLProviderTests.java
**File**: `/vercel/sandbox/module/spring-boot-jersey/src/test/java/org/springframework/boot/jersey/autoconfigure/JerseyAutoConfigurationJacksonJaxbXMLProviderTests.java`

Tests that verify:
- `JacksonJaxbXMLProvider` bean is auto-configured
- `XmlMapper` bean is auto-configured
- XML responses are serialized using the auto-configured `XmlMapper`
- Jackson properties (e.g., `spring.jackson.default-property-inclusion:non-null`) are respected

#### JerseyAutoConfigurationCustomJacksonJaxbXMLProviderTests.java
**File**: `/vercel/sandbox/module/spring-boot-jersey/src/test/java/org/springframework/boot/jersey/autoconfigure/JerseyAutoConfigurationCustomJacksonJaxbXMLProviderTests.java`

Tests that verify:
- Custom `JacksonJaxbXMLProvider` bean takes precedence over auto-configuration
- The auto-configuration backs off when a custom provider is defined

## How It Works

1. When `jackson-jakarta-rs-xml-provider` is on the classpath and an `XmlMapper` bean exists, Spring Boot will:
   - Create a `JacksonJaxbXMLProvider` bean configured with the auto-configured `XmlMapper`
   - Register this provider with Jersey's `ResourceConfig`

2. The `XmlMapper` is auto-configured by `JacksonAutoConfiguration` and respects all `spring.jackson.*` properties including:
   - `spring.jackson.default-property-inclusion`
   - `spring.jackson.date-format`
   - `spring.jackson.property-naming-strategy`
   - `spring.jackson.serialization.*`
   - `spring.jackson.deserialization.*`
   - And all other Jackson configuration properties

3. Users can now use Jersey with XML endpoints and have their Jackson configuration automatically applied, without needing to manually configure the `JacksonJaxbXMLProvider`.

## Usage Example

### Before (Manual Configuration Required)
```java
@Configuration
public class JerseyResourceSpringConfig {

    @Bean
    public ResourceConfig jerseyResourceConfig(final Jackson2ObjectMapperBuilder builder) {
        final var resourceConfig = new ResourceConfig();
        // Manual configuration needed
        final var mapper = (XmlMapper) builder.createXmlMapper(true)
                .findModulesViaServiceLoader(true)
                .build();
        resourceConfig.register(new JacksonJaxbXMLProvider(mapper, JacksonJaxbXMLProvider.DEFAULT_ANNOTATIONS));
        return resourceConfig;
    }
}
```

### After (Automatic Configuration)
```java
@Configuration
public class JerseyResourceSpringConfig {

    @Bean
    public ResourceConfig jerseyResourceConfig() {
        final var resourceConfig = new ResourceConfig();
        // JacksonJaxbXMLProvider is automatically registered!
        // spring.jackson.* properties are automatically respected!
        return resourceConfig;
    }
}
```

Or even simpler, just define your Jersey endpoints and the XML provider will be auto-configured:

```java
@Component
@Path("/api")
public class MyResource {
    
    @GET
    @Produces(MediaType.APPLICATION_XML)
    public MyObject getObject() {
        return new MyObject();
    }
}
```

## Benefits

1. **Consistency**: XML serialization through Jersey now respects the same `spring.jackson.*` properties as JSON serialization
2. **Simplicity**: No manual configuration required for common use cases
3. **Flexibility**: Users can still provide custom `JacksonJaxbXMLProvider` beans if needed
4. **Convention over Configuration**: Follows Spring Boot's philosophy of sensible defaults with easy customization

## Testing

The implementation includes comprehensive tests that verify:
- Auto-configuration activates correctly when dependencies are present
- Jackson properties are respected in XML serialization
- Custom providers take precedence (back-off behavior)
- Integration with Jersey endpoints works correctly
