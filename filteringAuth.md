# Filtering access

In SAML (a la federated, education) there is a convention to release specific values of eduPersonEntitlement as a means of licensing. The [test IdP](https://samltest.id/) releases eduPersonEntitlement == ?lib? - we can use this to assign an **authority** to a user to grant access:

[SAMLSecurityconfig.java](https://github.com/jim-reespotter/SpringBootSAML/blob/BasicSAML/src/main/java/stuff/things/SprintBootSAML/SAMLSecurityConfig.java):
```
        http
            .saml2Login(settings) // Customizer...
                .addFilterBefore(filter, Saml2WebSsoAuthenticationFilter.class).antMatcher("/**")  // 
            .authorizeRequests()
            .antMatchers("/attributes").hasAuthority("ADMIN")
            .anyRequest().authenticated();
```
- so they need ADMIN authority to access /attributes

[SAML2LoginSettings.java(https://github.com/jim-reespotter/SpringBootSAML/blob/BasicSAML/src/main/java/stuff/things/SprintBootSAML/Saml2LoginSettings.java):
```

```