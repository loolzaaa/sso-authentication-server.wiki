Most of the elements in spring security are built using the [interface](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/SecurityBuilder.java) `SecurityBuilder<O>` that contains one method `O build()`. Its [abstract implementation](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/AbstractSecurityBuilder.java) `AbstractSecurityBuilder<O>` ensures that the element is created once ([link](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/AbstractSecurityBuilder.java#L37-L41)).

More interesting is the successor of `AbstractSecurityBuilder<O>` class. [Its implementation](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/AbstractConfiguredSecurityBuilder.java) `AbstractConfiguredSecurityBuilder<O, B extends SecurityBuilder<O>>` allows you to customize the build process by using one or more [configurers](https://github.com/spring-projects/spring-security/blob/5.7.3/config/src/main/java/org/springframework/security/config/annotation/SecurityConfigurer.java) `SecurityConfigurer<O, B extends SecurityBuilder<O>>`. Every `SecurityBuilder<O>` goes through the following [steps](https://github.com/spring-projects/spring-security/blob/173d74d693579e80a6f5504d2db907f3f45d8c87/config/src/main/java/org/springframework/security/config/annotation/AbstractConfiguredSecurityBuilder.java#L298-L306):

- `beforeInit()` - *it can be overridden for any subclass*
- `init()` - invokes SecurityConfigurer.init(SecurityBuilder) for any SecurityConfigurer that was applied to this builder
- `beforeConfigure()` - *it can be overridden for any subclass*
- `configure()` - invokes SecurityConfigurer.configure(SecurityBuilder) for any SecurityConfigurer that was applied to this builder
- `performBuild()` - **actually builds the Object**

If the application uses **Spring Boot** and the `spring-boot-starter-data-jdbc` is included as a dependency, then autoconfiguration loads the following classes:

- `SecurityAutoConfiguration` - Auto-configuration for Spring Security. Imports `SpringBootWebSecurityConfiguration` and others
- `UserDetailsServiceAutoConfiguration` - Auto-configuration for a Spring Security in-memory AuthenticationManager. Adds an InMemoryUserDetailsManager with a default user and generated password. This can be disabled by providing a bean of type AuthenticationManager, AuthenticationProvider or UserDetailsService
- `SecurityFilterAutoConfiguration` - Auto-configuration for Spring Security's Filter. Register `DelegatingFilterProxyRegistrationBean`. Configured after `SecurityAutoConfiguration`
- `SpringBootWebSecurityConfiguration` - @Configuration class securing servlet applications. Creates `SecurityFilterChain` bean if the user not specifies their own. **Creates @Configuration `WebSecurityEnablerConfiguration` class**
- `WebSecurityEnablerConfiguration` - @Configuration marker class, that **adds the `@EnableWebSecurity` annotation if Spring Security is on the classpath and user forgets to add annotation**. This will back-off if a bean with name *"springSecurityFilterChain"* has been configured by the user

`@EnableWebSecurity` adds the `@EnableGlobalAuthentication` (signals that the annotated class can be used to configure a global instance of `AuthenticationManagerBuilder`) annotation and loads the following classes:

- `AuthenticationConfiguration` - loaded by `@EnableGlobalAuthentication` and exports the authentication Configuration
- `HttpSecurityConfiguration` - configuration that exposes the HttpSecurity bean
- `WebSecurityConfiguration` - Uses a `WebSecurity` to create the `FilterChainProxy` that performs the web based security for Spring Security. It then exports the necessary beans. Customizations can be made to `WebSecurity` by exposing a `WebSecurityCustomizer` bean.

FIRST in multiple filter chain

@Bean("prototype") HttpSecurity in HttpSecurityConfiguration -> 
-> create PasswordEncoder ->
-> create DefaultPasswordEncoderAuthenticationManagerBuilder ->
-> AuthenticationManagerBuilder build AuthenticationManager -> 
-> save created AuthenticationManager in AuthenticationConfiguration ->
-> set created AuthenticationManager as parent of DefaultPasswordEncoderAuthenticationManagerBuilder ->
-> create HttpSecurity with set DefaultPasswordEncoderAuthenticationManagerBuilder as Shared Object in AbstractConfiguredSecurityBuilder ->
-> set defaults for HttpSecurity ->
-> setup HttpSecurity in filter chain bean expose -> 
-> build HttpSecurity with set AuthenticationManager as Shared Object [build it from shared AuthenticationManagerBuilder]

SECOND and next in multiple filter chain

@Bean("prototype") HttpSecurity in HttpSecurityConfiguration -> 
-> create PasswordEncoder ->
-> create DefaultPasswordEncoderAuthenticationManagerBuilder ->
-> get already created AuthenticationManager from AuthenticationConfiguration -> 
-> set created AuthenticationManager as parent of DefaultPasswordEncoderAuthenticationManagerBuilder ->
-> create HttpSecurity with set DefaultPasswordEncoderAuthenticationManagerBuilder as Shared Object in AbstractConfiguredSecurityBuilder ->
-> set defaults for HttpSecurity ->
-> setup HttpSecurity in filter chain bean expose -> 
-> build HttpSecurity with set AuthenticationManager as Shared Object [build it from shared AuthenticationManagerBuilder]

Common setup for WebSecurity

Creating WebSecurity instance in WebSecurityConfiguration#setFilterChainProxySecurityConfigurer ->
-> @Bean Filter with name 'springSecurityFilterChain' ->
-> add all SecurityBuilder<? extends SecurityFilterChain> to WebSecurity (just lambda () -> SecurityFilterChain) ->
-> customize WebSecurity with WebSecurityCustomizer instances (autowired by WebSecurityConfiguration#setWebSecurityCustomizers) ->
-> build WebSecurity with add all SecurityFilterChain [build it from SecurityBuilder<? extends SecurityFilterChain>]
and creating privilege evaluator entries ->
-> create WebInvocationPrivilegeEvaluator from privilege evaluator entries ->
-> create FilterChainProxy from security filter chains