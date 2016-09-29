## Selenium Module

Selenium module allows you to launch browser instances using a Deployment Provider.

```java
SeleniumEphemeral seleniumEphemeral = new SeleniumEphemeral.Builder(deploymentContext)
            .withDesiredCapabilities(DesiredCapabilities.firefox())
            .build()

RemoteWebDriver remoteWebDriver = seleniumEphemeral.get();
remoteWebDriver.get("http://yahoo.com");
```

### Configuration

SeleniumEphemeral can be configured with following parameters:

- `desiredCapablities`: Defines browser type to be used (Firefox, Chrome)