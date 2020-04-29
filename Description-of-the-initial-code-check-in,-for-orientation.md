# Client

# Server
This is a fairly basic spring boot application

Notable

The @SpringBootApplication in BookingApplication is the hook into the spring boot framework for the application and allows spring to run rhe application in an embedded server, Tomcat by default.

In your IDE expand the maven panel.  under sprin-boot you will see spring-boot:run.  run this target to run the application


Annotated as @Configuration and extends WebSecurityConfigurerAdapter so it will contain configuration!

`http.cors().and().csrf().disable();
    http.headers().frameOptions().disable();`

these two lines are important to allow the client connect to the server alongside the simpleCorsFilter() method which explicitly allows our client access and the level of access allowed

