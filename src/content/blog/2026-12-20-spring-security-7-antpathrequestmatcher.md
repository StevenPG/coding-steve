---
author: StevenPG
pubDatetime: 2026-12-20T12:00:00.000Z
title: "Spring Security 7: Replacing AntPathRequestMatcher"
slug: spring-security-7-antpathrequestmatcher
featured: false
draft: false
ogImage: /assets/default-og-image.png
tags:
  - software
  - java
  - spring boot
  - spring security
description: AntPathRequestMatcher cannot be resolved after moving to Spring Security 7 or Spring Boot 4? Here is the shortest fix, a before/after table, and the cases where the new matcher silently stops securing a URL.
---

# Spring Security 7: Replacing AntPathRequestMatcher

## Table of Contents

[[toc]]

## The Error You're Seeing

You moved to Spring Boot 4 or Spring Security 7, and the build stops here:

```text
[ERROR] OldMatchers.java:[4,53] cannot find symbol
  symbol:   class AntPathRequestMatcher
  location: package org.springframework.security.web.util.matcher
```

Eclipse's compiler words it differently:

```text
The import org.springframework.security.web.util.matcher.AntPathRequestMatcher cannot be resolved
```

Still on Spring Security 6.5? Then it's a warning from Maven:

```text
[WARNING] SecurityConfig.java:[13,60] org.springframework.security.web.util.matcher.AntPathRequestMatcher
in org.springframework.security.web.util.matcher has been deprecated and marked for removal
```

I produced those three myself, with the file paths shortened. Two more get pasted a lot, and I believe they come from IntelliJ IDEA, but I didn't reproduce them: `Cannot resolve symbol 'AntPathRequestMatcher'` and `'org.springframework.security.web.util.matcher.AntPathRequestMatcher' is deprecated and marked for removal`.

They all mean the same thing. **`AntPathRequestMatcher` was deprecated in 6.5 and removed in 7.0.** `MvcRequestMatcher` went with it, and on Spring Boot 4.2 so did `HandlerMappingIntrospector`, which its constructor needs. The fix is the same for both matchers.

## The Fix

Inside `requestMatchers(...)`, delete the matcher and pass the string:

```java
// Before
.requestMatchers(new AntPathRequestMatcher("/admin/**")).hasRole("ADMIN")
.requestMatchers(new AntPathRequestMatcher("/orders/**", "POST")).hasRole("ADMIN")

// After
.requestMatchers("/admin/**").hasRole("ADMIN")
.requestMatchers(HttpMethod.POST, "/orders/**").hasRole("ADMIN")
```

Where the API only accepts a `RequestMatcher`, use `PathPatternRequestMatcher`:

```java
import static org.springframework.security.web.servlet.util.matcher.PathPatternRequestMatcher.pathPattern;

.logout((logout) -> logout.logoutRequestMatcher(pathPattern("/logout")))
```

For most applications that's the whole job. **Read on if either of these applies to you**, because the obvious replacement can leave a URL unprotected without an error:

- You set `spring.mvc.servlet.path`, especially if you used `MvcRequestMatcher`.
- You match paths case-insensitively, in Spring Security or in Spring MVC.

## Before and After

| Before (6.x)                                                      | After (7.x)                                                     |
| ----------------------------------------------------------------- | --------------------------------------------------------------- |
| `requestMatchers(new AntPathRequestMatcher("/a/**"))`             | `requestMatchers("/a/**")`                                      |
| `requestMatchers(new AntPathRequestMatcher("/a/**", "POST"))`     | `requestMatchers(HttpMethod.POST, "/a/**")`                     |
| `requestMatchers(antMatcher(HttpMethod.POST))`                    | `requestMatchers(HttpMethod.POST)`                              |
| `requestMatchers(new MvcRequestMatcher(introspector, "/a/{id}"))` | `requestMatchers("/a/{id}")`                                    |
| `ignoringRequestMatchers(new AntPathRequestMatcher("/hooks/**"))` | `ignoringRequestMatchers("/hooks/**")`                          |
| `logoutRequestMatcher(new AntPathRequestMatcher("/logout"))`      | `logoutRequestMatcher(pathPattern("/logout"))`                  |
| `RequestMatcher m = antMatcher("/a/**")`                          | `RequestMatcher m = pathPattern("/a/**")`                       |
| `new AntPathRequestMatcher("/a/**", null, false)`                 | Needs a parser, [see below](#case-insensitive-matching)         |
| `new AntPathRequestMatcher("/a/**/b")`                            | No direct equivalent, [see below](#-in-the-middle-of-a-pattern) |

## When You Need a Matcher Object

A string is enough in `requestMatchers`, `securityMatcher` and `ignoringRequestMatchers`. In Security 7 it becomes a `PathPatternRequestMatcher` for you.

You need the object for setters and constructors that take a `RequestMatcher`, or for a rule under a different base path:

```java
// 7.0 and later
pathPattern("/admin/**");
pathPattern(HttpMethod.POST, "/admin/**");

// Works on 6.5 too
PathPatternRequestMatcher.withDefaults().matcher("/admin/**");
PathPatternRequestMatcher.withDefaults().matcher(HttpMethod.POST, "/admin/**");

// With a servlet path
PathPatternRequestMatcher.withDefaults().basePath("/mvc").matcher("/orders/**");
```

## What Can Silently Go Wrong

I ran the same rules against Spring Boot 3.5.16 (Security 6.5.11) and Spring Boot 4.2.1 (Security 7.2.1). The Security 7 tests also pass on Boot 4.0.11 (Security 7.0.10). [The demo project is on GitHub](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/spring-security-7-antpathrequestmatcher).

| Situation                                                        | 6.5                        | 7                | Security risk?      |
| ---------------------------------------------------------------- | -------------------------- | ---------------- | ------------------- |
| Servlet path, `MvcRequestMatcher` swapped for `pathPattern(...)` | Secured                    | **Open**         | **Yes**             |
| Servlet path, plain string for a _different_ servlet             | HTTP 500                   | **Open**         | **Yes**             |
| Case-insensitive matcher swapped for `pathPattern(...)`          | Secured                    | **Open**         | **Yes**             |
| Case-insensitive Spring MVC, plain string, Spring Boot           | Secured                    | **Open**         | **Yes**             |
| `**` in the middle                                               | Works with the Ant matcher | Fails at startup | No, it's loud       |
| No leading slash, `new AntPathRequestMatcher("admin/**")`        | **Open**                   | Fails at startup | It was one _before_ |
| Trailing slash                                                   | Same                       | Same             | Nothing new         |

### Servlet Path and MvcRequestMatcher

Say you set `spring.mvc.servlet.path=/mvc` and have a controller at `/orders/1`, so the real URL is `/mvc/orders/1`. `MvcRequestMatcher` ignored the `/mvc` part. `PathPatternRequestMatcher` doesn't.

| Rule on Security 7 with Spring Boot                                      | `/mvc/orders/1` |
| ------------------------------------------------------------------------ | --------------- |
| `requestMatchers("/orders/**")`                                          | Secured         |
| `requestMatchers(withDefaults().basePath("/mvc").matcher("/orders/**"))` | Secured         |
| `requestMatchers(pathPattern("/orders/**"))`                             | **Open**        |
| `requestMatchers("/mvc/orders/**")`                                      | **Open**        |

The last row surprised me. Spring Boot 4 publishes a `PathPatternRequestMatcher.Builder` bean that already contains your servlet path, and strings go through it. Add `/mvc` yourself and the rule is for `/mvc/mvc/orders/**`.

The same prefix breaks rules for other servlets. With a second servlet at `/metrics/*`, the string `"/metrics/**"` now means `/mvc/metrics/**`, and the servlet is open. Use `pathPattern("/metrics/**")` there, because it adds no prefix.

If you use Spring Security without Spring Boot, nothing adds the prefix for you. Use `basePath`.

### Case-Insensitive Matching

`pathPattern("/admin/**")` is case-sensitive, so `/ADMIN/users` goes straight past it. To replace `new AntPathRequestMatcher("/admin/**", null, false)`, bring your own parser:

```java
PathPatternParser parser = new PathPatternParser();
parser.setCaseSensitive(false);

RequestMatcher admin = PathPatternRequestMatcher.withPathPatternParser(parser).matcher("/admin/**");
```

**This one can catch you even if you only ever used strings.** If you made Spring MVC case-insensitive through `configurePathMatch`, a string rule followed that setting on 6.5. On Spring Boot 4 it doesn't: the controller still answers `/ADMIN/users`, but the rule no longer matches it. Publishing this bean makes string rules use MVC's parser again:

```java
@Bean
PathPatternRequestMatcherBuilderFactoryBean requestMatcherBuilder() {
    return new PathPatternRequestMatcherBuilderFactoryBean();
}
```

It replaces Boot's builder, so if you also have a servlet path, call `setBasePath("/mvc")` on it.

### `**` in the Middle of a Pattern

`/api/**/admin` no longer parses. The application refuses to start:

```text
PatternParseException: {*...} or ** pattern elements should be placed at the start or end of the pattern
```

`**` works at the start or the end, but only once. `/**/*.css` and `/**/admin` still work. `/**/admin/**` doesn't.

If there is always exactly one segment in between, use `/api/*/admin`. Otherwise list the paths or use `RegexRequestMatcher`. Its regex has to match the whole URL, query string included. The [6.5 migration docs](https://docs.spring.io/spring-security/reference/6.5/migration-7/web.html) suggest `regexMatcher("\\.jsp$")`, and in my test that didn't match `/a/b.jsp`. The pattern `/**/*.jsp` did.

### Missing Leading Slash

Security 7 rejects it at startup with `pattern must start with a /`. That's an improvement: on 6.5, `new AntPathRequestMatcher("admin/**")` was accepted and never matched anything. If you hit this error, check whether that URL was ever protected.

### Trailing Slashes

I expected a difference here and found none. On both versions, `/admin` doesn't match `/admin/`, while `/admin/**` matches `/admin`, `/admin/` and everything below. If a controller answers on both, secure it with `/admin/**`.

## Filters and Login/Logout URLs

You may have read that the `String` setters on filters are gone. They aren't. `setFilterProcessesUrl`, `setExitUserUrl` and `setSwitchUserUrl` still compile on 7.2.1. They now build a `PathPatternRequestMatcher`, so the pattern rules above apply.

If you want to pass a matcher, these are the methods:

| Filter                                             | Matcher setter                               |
| -------------------------------------------------- | -------------------------------------------- |
| `UsernamePasswordAuthenticationFilter` and similar | `setRequiresAuthenticationRequestMatcher`    |
| `LogoutFilter`                                     | `setLogoutRequestMatcher`                    |
| `SwitchUserFilter`                                 | `setExitUserMatcher`, `setSwitchUserMatcher` |

The migration docs show `setRequest(...)` for the first one. That method doesn't exist on the filter.

For `SwitchUserFilter`, include the method: `pathPattern(HttpMethod.POST, "/exit")`. The `String` setters only match POST, and a matcher without a method accepts GET too.

## Prepare on 6.5 First

You can switch while you're still on 6.5, where the old classes compile. Replace the matcher objects with `PathPatternRequestMatcher.withDefaults().matcher(...)`, adding `basePath` if you have a servlet path. Then publish this bean so strings use the new matcher too:

```java
@Bean
PathPatternRequestMatcherBuilderFactoryBean requestMatcherBuilder() {
    return new PathPatternRequestMatcherBuilderFactoryBean();
}
```

Bad patterns now fail at startup on 6.5, exactly as they will on 7.

**Don't use that bean if you have a servlet path.** It doesn't know about it, and your string rules stop matching. Publish the builder instead:

```java
@Bean
PathPatternRequestMatcher.Builder requestMatcherBuilder() {
    return PathPatternRequestMatcher.withDefaults().basePath("/mvc");
}
```

Once you're on Spring Boot 4 you can delete either bean, unless you need it for case-insensitive matching.

## Does OpenRewrite Handle It?

Not when I tried it. I ran `UpgradeSpringSecurity_7_0` and `UpgradeSpringBoot_4_0` from `rewrite-spring` 6.37.1 on the 6.5 demo. The Boot recipe updated the `pom.xml`. Neither touched a single `AntPathRequestMatcher` or `MvcRequestMatcher`, so plan to do this by hand.

## Test It

Whatever you change, add a test for a URL that must stay closed:

```java
mvc.perform(get("/admin/users")).andExpect(status().isForbidden());
```

Expect a redirect or a 401 instead if you use form login or HTTP Basic. If you have a servlet path, test against a running server, since MockMvc doesn't set up servlet mappings for you.

For everything else that changed, see my [Ultimate Guide to Spring Security 7](/posts/ultimate-guide-spring-security-7-migration/).

## Resources

- [Demo project with all the tests](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/spring-security-7-antpathrequestmatcher)
- [Spring Security 6.5: preparing for 7, web migrations](https://docs.spring.io/spring-security/reference/6.5/migration-7/web.html)
- [Spring Security: authorize HTTP requests](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
- [PathPattern syntax](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/pattern/PathPattern.html)
