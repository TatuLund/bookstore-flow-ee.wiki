# How to Test Custom Vaadin Components in Isolation

A custom Vaadin component usually has two sides: a Java API used by the
application and browser behavior implemented by JavaScript, TypeScript, and
CSS. Test those sides at different levels. Keep Java-side checks small and
fast, then run focused browser tests against a test-only Vaadin view.

The working example is the `bookstore-starter-flow-my-component` module. It
contains the `BookstoreTitle` Java wrapper, its Lit implementation, and all the
infrastructure needed to test the component without starting the bookstore
application.

The main bookstore application runs on WildFly because it uses Java EE
services. The custom component itself is Java EE agnostic: it only needs a
servlet container capable of hosting Vaadin. Its isolated test view can
therefore run on lightweight Jetty, which starts faster and keeps component
tests independent of the application's deployment environment.

## Run the tests

From the project root, run the fast tests with:

```powershell
mvn test -pl bookstore-starter-flow-my-component
```

Run the browser integration tests with:

```powershell
mvn verify -pl bookstore-starter-flow-my-component -Pintegration-tests
```

Use `verify`, not `integration-test`. Maven Failsafe reports the final result in
the `verify` phase, after the `post-integration-test` phase has had a chance to
stop Jetty.

The same commands can be run inside the module by omitting the `-pl` option.

## Prerequisites

The tests require:

* the JDK and Maven versions configured by the project
* Chrome or Chromium for the browser tests
* ports `8080` and `8081` available for Jetty and its stop command
* a Vaadin TestBench license or entitlement appropriate for the project

The browser test creates `ChromeDriver` directly. Current Selenium versions can
use Selenium Manager to find or download a compatible driver. Offline networks
or corporate proxies may require a preinstalled driver.

## 1. Test the Java wrapper first

A custom component's Java wrapper can often be checked without a server or a
browser. `BookstoreTitleTest` constructs the component and verifies its custom
element tag:

```java
@Test
void testTitle() {
    var title = new BookstoreTitle();
    assertEquals("bookstore-title", title.getElement().getTag());
}
```

The class name ends in `Test`, so Maven Surefire runs it during `mvn test`.
This level is suitable for Java properties, event registration, child
components, and other behavior represented in Flow's server-side component
tree. It cannot prove that browser CSS, animation, shadow DOM, or JavaScript
works.

## 2. Add a test-only host view

Browser behavior needs a running Vaadin application. Keep that host inside
`src/test/java` so it is not shipped as part of the component library:

```java
@Route("bookstore-title")
public class BookstoreTitleView extends VerticalLayout {
    public BookstoreTitleView() {
        add(new BookstoreTitle());
    }
}
```

The example also has a test-only `Config` implementing
`AppShellConfigurator`. It loads the Lumo stylesheet required by the host page.
The view should contain only the component and the smallest amount of layout or
configuration needed to render it.

Vaadin must discover these test classes when Jetty starts. The
`integration-tests` profile uses `maven-resources-plugin` during
`process-test-classes` to copy the compiled test classes from `target/test-classes`
to `target/classes`. This makes the route and app shell visible to the test
application while leaving their sources out of the component's main code.

## 3. Model the custom element for TestBench

A small TestBench element class gives browser tests a component-specific API:

```java
@Element("bookstore-title")
public class BookstoreTitleElement extends TestBenchElement {
    public TestBenchElement getTitle() {
        return $(TestBenchElement.class).id("title");
    }
}
```

Prefer methods that expose meaningful parts or actions over repeating raw CSS
selectors in every test. The example maps the `<bookstore-title>` element and
provides access to its internal title element.

## 4. Start with a reusable browser-test base

`AbstractComponentTest` extends `BrowserTestBase` and implements
`DriverSupplier`. For local runs, it creates headless Chrome:

```java
@Override
public WebDriver createDriver() {
    var options = new ChromeOptions();
    options.addArguments("--headless=new", "--disable-gpu");
    return new ChromeDriver(options);
}
```

Before each test, the base class opens
`http://localhost:8080/<component-route>`, waits for the Vaadin development
server, fixes the viewport at `1280 x 800`, and hides development overlays.
Keeping the viewport stable is important for repeatable visual assertions.

The base also registers `ScreenshotOnFailureExtension`. Failed browser tests
write diagnostic images under `error-screenshots`. Its screenshot comparison
settings allow a 5 percent difference and retry up to three times, one second
apart. Add approved baseline images under `reference-screenshots` when using
TestBench screenshot comparison APIs.

## 5. Test behavior that only a browser can see

`BookstoreTitleIT` verifies that the title's splash animation reaches the DOM:

```java
@BrowserTest
void testSplashAnimation() {
    var title = $(BookstoreTitleElement.class).waitForFirst();
    Boolean animated = (Boolean) executeScript(
            "return arguments[0].getAnimations({subtree:true}).length > 0;",
            title.getTitle());
    assertTrue(animated);
}
```

The `IT` suffix lets Maven Failsafe select the class. `@BrowserTest` integrates
the method with TestBench's browser execution, while `waitForFirst()` waits for
the custom element instead of relying on a fixed sleep.

The class uses `@Execution(ExecutionMode.SAME_THREAD)`. Keep that annotation
when a test class depends on one browser session or other state that must not be
accessed concurrently.

## 6. Let Maven own the complete browser lifecycle

The `integration-tests` profile connects the server and test runner to Maven's
integration-test lifecycle:

```text
process-test-classes
  Copy the test-only host classes into the runtime classpath
pre-integration-test
  Start Jetty on port 8080
integration-test
  Run *IT classes with Failsafe and TestBench
post-integration-test
  Stop Jetty through port 8081
verify
  Check the Failsafe result and fail the build when necessary
```

Jetty is configured to support this module's `jar` packaging. The Vaadin Maven
plugin prepares the frontend, including the TypeScript imported by the Java
component. No bookstore UI, backend, or external application server is needed.
Use WildFly for tests that cross into the main application's Java EE services;
use Jetty here because the custom component and its test view do not depend on
those services.

## Adapt the pattern to another component

For each custom component:

1. Add a `*Test` class for its Java-side contract.
2. Add one minimal test-only route that renders the component.
3. Add a TestBench element class when it improves readability.
4. Add a `*IT` class for rendering, client-side interaction, styling, or
   animation.
5. Run `mvn test` frequently and reserve `mvn verify
   -Pintegration-tests` for browser coverage.

Test outcomes rather than implementation details. For example, assert that a
button dispatches the expected event or that an animation is active; avoid
checking every generated DOM node or CSS declaration.

## Troubleshooting

**The integration test cannot open the route.** Confirm that the route is under
`src/test/java`, the class-copy execution ran, and port `8080` was free before
the build started.

**Chrome does not start.** Check that Chrome or Chromium is installed and that
Selenium can resolve a compatible driver. Review the Failsafe reports under
`bookstore-starter-flow-my-component/target/failsafe-reports`.

**A failed test leaves Jetty running.** Run the full `verify` lifecycle rather
than invoking the Failsafe integration-test goal directly. If a build was
forcibly terminated, stop the old process before retrying so ports `8080` and
`8081` are available.

**A visual check is flaky.** Wait for a meaningful component state, use a fixed
viewport, disable overlays, and compare only the smallest relevant element.
Animation tests should inspect animation state or wait for completion instead
of sleeping for an assumed duration.
