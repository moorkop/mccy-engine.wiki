This page describes the specific Spring profiles interpreted by the MCCY application code. [Refer to this page](http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-profiles.html#boot-features-adding-active-profiles) to see how to activate the profiles listed below.

During active development and when using IntelliJ's Spring Boot run configuration, the profiles can be specified here:

![](https://i.imgur.com/IjvPao0.png)

## The Profiles

### dev

* Implies `basicAuth`

### basicAuth

* Enables HTTP basic authentication to simplify interactive REST usage
* Turns off CSRF