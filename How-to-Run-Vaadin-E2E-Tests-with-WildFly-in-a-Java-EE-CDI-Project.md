# How to Run Vaadin E2E Tests with WildFly in a Java EE CDI Project

End-to-end tests verify the application through a real browser and a real
application server. In this project, Maven assembles the Vaadin application as
a WAR, provisions WildFly, deploys the WAR, runs Vaadin TestBench tests in
headless Chrome, and shuts the server down again.

The working example is the `bookstore-starter-flow-it` module. It tests the
Vaadin UI and its CDI-backed services together, unlike BrowserlessTest unit
tests, which use an in-memory component tree.

## What the test build does

The command used by this project is:

```powershell
mvn verify -pl bookstore-starter-flow-it -am -Pintegration-tests
```

The options have distinct jobs:

* `verify` runs the complete integration-test lifecycle, including cleanup and
  Failsafe result verification.
* `-pl bookstore-starter-flow-it` selects the integration-test module.
* `-am` also builds its reactor dependencies, including the UI, backend, and
  custom component modules.
* `-Pintegration-tests` enables the profile that starts WildFly and configures
  Maven Failsafe.

The lifecycle is:

```text
package
  Build the UI WAR and assemble the IT WAR
pre-integration-test
  Provision/start WildFly, then deploy the IT WAR
integration-test
  Run *IT classes with Maven Failsafe and Vaadin TestBench
post-integration-test
  Undeploy the WAR, then shut down WildFly
verify
  Fail the build if an integration test failed
```

Always invoke `verify`, not only `integration-test`. Failsafe postpones the
build failure until `verify`, allowing `post-integration-test` to stop WildFly
even when a browser test fails.

## Prerequisites

The local run needs:

* the JDK and Maven versions required by the parent project
* Chrome or Chromium installed
* ports `8080` and `9990` available for WildFly HTTP and management traffic
* a Vaadin TestBench license or entitlement appropriate for the project

The test creates Selenium's `ChromeDriver` directly. With current Selenium,
Selenium Manager can resolve a compatible driver when one is not already on
`PATH`. Corporate proxies or offline builds may require preinstalling the
driver and configuring Selenium accordingly.

WildFly itself does not need to be installed manually. The Maven plugin uses
the configured WildFly version and provisions its server under the module's
`target/server` directory.

## 1. Define shared versions

The parent POM centralizes the Vaadin and WildFly versions:

```xml
<properties>
    <vaadin.version>25.2.7</vaadin.version>
    <wildfly.version>41.0.1.Final</wildfly.version>
    <wildfly.plugin.version>6.0.1.Final</wildfly.plugin.version>
    <version.junit-jupiter>6.0.3</version.junit-jupiter>
</properties>
```

The Vaadin BOM in the parent's `dependencyManagement` supplies compatible
versions for Vaadin artifacts, including TestBench.

Use a WildFly release compatible with the Jakarta EE and Servlet versions used
by the application. This project uses the Jakarta EE 11 API and a Servlet 6
application.

## 2. Create a dedicated integration-test WAR

The IT module has `war` packaging:

```xml
<artifactId>bookstore-starter-flow-it</artifactId>
<packaging>war</packaging>
```

It depends on the application WAR as a runtime WAR dependency:

```xml
<dependency>
    <groupId>${project.groupId}</groupId>
    <artifactId>bookstore-starter-flow-ui</artifactId>
    <version>${project.version}</version>
    <type>war</type>
    <scope>runtime</scope>
</dependency>
```

The Maven WAR plugin overlays that dependency into the IT WAR. The result is a
deployable copy of the application rather than an empty test web application.
The backend is added as a runtime JAR and ends up under `WEB-INF/lib`:

```xml
<dependency>
    <groupId>${project.groupId}</groupId>
    <artifactId>bookstore-starter-flow-backend</artifactId>
    <version>${project.version}</version>
    <scope>runtime</scope>
</dependency>
```

The module also declares the Vaadin runtime classes needed while assembling the
WAR and TestBench for test code:

```xml
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>vaadin-core</artifactId>
</dependency>
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>flow-server</artifactId>
</dependency>
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>vaadin-testbench-junit6</artifactId>
    <scope>test</scope>
</dependency>
```

Finally, configure WAR assembly:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-war-plugin</artifactId>
    <version>3.3.2</version>
    <configuration>
        <failOnMissingWebXml>false</failOnMissingWebXml>
    </configuration>
</plugin>
```

No separate `web.xml` is needed because Vaadin and Jakarta Servlet support
programmatic initialization.

## 3. Configure the WildFly Maven plugin

Keep server startup inside an opt-in profile so ordinary unit-test builds do
not launch an application server:

```xml
<profile>
    <id>integration-tests</id>
    <build>
        <plugins>
            <plugin>
                <groupId>org.wildfly.plugins</groupId>
                <artifactId>wildfly-maven-plugin</artifactId>
                <version>${wildfly.plugin.version}</version>
                <configuration>
                    <version>${wildfly.version}</version>
                </configuration>
                <executions>
                    <execution>
                        <id>start-wildfly</id>
                        <phase>pre-integration-test</phase>
                        <goals>
                            <goal>start</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>deploy-application</id>
                        <phase>pre-integration-test</phase>
                        <goals>
                            <goal>deploy</goal>
                        </goals>
                        <configuration>
                            <filename>${project.build.finalName}.war</filename>
                            <name>ROOT.war</name>
                            <runtimeName>ROOT.war</runtimeName>
                        </configuration>
                    </execution>
                    <execution>
                        <id>undeploy-application</id>
                        <phase>post-integration-test</phase>
                        <goals>
                            <goal>undeploy</goal>
                        </goals>
                        <configuration>
                            <name>ROOT.war</name>
                        </configuration>
                    </execution>
                    <execution>
                        <id>stop-wildfly</id>
                        <phase>post-integration-test</phase>
                        <goals>
                            <goal>shutdown</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</profile>
```

`start` provisions and starts the configured server. `deploy` sends the WAR
built by the IT module to the management endpoint. Giving the deployment the
runtime name `ROOT.war` makes Undertow register it at context root `/`.
`undeploy` and `shutdown` reverse those actions after the tests.

Execution order matters because both `start` and `deploy` use
`pre-integration-test`: list `start-wildfly` before `deploy-application`.
Likewise, undeploy before shutting down the server.

### Choose the context path deliberately

This repository deploys `ROOT.war`, and the WildFly server log confirms:

```text
Registered web context: '/' for server 'default-server'
```

Therefore, the natural local application URL is `http://localhost:8080/`.

At the time of writing, `AbstractViewTest` instead builds this URL:

```text
http://localhost:8080/bookstore-starter-flow-ui-1.1-SNAPSHOT/
```

Because the WAR is deployed at `/`, WildFly treats
`bookstore-starter-flow-ui-1.1-SNAPSHOT` as a Vaadin route, not as the servlet
context. The current tests happen to pass because the application's access
listener redirects unauthenticated navigation to the Login view. Do not depend
on that side effect in new tests.

Use one of these consistent configurations:

1. Keep `runtimeName` as `ROOT.war` and set the test base URL to
   `http://localhost:8080/`.
2. Deploy with a non-root runtime name and use that exact context path in the
   tests.

A configurable base URL is preferable for both local and CI runs:

```java
private static String getURL(String route) {
    String baseUrl = System.getProperty("test.base.url",
            "http://localhost:8080/");
    return URI.create(baseUrl).resolve(route).toString();
}
```

Then CI can override it with `-Dtest.base.url=http://wildfly:8080/` without
changing test code.

## 4. Configure Maven Failsafe

Failsafe is intended for integration tests that need setup and teardown around
them. The project enables both of its lifecycle goals:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <version>3.5.2</version>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <systemPropertyVariables>
            <trimStackTrace>false</trimStackTrace>
            <enableAssertions>true</enableAssertions>
        </systemPropertyVariables>
    </configuration>
</plugin>
```

Failsafe's default class-name patterns include `*IT`, so the current classes
`LoginScreenIT`, `AboutViewIT`, and `SampleCrudViewIT` need no explicit include.
Reports are written to:

```text
bookstore-starter-flow-it/target/failsafe-reports/
```

## 5. Build a shared TestBench base class

All current browser tests extend `AbstractViewTest`, which extends
`BrowserTestBase` and supplies a WebDriver:

```java
public abstract class AbstractViewTest extends BrowserTestBase
        implements DriverSupplier {

    private static final int SERVER_PORT = 8080;
    private final String route;

    protected AbstractViewTest() {
        this("");
    }

    protected AbstractViewTest(String route) {
        this.route = route;
    }

    @Override
    public WebDriver createDriver() {
        ChromeOptions options = new ChromeOptions();
        options.addArguments("--headless=new", "--disable-gpu");
        return new ChromeDriver(options);
    }
}
```

`BrowserTestBase` and `@BrowserTest` manage the browser test lifecycle. The
`DriverSupplier` implementation selects headless Chrome. Add environment-specific
Chrome options here, for example `--no-sandbox` and `--disable-dev-shm-usage`
when a Linux container requires them.

The shared `@BeforeEach` method opens the application and normalizes the visual
environment:

```java
@BeforeEach
public void setup() {
    getDriver().get(getURL(route));

    Parameters.setScreenshotComparisonTolerance(0.05);
    Parameters.setScreenshotComparisonCursorDetection(true);
    testBench().resizeViewPortTo(1280, 800);
    Parameters.setMaxScreenshotRetries(3);
    Parameters.setScreenshotRetryDelay(1000);

    waitForDevServer();
    disableDevTools();
    disableCopilot();
}
```

`waitForDevServer()` waits for Vaadin development-mode frontend preparation.
The fixed viewport and screenshot parameters make visual comparisons more
repeatable. The project also hides Vaadin development overlays so they do not
cover controls or alter screenshots.

### Capture screenshots on failure

The base class registers TestBench's JUnit extension:

```java
@RegisterExtension
public ScreenshotOnFailureExtension screenshotOnFailureExtension =
        new ScreenshotOnFailureExtension(this, true);
```

Failed runs write diagnostic screenshots under the module. This repository
keeps `error-screenshots` for failures and `reference-screenshots` for visual
comparison baselines.

## 6. Model reusable UI regions as page objects

TestBench page objects turn DOM details into application-level actions. For
example, the Login view is represented by a custom element wrapper:

```java
@Element("div")
@Attribute(name = "class", contains = "login-screen")
public class LoginViewElement extends TestBenchElement {

    public void login(String username, String password) {
        waitUntil(ExpectedConditions
                .presenceOfElementLocated(By.id("vaadinLoginUsername")));

        $(SelectElement.class).single().selectByText("en_GB");

        var form = $(LoginFormElement.class).single();
        form.getUsernameField().setValue(username);
        form.getPasswordField().setValue(password);
        form.submit();
    }
}
```

`@Element` identifies the root tag and `@Attribute` narrows the match. The test
can then express login without repeating selectors:

```java
$(LoginViewElement.class).single().login("admin", "admin");
```

The same pattern is used for the application layout:

```java
@Element("div")
@Attribute(name = "class", contains = "main-layout")
public class MainLayoutElement extends TestBenchElement {

    public boolean hasMenuLink(String label) {
        return $(SideNavElement.class).single()
                .getItemByLabel(label) != null;
    }

    public void clickMenuLink(String label) {
        var item = $(SideNavElement.class).single().getItemByLabel(label);
        if (item == null) {
            throw new IllegalArgumentException("No " + label);
        }
        item.click();
    }
}
```

Prefer stable IDs, semantic TestBench element classes, and application-specific
page objects. Avoid long CSS or XPath selectors tied to incidental DOM nesting.

## 7. Write an E2E test

Use `@BrowserTest` for browser test methods. The existing test classes also use
same-thread execution because they share the one deployed application and its
mutable mock data:

```java
@Execution(ExecutionMode.SAME_THREAD)
public class LoginScreenIT extends AbstractViewTest {

    @BrowserTest
    public void loginAsAdmin_hasAdminViewLink() {
        $(LoginViewElement.class).single().login("admin", "admin");

        Assertions.assertTrue(
                $(MainLayoutElement.class).single().hasMenuLink("Admin"),
                "Expected link to admin view");
    }
}
```

TestBench's `$` finder locates browser-side elements. Use the Vaadin component
wrappers where possible:

```java
GridElement grid = $(GridElement.class).single();
grid.getCell(0, 0).click();

ProductFormElement form = $(ProductFormElement.class).single();
waitUntil(driver -> form.isOpen());
form.getProductNameElement().setValue("Updated title");
form.getSaveButtonElement().click();

Assertions.assertEquals("Updated title", grid.getCell(0, 0).getText());
```

This flow exercises the browser event, server round trip, CDI-created view and
presenter, backend service, and rendered Grid update.

### Wait for state, not time

Vaadin communication is asynchronous. Use `waitUntil` or Selenium expected
conditions for observable states:

```java
waitUntil(driver -> form.isOpen());
```

Do not add fixed sleeps. Condition-based waits are faster and less sensitive to
machine speed.

### Keep test data independent

`SampleCrudViewIT` changes the first product's title and creates another
product. The backend is shared for the lifetime of the deployment, so later
tests can observe earlier mutations. Same-thread execution prevents concurrent
writes but does not reset data.

For a larger suite, reset test data before each test, expose a test-only reset
fixture, or create unique values and clean them up. Tests should not depend on
method execution order.

## 8. Run and diagnose the suite

Run the complete workflow from the repository root:

```powershell
mvn verify -pl bookstore-starter-flow-it -am -Pintegration-tests
```

Useful output locations are:

```text
bookstore-starter-flow-it/target/failsafe-reports/
bookstore-starter-flow-it/target/server/standalone/log/server.log
bookstore-starter-flow-it/error-screenshots/
```

The current suite contains seven browser tests:

* three login and authorization tests in `LoginScreenIT`
* one About view test in `AboutViewIT`
* three inventory CRUD and authorization tests in `SampleCrudViewIT`

### Run one integration-test class

Failsafe accepts its normal `it.test` selector:

```powershell
mvn verify -pl bookstore-starter-flow-it -am -Pintegration-tests `
    -Dit.test=LoginScreenIT `
    -Dfailsafe.failIfNoSpecifiedTests=false
```

The final property prevents upstream reactor modules from failing merely
because they do not contain the selected IT class.

## CI and remote browsers

The current base class recognizes `-Dtest.use.hub=true` and changes the
deployment hostname to the `HOSTNAME` environment variable. However,
`createDriver()` still creates a local `ChromeDriver`; it does not construct a
`RemoteWebDriver`. Treat the current hub support as incomplete.

For Selenium Grid, provide a `RemoteWebDriver` whose URL and capabilities come
from CI properties, and make the application base URL configurable separately.
The browser container must be able to resolve and reach the WildFly host; from
inside a container, `localhost` points to that container rather than the Maven
runner.

## Troubleshooting

### WildFly cannot start

Check that ports `8080` and `9990` are free. Inspect
`target/server/standalone/log/server.log`. A previous interrupted build may have
left a server process running; stop that process before retrying.

### Deployment succeeds but the browser gets a 404

Compare WildFly's `Registered web context` log entry with the test base URL.
`ROOT.war` maps to `/`. A differently named runtime WAR normally maps to a
context derived from that name.

### ChromeDriver cannot create a session

Check that Chrome is installed and compatible with the resolved driver. In CI,
verify sandbox and shared-memory settings. Selenium CDP version warnings are
usually non-fatal, but updating the Selenium/TestBench dependency is appropriate
when browser and supported CDP versions drift too far apart.

### A component is not found

Wait for a meaningful application state before querying. Confirm that the page
object's `@Element`, `@Attribute`, or ID still matches the rendered DOM. Prefer
TestBench's Vaadin component wrappers because they understand shadow DOM and
component-specific behavior.

### WildFly remains running after a build

Use `verify` so Failsafe can defer test failures until after cleanup. If Maven
is terminated during startup or deployment, lifecycle cleanup cannot run; stop
the provisioned server manually or terminate its Java process before the next
build.

## Recommended layout

```text
bookstore-starter-flow-it/
├── pom.xml
├── error-screenshots/
├── reference-screenshots/
└── src/test/java/com/vaadin/samples/
    ├── AbstractViewTest.java
    ├── MainLayoutElement.java
    ├── authentication/
    │   ├── LoginScreenIT.java
    │   └── LoginViewElement.java
    ├── about/
    │   ├── AboutViewIT.java
    │   └── BookstoreTitleElement.java
    └── crud/
        ├── SampleCrudViewIT.java
        └── ProductFormElement.java
```

Keep Maven responsible for the server lifecycle, keep browser creation and
base URL handling in one base class, and keep selectors inside page objects.
That division makes tests readable while still exercising the complete Vaadin,
CDI, WildFly, and browser stack.