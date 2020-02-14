![Services defined for bug-free-spork](https://github.com/Jan-Ka/bug-free-spork/blob/wiki/wiki/images/bug-free-spork_services.png)

The [Client Requirement](https://github.com/Jan-Ka/bug-free-spork/issues/2) suggests that future target APIs might be structured as microservices. They are grouped together in a facade service (`BusinessLogicService`) that makes them available to all other consumers within the application.

This enables to replace either single services or the full facade later.

## `DemoDataService`

bug-free-spork doesn't run off a backend system (such as [Koa](https://koajs.com/) on node) which would allow for run-time data provisioning. This means that all data must be available during build time. A small convenience feature was added to load demo data by JSON module in `DemoDataService` which at least does not require code changes.