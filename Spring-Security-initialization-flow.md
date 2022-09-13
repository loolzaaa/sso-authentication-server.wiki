# Disclaimer

All examples on this page are relevant for the following dependencies:

- Spring Boot 2.7.3
- Spring Security 5.7.3
- Servlet type of application

The correctness of the written is not guaranteed if it applied to dependencies other than those indicated above.

If you find any inaccuracies or have additions, please feel free to contribute.

# Spring Security initialization basics

Most of the elements in spring security are built using the [interface](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/SecurityBuilder.java) `SecurityBuilder<O>` that contains one method `O build()`. Its [abstract implementation](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/AbstractSecurityBuilder.java) `AbstractSecurityBuilder<O>` ensures that the element is created once ([link](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/AbstractSecurityBuilder.java#L37-L41)).

More interesting is the successor of `AbstractSecurityBuilder<O>` class. [Its implementation](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/AbstractConfiguredSecurityBuilder.java) `AbstractConfiguredSecurityBuilder<O, B extends SecurityBuilder<O>>` allows you to customize the build process by using one or more [configurers](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/SecurityConfigurer.java) `SecurityConfigurer<O, B extends SecurityBuilder<O>>`. Every `SecurityBuilder<O>` goes through the following [steps](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/AbstractConfiguredSecurityBuilder.java#L298-L306):

- `beforeInit()` - *it can be overridden for any subclass*
- `init()` - invokes `SecurityConfigurer.init(SecurityBuilder)` for any `SecurityConfigurer` that was applied to this builder
- `beforeConfigure()` - *it can be overridden for any subclass*
- `configure()` - invokes `SecurityConfigurer.configure(SecurityBuilder)` for any `SecurityConfigurer` that was applied to this builder
- `performBuild()` - **actually builds the Object**

If the application uses **Spring Boot** and the `spring-boot-starter-data-jdbc` is included as a dependency, then autoconfiguration loads the following classes:

- `SecurityAutoConfiguration` - Auto-configuration for **Spring Security**. [Imports](https://github.com/spring-projects/spring-boot/blob/c4e47c6fade265b65c302527b43859e28b973d51/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/security/servlet/SecurityAutoConfiguration.java#L43-L44) `SpringBootWebSecurityConfiguration` and others
- `UserDetailsServiceAutoConfiguration` - Auto-configuration for a **Spring Security** in-memory `AuthenticationManager`. [Adds](https://github.com/spring-projects/spring-boot/blob/main/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/security/servlet/UserDetailsServiceAutoConfiguration.java) an `InMemoryUserDetailsManager` with a default user and generated password. This can be disabled by providing a bean of type `AuthenticationManager`, `AuthenticationProvider` or `UserDetailsService`
- `SecurityFilterAutoConfiguration` - Auto-configuration for **Spring Security's** Filter ([link](https://github.com/spring-projects/spring-boot/blob/main/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/security/servlet/SecurityFilterAutoConfiguration.java)). Register `DelegatingFilterProxyRegistrationBean`. **Configured after `SecurityAutoConfiguration`**
- `SpringBootWebSecurityConfiguration` - **@Configuration** class securing *servlet* applications. Creates `SecurityFilterChain` bean if the user **not** specifies their own. **Creates @Configuration `WebSecurityEnablerConfiguration` static class**
- `WebSecurityEnablerConfiguration` - @Configuration [marker class](https://github.com/spring-projects/spring-boot/blob/c4e47c6fade265b65c302527b43859e28b973d51/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/security/servlet/SpringBootWebSecurityConfiguration.java#L74-L80), that **adds the `@EnableWebSecurity` annotation if **Spring Security** is on the classpath and user forgets to add annotation**. This will back-off if a bean with name *"springSecurityFilterChain"* has been configured by the user

`@EnableWebSecurity` ([link](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/web/configuration/EnableWebSecurity.java)) adds the `@EnableGlobalAuthentication` (signals that the annotated class can be used to configure a global instance of `AuthenticationManagerBuilder`) annotation and loads the following classes:

- `AuthenticationConfiguration` - [loaded by](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/authentication/configuration/EnableGlobalAuthentication.java#L108) `@EnableGlobalAuthentication` and exports the authentication configuration
- `HttpSecurityConfiguration` - configuration that [exposes](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/web/configuration/HttpSecurityConfiguration.java#L80-L105) the `HttpSecurity` bean
- `WebSecurityConfiguration` - [Uses](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/web/configuration/WebSecurityConfiguration.java#L149-L174) a `WebSecurity` to create the `FilterChainProxy` that performs the web based security for **Spring Security**. It then [exports](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/web/configuration/WebSecurityConfiguration.java#L101-L126) the necessary beans. Customizations can be made to `WebSecurity` by exposing a `WebSecurityCustomizer` ([link](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/web/configuration/WebSecurityCustomizer.java)) bean.

# Spring Security configuration with multiple `SecurityFilterChain`

## Start Application configuration

Suppose you have defined two `SecurityFilterChain` beans and one `PasswordEncoder` bean:
```Java
@Order(1)
@Bean
public SecurityFilterChain firstFilterChain(HttpSecurity http) throws Exception {
    // some HttpSecurity configuration
    // ...
    return http.build();
}

@Bean
public SecurityFilterChain secondFilterChain(HttpSecurity http) throws Exception {
    // some HttpSecurity configuration
    // ...
    return http.build();
}

@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```
**NOTE.** The order in which these beans are created is determined by the `@Order` annotation. If the annotation is missing, then the bean will be defined last.

## First `SecurityFilterChain` bean creation

[Getting](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/web/configuration/HttpSecurityConfiguration.java#L80-L105) the `HttpSecurity` bean from the application context. **Please note that this bean is created each time a new one due to the prototype scope.** During this process, the following happens:

1. Get `PasswordEncoder` from application context
2. Create `DefaultPasswordEncoderAuthenticationManagerBuilder` that implements `AuthenticationManagerBuilder`
3. Create and save **GLOBAL** `AuthenticationManager` in `AuthenticationConfiguration.getAuthenticationManager()`
4. Set **GLOBAL** `AuthenticationManager` as parent of `DefaultPasswordEncoderAuthenticationManagerBuilder`
5. Create `HttpSecurity` with set `DefaultPasswordEncoderAuthenticationManagerBuilder` as Shared Object
6. Apply default configurers to `HttpSecurity`
7. Configure `SecurityFilterChain` in user Configuration
8. Build `HttpSecurity` with set **LOCAL** `AuthenticationManager` as Shared Object [built by Shared `DefaultPasswordEncoderAuthenticationManagerBuilder`]

## Second and subsequent `SecurityFilterChain` bean creation

The process almost completely repeats the one for the [first](#first-securityfilterchain-bean-creation) `SecurityFilterChain` bean. The only difference is that the **GLOBAL** `AuthenticationManager` already created and received from `AuthenticationConfiguration`.

## Common setup for `WebSecurity`

[Creating](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/web/configuration/WebSecurityConfiguration.java#L149-L174) `WebSecurity` instance in `WebSecurityConfiguration.setFilterChainProxySecurityConfigurer()`. After that, [creating](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/web/configuration/WebSecurityConfiguration.java#L101-L126) the **Spring Security** Filter Chain as `Filter` bean with name *"springSecurityFilterChain"*:

1. Add all `SecurityBuilder<? extends SecurityFilterChain>` (`SecurityFilterChain` builder) to `WebSecurity` (just lambda `() -> securityFilterChain`)
2. Customize `WebSecurity` with `WebSecurityCustomizer` instances (autowired by `WebSecurityConfiguration.setWebSecurityCustomizers(List<WebSecurityCustomizer>)`)
3. Build `WebSecurity` with add all `SecurityFilterChain`, that builds from `SecurityBuilder<? extends SecurityFilterChain>` and creating privilege evaluator entries
4. create `WebInvocationPrivilegeEvaluator` from privilege evaluator entries
5. create `FilterChainProxy` from security filter chains