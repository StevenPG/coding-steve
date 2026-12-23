---
author: StevenPG
pubDatetime: 2026-12-23T12:00:00.000Z
title: "Jackson 3 Errors in Spring Boot 4: Causes and Fixes"
slug: jackson-3-spring-boot-4-errors
featured: false
draft: false
ogImage: /assets/default-og-image.png
tags:
  - software
  - java
  - spring boot
  - jackson
  - migration
description: "A lookup table for Jackson 3 errors in Spring Boot 4, each reproduced on 4.2.1: ignored ObjectMapper beans, missing registerModule, JsonProcessingException, JsonDeserializer, JavaTimeModule, null into int failures, and renamed spring.jackson properties."
---

# Jackson 3 Errors in Spring Boot 4: Causes and Fixes

## Table of Contents

[[toc]]

## Find Your Error

Spring Boot 4 uses Jackson 3 by default. Some of what that breaks shows up as a compile error. The rest compiles, starts, and quietly does something different. This page is a lookup: find your error or symptom in the table, jump to the section, apply the fix.

| Error or symptom                                                                                                | Fix                                                                                             |
| --------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Your `@Bean ObjectMapper` has no effect on REST responses                                                       | [Return `JsonMapper`, or use a customizer](#your-custom-objectmapper-bean-is-ignored)           |
| `more than one 'primary' bean found among candidates: [objectMapper, jacksonJsonMapper]`                        | [Remove `@Primary`, return `JsonMapper`](#your-custom-objectmapper-bean-is-ignored)             |
| `cannot find symbol: method registerModule(...)`, also `configure`, `enable`, `copy`                            | [Use the builder](#cannot-find-symbol-method-registermodule)                                    |
| `package com.fasterxml.jackson.databind does not exist`                                                         | [Change the import](#package-comfasterxmljacksondatabind-does-not-exist)                        |
| `package tools.jackson.annotation does not exist`                                                               | [Change that one back](#package-comfasterxmljacksondatabind-does-not-exist)                     |
| `required a bean of type 'com.fasterxml.jackson.databind.ObjectMapper' that could not be found`                 | [Fix the leftover Jackson 2 import](#objectmapper-bean-could-not-be-found)                      |
| `@JsonSerialize` or `@JsonNaming` stopped working, or responses contain `{"array":false,"bigDecimal":false,...` | [Fix the leftover Jackson 2 import](#objectmapper-bean-could-not-be-found)                      |
| `JsonProcessingException` or `JsonMappingException` not found                                                   | [Use `JacksonException`](#jsonprocessingexception-and-catch-ioexception)                        |
| `exception IOException is never thrown in body of corresponding try statement`                                  | [Catch `JacksonException`](#jsonprocessingexception-and-catch-ioexception)                      |
| `JsonDeserializer` or `JsonSerializer` not found                                                                | [Use `ValueDeserializer` and `ValueSerializer`](#jsondeserializer-and-jsonserializer-not-found) |
| `JavaTimeModule cannot be converted to JacksonModule`                                                           | [Delete it](#javatimemodule-and-date-formats)                                                   |
| `No enum constant tools.jackson.databind.SerializationFeature.write-dates-as-timestamps`                        | [Move the property](#javatimemodule-and-date-formats)                                           |
| ``Cannot map `null` into type `int` ``                                                                          | [Set `fail-on-null-for-primitives=false`, or fix the type](#cannot-map-null-into-type-int)      |
| `Jackson2ObjectMapperBuilderCustomizer` or `JacksonAutoConfiguration` not found                                 | [Use the new names](#jackson2objectmapperbuildercustomizer-and-other-boot-renames)              |
| A `spring.jackson.*` property fails at startup or does nothing                                                  | [Use the new keys](#spring-jackson-properties-that-moved)                                       |
| `String "OPEN": not one of the values accepted for Enum class: [Open, Closed]`                                  | [Restore the old enum default](#json-that-changed-without-an-error)                             |
| Enum values, field order, or trailing content behave differently                                                | [Restore the old defaults](#json-that-changed-without-an-error)                                 |
| You can't migrate yet                                                                                           | [Stay on Jackson 2 for now](#staying-on-jackson-2-for-now)                                      |

I reproduced all of these on Spring Boot 4.2.1 with Jackson 3.1.9, and ran the same code on Boot 3.5.16 to confirm what it did before. The messages on this page are copied from those runs, and each fix has a test. The project is on GitHub: [DemosAndArticleContent/blog/jackson-3-spring-boot-4-errors](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/jackson-3-spring-boot-4-errors).

I'm not claiming this is every error Jackson 3 can produce. It covers the ones I could reproduce in a Spring MVC app. I didn't test Kotlin, WebFlux, or the XML and YAML formats.

## Which Jackson Version Does Spring Boot 4 Use?

Jackson 3. As of December 2026, the latest patches of all three supported lines (4.0.11, 4.1.4 and 4.2.1) manage the same versions:

|           | Version | Included by default                  |
| --------- | ------- | ------------------------------------ |
| Jackson 3 | 3.1.9   | Yes                                  |
| Jackson 2 | 2.21.9  | No, only if you or a library adds it |

Don't set the Jackson version yourself unless you have a specific reason. Let Boot's BOM pick it.

## Your Custom ObjectMapper Bean Is Ignored

I'm putting this one first because there's no error. This is how many of us customized Jackson in Boot 3:

```java
@Bean
ObjectMapper objectMapper() {
    return JsonMapper.builder()
            .propertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE)
            .changeDefaultPropertyInclusion(value -> value.withValueInclusion(JsonInclude.Include.NON_NULL))
            .build();
}
```

Fix the imports and it compiles on Boot 4. The app starts, with no warning in the log. The response is wrong:

```text
Boot 3.5.16:  {"first_name":"Ada"}
Boot 4.2.1:   {"firstName":"Ada","lastName":null}
```

**Why it happens.** Boot 4 auto-configures a `JsonMapper`, which is a subclass of `ObjectMapper`. It only backs off if you define a bean of type `JsonMapper`. Yours is declared as `ObjectMapper`, so Boot creates its own as well, marks it `@Primary`, and uses that for HTTP. Injecting `ObjectMapper` by type gives you Boot's mapper too. The behavior is confirmed in [spring-boot#50870](https://github.com/spring-projects/spring-boot/issues/50870), which led to a note in the official migration guide.

**Adding `@Primary` makes it worse.** Now there are two primary beans, and the app won't start:

```text
org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type 'tools.jackson.databind.json.JsonMapper' available: more than one 'primary' bean found among candidates: [objectMapper, jacksonJsonMapper]
```

### Fix: Use a JsonMapperBuilderCustomizer

This is what I'd use by default. It adjusts the mapper Boot builds instead of replacing it:

```java
import org.springframework.boot.jackson.autoconfigure.JsonMapperBuilderCustomizer;

@Bean
JsonMapperBuilderCustomizer jsonCustomizer() {
    return builder -> builder
            .propertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE)
            .changeDefaultPropertyInclusion(value -> value.withValueInclusion(JsonInclude.Include.NON_NULL));
}
```

### Alternative: Return JsonMapper

Changing the return type also works, because now Boot does back off. But take Boot's builder as a parameter:

```java
@Bean
JsonMapper jsonMapper(JsonMapper.Builder builder) {
    return builder
            .propertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE)
            .build();
}
```

If you start from a bare `JsonMapper.builder()` instead, you lose everything Boot configures. Your `spring.jackson.*` properties stop applying, and `ProblemDetail` error responses change shape:

```text
Boot's builder:       {"status":400,"title":"Bad Request","orderId":42}
JsonMapper.builder(): {"properties":{"orderId":42},"status":400,"title":"Bad Request"}
```

### ObjectMapper vs JsonMapper

`ObjectMapper` still exists in Jackson 3, and `new ObjectMapper()` still works for JSON. `JsonMapper` is the JSON-specific subclass, and it's the one with the builder.

| Situation                                 | Use                                                              |
| ----------------------------------------- | ---------------------------------------------------------------- |
| Declaring a bean                          | `JsonMapper`, always                                             |
| Changing a few settings for the whole app | `JsonMapperBuilderCustomizer`                                    |
| Injecting into your own class             | `JsonMapper` is clearer. `ObjectMapper` gets the same bean       |
| A second mapper with different settings   | `mapper.rebuild()...build()`, kept as a field rather than a bean |

## Cannot Find Symbol: Method registerModule

```text
MutatingMapper.java:10: error: cannot find symbol
        mapper.registerModule(new SimpleModule());
              ^
  symbol:   method registerModule(SimpleModule)
  location: variable mapper of type ObjectMapper
```

**Why it happens.** Mappers are immutable in Jackson 3. Every method that changed one after it was created is gone. Configuration happens on a builder, before `build()`:

```java
JsonMapper mapper = JsonMapper.builder()
        .addModule(new MyModule())
        .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, true)
        .build();
```

| Jackson 2, on the mapper                        | Jackson 3, on the builder                                      |
| ----------------------------------------------- | -------------------------------------------------------------- |
| `registerModule(m)`                             | `addModule(m)`                                                 |
| `findAndRegisterModules()`                      | `findAndAddModules()`                                          |
| `configure(...)`, `enable(...)`, `disable(...)` | same names                                                     |
| `setPropertyNamingStrategy(s)`                  | `propertyNamingStrategy(s)`                                    |
| `setSerializationInclusion(...)`                | `changeDefaultPropertyInclusion(...)`, shown below             |
| `copy()`                                        | `rebuild()`, which returns a builder with the current settings |

Inclusion takes a function now, and values and contents (map entries, for example) are set separately:

```java
.changeDefaultPropertyInclusion(value -> value
        .withValueInclusion(JsonInclude.Include.NON_NULL)
        .withContentInclusion(JsonInclude.Include.NON_NULL))
```

`rebuild()` gives you a new mapper and leaves the original alone:

```java
JsonMapper pretty = mapper.rebuild()
        .enable(SerializationFeature.INDENT_OUTPUT)
        .build();
```

In a Boot app you often don't need to register a module at all. Declare it as a `@Bean` of type `JacksonModule` (that's the new name for `Module`) and Boot adds it to the auto-configured mapper. A leftover Jackson 2 `Module` bean is ignored without a warning.

## Package com.fasterxml.jackson.databind Does Not Exist

```text
OldImport.java:1: error: package com.fasterxml.jackson.databind does not exist
import com.fasterxml.jackson.databind.ObjectMapper;
                                     ^
```

**Why it happens.** Jackson 3 moved to new packages and new Maven group IDs, so that both versions can sit on the same classpath.

```java
// Before
import com.fasterxml.jackson.databind.ObjectMapper;

// After
import tools.jackson.databind.ObjectMapper;
import tools.jackson.databind.json.JsonMapper;
```

**Don't rename the annotations.** `@JsonProperty`, `@JsonInclude`, `@JsonIgnore` and the rest of `jackson-annotations` stay in `com.fasterxml.jackson.annotation`. Jackson 3 uses the same annotations jar as Jackson 2, so one class can work with both. If your find-and-replace was too eager, you'll get this:

```text
AnnotationsRenamedToo.java:1: error: package tools.jackson.annotation does not exist
import tools.jackson.annotation.JsonProperty;
                               ^
```

There's an exception to the exception. Annotations that ship inside `jackson-databind` did move:

| Annotation                                                                    | Jackson 3 package                              |
| ----------------------------------------------------------------------------- | ---------------------------------------------- |
| `@JsonProperty`, `@JsonCreator`, `@JsonInclude`, `@JsonFormat`, `@JsonIgnore` | `com.fasterxml.jackson.annotation` (unchanged) |
| `@JsonSerialize`, `@JsonDeserialize`, `@JsonNaming`, `@JsonPOJOBuilder`       | `tools.jackson.databind.annotation`            |

At runtime, code that was compiled against Jackson 2 fails with a `NoClassDefFoundError` if the old jar is missing. This is what I got from Spring's own deprecated `Jackson2ObjectMapperBuilder`:

```text
java.lang.NoClassDefFoundError: com/fasterxml/jackson/databind/Module
Caused by: java.lang.ClassNotFoundException: com.fasterxml.jackson.databind.Module
```

If that comes from a library, look for a version that supports Jackson 3. If there isn't one, add `com.fasterxml.jackson.core:jackson-databind` without a version. Boot still manages it, and the two versions run side by side. It does make [leftover imports](#objectmapper-bean-could-not-be-found) harder to spot, though.

## ObjectMapper Bean Could Not Be Found

This one confuses people, because the import compiles:

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Parameter 0 of constructor in com.stevenpg.jacksonerrors.ReportService required a bean of type 'com.fasterxml.jackson.databind.ObjectMapper' that could not be found.

Action:

Consider defining a bean of type 'com.fasterxml.jackson.databind.ObjectMapper' in your configuration.
```

**Why it happens.** Some other library put Jackson 2 on your classpath, so old imports still compile. But Boot 4 only creates a Jackson 3 mapper. Ignore the suggested action. Change the import to `tools.jackson.databind.json.JsonMapper` and inject that.

The failed startup is the lucky case. With Jackson 2 on the classpath, these two compile, start, and give wrong output:

**Old databind annotations are ignored.** A `@JsonSerialize`, `@JsonDeserialize` or `@JsonNaming` imported from `com.fasterxml.jackson.databind.annotation` does nothing in Jackson 3. `@JsonProperty` on the same field keeps working, so the class looks half right:

```java
record Person(
        @JsonProperty("full_name")
        @com.fasterxml.jackson.databind.annotation.JsonSerialize(using = ShoutingSerializer.class)
        String name) {
}
// Expected {"full_name":"ADA"}, got {"full_name":"ada"}
```

**A Jackson 2 `JsonNode` is treated as a plain bean.** Return one from a controller and your data is replaced by its getters:

```json
{"array":false,"bigDecimal":false,"bigInteger":false,"binary":false,"boolean":false,"containerNode":true, ...}
```

Accept one as a `@RequestBody` and you get a 500 with `Type definition error: [simple type, class com.fasterxml.jackson.databind.JsonNode]`.

Search for the leftovers, and find out who brings Jackson 2 in:

```bash
grep -rnE "com\.fasterxml\.jackson\.(databind|core|datatype)" src/
```

```bash
./gradlew dependencyInsight --dependency com.fasterxml.jackson.core:jackson-databind
```

## JsonProcessingException and catch IOException

```text
OldExceptions.java:1: error: cannot find symbol
import tools.jackson.core.JsonProcessingException;
                         ^
  symbol:   class JsonProcessingException
  location: package tools.jackson.core
```

**Why it happens.** The exceptions were renamed, and they're now unchecked.

| Jackson 2                 | Jackson 3                                    |
| ------------------------- | -------------------------------------------- |
| `JsonProcessingException` | `tools.jackson.core.JacksonException`        |
| `JsonMappingException`    | `tools.jackson.databind.DatabindException`   |
| `JsonParseException`      | `tools.jackson.core.exc.StreamReadException` |
| `extends IOException`     | `extends RuntimeException`                   |

You can delete `throws JsonProcessingException` from your method signatures. The `catch` blocks need more care.

If Jackson was the only thing in the `try` that threw an `IOException`, the compiler tells you:

```text
CatchIOException.java:11: error: exception IOException is never thrown in body of corresponding try statement
        catch (IOException ex) {
        ^
```

If anything else in the block throws `IOException`, it compiles and **your fallback stops working**:

```java
try {
    String json = Files.readString(file);          // still throws IOException
    return mapper.readValue(json, Settings.class); // no longer does
}
catch (IOException ex) {
    return Settings.defaults();
}
```

On Boot 3.5, malformed JSON in that file returned the defaults. On Boot 4 the exception goes straight past the `catch`:

```text
tools.jackson.core.exc.UnexpectedEndOfInputException: Unexpected end-of-input within/between Object entries
```

**The fix** is to catch both:

```java
catch (IOException | JacksonException ex) {
    return Settings.defaults();
}
```

Two related changes:

- `@ExceptionHandler(IOException.class)` no longer matches Jackson failures. My test endpoint went to a 500 until I changed it to `JacksonException.class`.
- Reading from an `InputStream` or `File` no longer throws `IOException` either. A real I/O failure arrives wrapped in `JacksonIOException`, which is also a `JacksonException`.

To find the silent ones, search for `catch (IOException` and check each block that touches a mapper.

## JsonDeserializer and JsonSerializer Not Found

```text
OldDeserializer.java:5: error: cannot find symbol
import tools.jackson.databind.JsonDeserializer;
                             ^
  symbol:   class JsonDeserializer
  location: package tools.jackson.databind
```

**Why it happens.** The base classes were renamed to `ValueDeserializer` and `ValueSerializer`. Once you change that, two more errors appear:

```text
HalfMigratedDeserializer.java:10: error: deserialize(JsonParser,DeserializationContext) in HalfMigratedDeserializer cannot override deserialize(JsonParser,DeserializationContext) in ValueDeserializer
...
  overridden method does not throw IOException
...
HalfMigratedDeserializer.java:11: error: cannot find symbol
        JsonNode node = parser.getCodec().readTree(parser);
                              ^
  symbol:   method getCodec()
  location: variable parser of type JsonParser
```

Remove `throws IOException`, and replace `parser.getCodec().readTree(parser)` with `context.readTree(parser)`. A full Jackson 3 deserializer:

```java
import org.springframework.boot.jackson.JacksonComponent;

import tools.jackson.core.JsonParser;
import tools.jackson.databind.DeserializationContext;
import tools.jackson.databind.JsonNode;
import tools.jackson.databind.ValueDeserializer;

@JacksonComponent
public class MoneyDeserializer extends ValueDeserializer<Money> {

    @Override
    public Money deserialize(JsonParser parser, DeserializationContext context) {
        JsonNode node = context.readTree(parser);
        return new Money(node.required("amount").decimalValue(), node.required("currency").stringValue());
    }
}
```

`@JacksonComponent` is Boot's new name for `@JsonComponent`. With it, component scanning finds the class and Boot registers it for you.

The serializer:

```java
@JacksonComponent
public class MoneySerializer extends ValueSerializer<Money> {

    @Override
    public void serialize(Money value, JsonGenerator gen, SerializationContext context) {
        gen.writeStartObject();
        gen.writeNumberProperty("amount", value.amount());
        gen.writeStringProperty("currency", value.currency());
        gen.writeEndObject();
    }
}
```

| Jackson 2                                            | Jackson 3                                              |
| ---------------------------------------------------- | ------------------------------------------------------ |
| `JsonDeserializer<T>`                                | `ValueDeserializer<T>`                                 |
| `JsonSerializer<T>`                                  | `ValueSerializer<T>`                                   |
| `SerializerProvider`                                 | `SerializationContext`                                 |
| `gen.writeStringField(...)`, `writeNumberField(...)` | `writeStringProperty(...)`, `writeNumberProperty(...)` |
| `parser.getCodec().readTree(parser)`                 | `context.readTree(parser)`                             |
| `@JsonComponent`                                     | `@JacksonComponent`                                    |

### JsonNode Got Stricter

Custom deserializers usually read from a `JsonNode`, and some of those methods now throw where they used to return a default:

```text
tools.jackson.databind.exc.JsonNodeException: 'StringNode' method `asInt()` cannot coerce value "abc" to `int`: value not a valid String representation of `int`
tools.jackson.databind.exc.JsonNodeException: 'IntNode' method `stringValue()` cannot convert value 5 to `java.lang.String`: value type not String
```

| Call                                           | Jackson 2 | Jackson 3                          |
| ---------------------------------------------- | --------- | ---------------------------------- |
| `asInt()` on `"abc"`                           | `0`       | throws. `asInt(0)` returns `0`     |
| `textValue()`, now `stringValue()`, on `5`     | `null`    | throws. `asString()` returns `"5"` |
| `asText()`, now `asString()`, on a JSON `null` | `"null"`  | `""`                               |

Receiving a `Page<T>` from another service fails for a different reason. I covered that in [Fixing Page Deserialization in Spring Boot 4](/posts/spring-boot-4-page-deserialization-jackson3/).

## JavaTimeModule and Date Formats

With only Jackson 3 on the classpath, you get `package com.fasterxml.jackson.datatype.jsr310 does not exist`. If Jackson 2 is there too, it's this:

```text
OldJavaTimeModule.java:5: error: incompatible types: JavaTimeModule cannot be converted to JacksonModule
    JsonMapper mapper = JsonMapper.builder().addModule(new JavaTimeModule()).build();
                                                       ^
```

**The fix is to delete it.** `java.time` support is built into Jackson 3. Remove the module registration and the `jackson-datatype-jsr310` dependency. The same goes for `Jdk8Module` and `ParameterNamesModule`, which were also merged in.

### The Date Property That Stops Startup

Plenty of Boot apps have this line, and on Boot 4 it stops the app from starting:

```properties
spring.jackson.serialization.write-dates-as-timestamps=false
```

```text
Failed to bind properties under 'spring.jackson.serialization' to java.util.Map<tools.jackson.databind.SerializationFeature, java.lang.Boolean>:

    Reason: failed to convert java.lang.String to tools.jackson.databind.SerializationFeature (caused by java.lang.IllegalArgumentException: No enum constant tools.jackson.databind.SerializationFeature.write-dates-as-timestamps)
```

Date settings moved to a new `DateTimeFeature` enum. If your value is `false`, delete the line, because that's now Jackson's default. If you do want timestamps, use the new key:

```properties
spring.jackson.datatype.datetime.write-dates-as-timestamps=true
```

In code, `SerializationFeature.WRITE_DATES_AS_TIMESTAMPS` becomes `DateTimeFeature.WRITE_DATES_AS_TIMESTAMPS`, from `tools.jackson.databind.cfg`.

### What Changes in the Output

Less than you might expect. Boot already wrote ISO-8601 dates in 3.5, so in my test `Instant`, `LocalDate`, `OffsetDateTime`, `ZonedDateTime` and `Duration` came out the same on both versions. Only `java.util.Date` changed:

```text
Boot 3.5.16:  "2026-12-15T09:30:00.000+00:00"
Boot 4.2.1:   "2026-12-15T09:30:00.000Z"
```

It's the same instant, but it breaks clients that parse with a fixed pattern and tests that compare strings. To get the offset back:

```properties
spring.jackson.datatype.datetime.write-utc-as-offset=true
```

Mappers you create yourself with `new ObjectMapper()` are different. In Jackson 2 those wrote timestamps unless you turned that off. In Jackson 3 they write ISO-8601 strings.

## Cannot Map null Into Type int

```text
tools.jackson.databind.exc.MismatchedInputException: Cannot map `null` into type `int` (set `DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES` to 'false' to allow)
 at [Source: REDACTED (`StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` disabled); byte offset: #UNKNOWN] (through reference chain: com.stevenpg.jacksonerrors.OrderLine["quantity"])
```

From a controller, the caller gets a 400 and you see `HttpMessageNotReadableException: JSON parse error` in the log.

**Why it happens.** `FAIL_ON_NULL_FOR_PRIMITIVES` is off by default in Jackson 2 and on by default in Jackson 3. A `null` for an `int`, `long`, `boolean` or other primitive used to become `0` or `false`. Now it fails.

**It also fails when the field is missing.** This is the part that surprised me. With this record:

```java
record OrderLine(String sku, int quantity) {
}
```

| Request body                   | Boot 3.5.16       | Boot 4.2.1                                     |
| ------------------------------ | ----------------- | ---------------------------------------------- |
| `{"sku":"A1","quantity":null}` | `quantity` is `0` | 400                                            |
| `{"sku":"A1"}`                 | `quantity` is `0` | 400, with the same "Cannot map `null`" message |

A missing record component is passed to the constructor as `null`, so it hits the same check. A regular class with a field or setter isn't affected by a missing value, only by an explicit `null`.

### Restore the Old Behavior

```properties
spring.jackson.deserialization.fail-on-null-for-primitives=false
```

Or in YAML:

```yaml
spring:
  jackson:
    deserialization:
      fail-on-null-for-primitives: false
```

Or in code, which you'll want if you build the mapper yourself, because the property only reaches the mapper Boot configures:

```java
@Bean
JsonMapperBuilderCustomizer allowNullPrimitives() {
    return builder -> builder.disable(DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES);
}
```

If you set this property and still get the error, check whether you're using a [custom mapper bean](#your-custom-objectmapper-bean-is-ignored) or a mapper created with `new`.

### Or Fix the Type

I'd set the property to get through the upgrade, then fix the types that need it. A missing quantity that silently becomes `0` is usually a bug. If the value really is optional, say so:

```java
record OrderLine(String sku, Integer quantity) {
    OrderLine {
        quantity = quantity == null ? 1 : quantity;
    }
}
```

To allow it for a single field and keep the check everywhere else:

```java
record OrderLine(String sku, @JsonSetter(nulls = Nulls.AS_EMPTY) int quantity) {
}
```

## Jackson2ObjectMapperBuilderCustomizer and Other Boot Renames

```text
OldBootCustomizer.java:1: error: package org.springframework.boot.autoconfigure.jackson does not exist
import org.springframework.boot.autoconfigure.jackson.Jackson2ObjectMapperBuilderCustomizer;
                                                     ^
```

**Why it happens.** Boot 4 split its auto-configuration into modules, and the Jackson classes moved to `org.springframework.boot.jackson.autoconfigure`.

| Boot 3.5                                              | Boot 4                                                           |
| ----------------------------------------------------- | ---------------------------------------------------------------- |
| `Jackson2ObjectMapperBuilderCustomizer`               | `JsonMapperBuilderCustomizer`                                    |
| `JacksonAutoConfiguration`                            | same name, new package                                           |
| `Jackson2ObjectMapperBuilder` (from Spring Framework) | `JsonMapper.Builder` (from Jackson)                              |
| `@JsonComponent`                                      | `@JacksonComponent`, still in `org.springframework.boot.jackson` |

```java
import org.springframework.boot.jackson.JacksonComponent;
import org.springframework.boot.jackson.autoconfigure.JacksonAutoConfiguration;
import org.springframework.boot.jackson.autoconfigure.JsonMapperBuilderCustomizer;
```

The new customizer gives you Jackson's own `JsonMapper.Builder`, not Spring's wrapper, so the method names change too:

```java
// Before
@Bean
Jackson2ObjectMapperBuilderCustomizer customizer() {
    return builder -> builder.simpleDateFormat("yyyy-MM-dd");
}

// After
@Bean
JsonMapperBuilderCustomizer customizer() {
    return builder -> builder.defaultDateFormat(new SimpleDateFormat("yyyy-MM-dd"));
}
```

**Watch `spring.autoconfigure.exclude`.** If you exclude `JacksonAutoConfiguration` by name in a properties file, the old package name is silently ignored and the auto-configuration runs anyway. An `exclude = JacksonAutoConfiguration.class` in code at least fails to compile.

### Spring Jackson Properties That Moved

| Boot 3.5 key                                                       | Boot 4 key                                                           | If you don't change it |
| ------------------------------------------------------------------ | -------------------------------------------------------------------- | ---------------------- |
| `spring.jackson.serialization.write-dates-as-timestamps`           | `spring.jackson.datatype.datetime.write-dates-as-timestamps`         | Startup fails          |
| `spring.jackson.serialization.write-durations-as-timestamps`       | `spring.jackson.datatype.datetime.write-durations-as-timestamps`     | Startup fails          |
| `spring.jackson.deserialization.adjust-dates-to-context-time-zone` | `spring.jackson.datatype.datetime.adjust-dates-to-context-time-zone` | Startup fails          |
| `spring.jackson.serialization.write-enums-using-to-string`         | `spring.jackson.datatype.enum.write-enums-using-to-string`           | Startup fails          |
| `spring.jackson.deserialization.read-unknown-enum-values-as-null`  | `spring.jackson.datatype.enum.read-unknown-enum-values-as-null`      | Startup fails          |
| `spring.jackson.parser.allow-comments`                             | `spring.jackson.json.read.allow-java-comments`                       | **Silently ignored**   |
| `spring.jackson.generator.*`                                       | `spring.jackson.json.write.*` or `spring.jackson.write.*`            | **Silently ignored**   |

The startup failures are easy, because the error lists every valid value. The rule behind them: any date or enum feature that used to be under `serialization` or `deserialization` is now under `datatype.datetime` or `datatype.enum`.

The `parser` and `generator` keys are the ones to search for by hand. `spring-boot-properties-migrator` doesn't help here. I had it on the classpath with `spring.jackson.parser.allow-comments` set, and it reported nothing.

```bash
grep -rnE "jackson" src/main/resources/
```

Settings that are still in the same enum keep their old key. `fail-on-unknown-properties`, `accept-single-value-as-array` and `fail-on-null-for-primitives` are all still under `spring.jackson.deserialization`.

## JSON That Changed Without an Error

These compile and start. You find out from a failing test, or from a client. This is one object, with an enum that overrides `toString()`:

```text
Boot 3.5.16:  {"title":"Broken build","status":"OPEN","assigneeId":7}
Boot 4.2.1:   {"assigneeId":7,"status":"Open","title":"Broken build"}
```

| What changed                                          | Restore it with                                                  |
| ----------------------------------------------------- | ---------------------------------------------------------------- |
| Properties are sorted alphabetically                  | `spring.jackson.mapper.sort-properties-alphabetically=false`     |
| Enums are **written** with `toString()`, not `name()` | `spring.jackson.datatype.enum.write-enums-using-to-string=false` |
| Enums are **read** with `toString()`, not `name()`    | `spring.jackson.datatype.enum.read-enums-using-to-string=false`  |
| Extra content after the JSON value is a 400           | `spring.jackson.deserialization.fail-on-trailing-tokens=false`   |
| `null` for a primitive is a 400                       | [See above](#cannot-map-null-into-type-int)                      |

Check the enum change first. If any of your enums override `toString()` for display, your API contract just changed in both directions. Clients that still send the old value get a 400, with this in your log:

```text
Cannot deserialize value of type `com.stevenpg.jacksonerrors.Ticket$Status` from String "OPEN": not one of the values accepted for Enum class: [Open, Closed]
```

Set both properties, or put `@JsonProperty("OPEN")` on each constant so the JSON no longer depends on a default.

### Restore Everything at Once

```properties
spring.jackson.use-jackson2-defaults=true
```

This keeps Jackson 3 but configures it the way Boot 3 configured Jackson 2. In my tests it brought back the property order, enum names, `java.util.Date` format, `null` handling and trailing content, and the output matched Boot 3.5.16 exactly.

It only changes defaults. It doesn't bring back old packages, classes or property names. It isn't deprecated as of 4.2.1, so it's a good way to split the work: do the compile errors in one release, and the behavior changes in another.

## Staying on Jackson 2 for Now

If a library you depend on has no Jackson 3 support, Boot 4 can still auto-configure Jackson 2:

```kotlin
implementation("org.springframework.boot:spring-boot-jackson2")
```

Three things to know before you rely on it.

**1. Adding it doesn't switch your endpoints back.** You can inject a Jackson 2 `ObjectMapper` again, but Spring MVC keeps using Jackson 3 until you say otherwise:

```properties
spring.http.converters.preferred-json-mapper=jackson2
```

(The docs list `spring.http.codecs.preferred-json-mapper` for WebFlux. I haven't tested that one.)

**2. It has its own property prefix.** The Jackson 2 mapper reads `spring.jackson2.*` and ignores `spring.jackson.*`. The old customizer and `@JsonComponent` are there too, under `org.springframework.boot.jackson2`.

**3. It's going away soon.** The module has been deprecated since 4.0, and the Javadoc in 4.2.1 says "for removal in 4.3.0". Spring's reference docs only say "a future Spring Boot 4.x release", so the exact version could still move, but plan on 4.2 being the last one that has it. You'll see it in the build:

```text
warning: [removal] Jackson2ObjectMapperBuilderCustomizer in org.springframework.boot.jackson2.autoconfigure has been deprecated and marked for removal
```

So which should you pick?

| Your situation                                       | Use                                                                                   |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Your own code is ready, but the JSON must not change | Jackson 3 with `use-jackson2-defaults=true`                                           |
| A library needs Jackson 2 classes internally         | Jackson 3, plus a plain `com.fasterxml.jackson.core:jackson-databind` dependency      |
| A library needs a Jackson 2 `ObjectMapper` bean      | `spring-boot-jackson2`, with your endpoints left on Jackson 3                         |
| You have too many custom serializers to move at once | `spring-boot-jackson2` with `preferred-json-mapper=jackson2`, and a date to remove it |

## A Checklist for the Silent Ones

The compiler finds most of this for you. It won't find these:

1. `@Bean ObjectMapper` declarations. Change them to a customizer or `JsonMapper`.
2. `catch (IOException` around a mapper call.
3. Leftover `com.fasterxml.jackson.databind` imports, if Jackson 2 is still on the classpath.
4. `spring.jackson.parser.*` and `spring.jackson.generator.*` keys, and old names in `spring.autoconfigure.exclude`.
5. Enums that override `toString()`.
6. Records with primitive components where clients may leave the field out.

## Resources

- [Demo project for this post](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/jackson-3-spring-boot-4-errors), with a test for each error
- [Jackson 2 and Jackson 3 example apps, side by side](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/jackson-2-to-3-migration-guide)
- [Jackson 3 migration guide](https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md) from the Jackson project
- [Spring Boot 4.0 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [Spring Boot JSON reference documentation](https://docs.spring.io/spring-boot/reference/features/json.html)
- [spring-boot#50870: replacing the auto-configured mapper requires a JsonMapper bean](https://github.com/spring-projects/spring-boot/issues/50870)
- [The Ultimate Guide to Spring Boot 4 Migration](/posts/ultimate-guide-spring-boot-4-migration/), for everything that isn't Jackson
- [The Ultimate Guide to Spring Security 7 Migration](/posts/ultimate-guide-spring-security-7-migration/), for Jackson 3 in sessions and tokens
- [Spring Boot 4.1 to 4.2: What's New and What Breaks](/posts/spring-boot-4-2-whats-new-what-breaks/)
