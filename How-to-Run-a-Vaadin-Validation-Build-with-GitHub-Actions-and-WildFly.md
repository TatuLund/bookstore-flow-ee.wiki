# How to Run a Vaadin Validation Build with GitHub Actions and WildFly

A useful validation build tests the application in the same kind of container
used at runtime, through a real browser, while still guaranteeing cleanup when
a test fails. In this project, GitHub Actions prepares a Windows runner and
Chrome, Maven assembles a test WAR, the WildFly Maven plugin provisions and
controls the server, and Vaadin TestBench drives the browser.

The working pieces are `.github/workflows/validation.yaml` and the
`bookstore-starter-flow-it` module. The workflow orchestrates CI; the Maven
integration-test lifecycle owns server startup, deployment, browser tests,
undeployment, and shutdown.

## Understand the validation path

The validation build has two layers:

```text
GitHub Actions
  Check out sources
  Install JDK 25 and stable Chrome
  Restore Maven and frontend caches
  Build and install reactor artifacts without tests
  Run Maven verify with the integration-tests profile
  Upload screenshots and publish XML test reports

Maven integration-test lifecycle
  Assemble the application-under-test WAR
  Provision and start WildFly
  Deploy the WAR
  Run TestBench tests in headless Chrome
  Undeploy the WAR
  Shut down WildFly
  Verify Failsafe results
```

Keeping the WildFly lifecycle in Maven is important. The same test command can
run locally and in CI, and GitHub Actions does not need shell-specific server
management scripts.

## Assemble a dedicated test WAR

The IT module uses `war` packaging. It overlays the application UI WAR and adds
the backend JAR at runtime:

```xml
<dependency>
    <artifactId>bookstore-starter-flow-ui</artifactId>
    <type>war</type>
    <scope>runtime</scope>
</dependency>
<dependency>
    <artifactId>bookstore-starter-flow-backend</artifactId>
    <scope>runtime</scope>
</dependency>
```

This produces a deployable copy of the application specifically for browser
testing. The module also depends on Vaadin TestBench and Deque axe-core for
browser automation and accessibility checks.

The custom component module publishes a test JAR. The IT module consumes it so
page-object helpers such as `BookstoreTitleElement` can be reused:

```xml
<dependency>
    <artifactId>bookstore-starter-flow-my-component</artifactId>
    <type>test-jar</type>
    <classifier>tests</classifier>
    <scope>test</scope>
</dependency>
```

This reuse is convenient, but it creates a test API between modules. Treat
shared TestBench element classes as maintained test infrastructure.

## Bind WildFly and Failsafe to Maven

The `integration-tests` profile binds four WildFly operations to the standard
integration-test lifecycle:

```text
pre-integration-test
  wildfly:start
  wildfly:deploy
integration-test
  failsafe:integration-test
post-integration-test
  wildfly:undeploy
  wildfly:shutdown
verify
  failsafe:verify
```

The WildFly plugin provisions the configured WildFly release under
`bookstore-starter-flow-it/target/server`; no separate local installation is
required. It deploys the assembled test WAR with the runtime name `ROOT.war`.
The application is therefore hosted at WildFly's root context.

Always invoke `verify`, not only `integration-test`. Failsafe postpones the
final build failure until `verify`, allowing `post-integration-test` to
undeploy the application and stop WildFly even when tests fail.

## Run the validation locally

Local prerequisites are:

* JDK 25, matching the project compiler configuration
* Maven
* Chrome or Chromium
* ports `8080` and `9990` available for WildFly HTTP and management
* a Vaadin TestBench license or suitable offline key

From the project root, run the IT module and its reactor dependencies:

```powershell
mvn clean verify -pl bookstore-starter-flow-it -am -Pintegration-tests
```

The `-pl` option selects the IT module, while `-am` builds the UI, backend, and
custom component artifacts it needs. `clean` prevents frontend output from a
previous production or development build from leaking into the test WAR. This
is the focused local command.

The GitHub workflow uses a broader command:

```powershell
mvn --batch-mode verify -Pintegration-tests
```

Because it runs at the reactor root, this also executes the backend, component,
and UI unit tests. Use the full-reactor form when validation should cover every
module; use the focused form when iterating only on browser tests.

## Configure the GitHub Actions runner

The current workflow runs on every push with `windows-latest`. This is a
deliberate choice for visual-test compatibility when developers create and
review the reference screenshots on Windows. Font rendering and other native
rendering details can differ between operating systems, so using Windows both
locally and in CI reduces false screenshot differences. A Linux runner is an
equally valid choice when local development and baseline generation also use
Linux; the important rule is to keep the screenshot environments aligned.

The workflow environment provides the TestBench offline key from an Actions
secret:

```yaml
env:
  VAADIN_OFFLINE_KEY: ${{ secrets.SERVER_KEY }}
```

Create `SERVER_KEY` as a repository or organization secret. Never put the key
in the workflow file, Maven command, logs, or uploaded artifacts. Pull requests
from forks do not receive repository secrets, so add a deliberate policy before
enabling this licensed test job for untrusted PR code.

The setup steps install Temurin JDK 25 and stable Chrome:

```yaml
- uses: actions/setup-java@v5
  with:
    java-version: '25'
    distribution: temurin
- uses: browser-actions/setup-chrome@latest
  with:
    chrome-version: stable
```

`ChromeDriver` is created by the test base class. Current Selenium can resolve a
compatible driver through Selenium Manager. If stable Chrome updates cause a
browser/driver mismatch, pin a known version or update Selenium rather than
adding an unrelated retry.

The workflow grants `checks: write` so the test-results action can create a
GitHub check. It also grants `pull-requests: write`, although the workflow
currently triggers only on `push`.

## Cache dependencies without caching build results

The workflow caches the Maven repository using all POM files in the key. It
also caches `node_modules` for the UI and custom component, keyed by package,
lock, workspace, and pnpm configuration files.

Caches are performance aids, not build inputs. Keep generated WARs, Failsafe
reports, WildFly installations, and frontend output under `target` out of the
cache. Maven and Vaadin should regenerate those outputs for every validation
build.

The workflow first installs reactor artifacts without tests:

```powershell
mvn --batch-mode --update-snapshots install -DskipTests
```

It then runs the full verification command. The first step primes the local
repository and completes frontend/build preparation; the second step performs
the actual tests. A smaller workflow can use one `verify` invocation if this
separation provides no measurable benefit, but preserve `verify` as the final
lifecycle phase.

## Drive Chrome with TestBench

`AbstractViewTest` implements `DriverSupplier` and creates headless Chrome:

```java
@Override
public WebDriver createDriver() {
    var options = new ChromeOptions();
    options.addArguments("--headless=new", "--disable-gpu");
    return new ChromeDriver(options);
}
```

Before every test, it sets a `1280 x 800` viewport, waits for Vaadin, hides
Vaadin development overlays, and configures screenshot comparison with a 5
percent tolerance and three retries. Every IT class uses
`@Execution(ExecutionMode.SAME_THREAD)` to avoid concurrent browser state.

The suite currently contains nine tests:

* three login, authorization, and theme checks
* five CRUD, accessibility, and responsive visual checks
* one About view and custom-component check

The CRUD suite uses axe-core to fail on accessibility violations. Its visual
test compares large and small viewports against versioned PNG files under
`reference-screenshots`.

## Keep the deployment URL consistent

The POM deploys the application as `ROOT.war`, so its context path is `/`. A
stable base URL for this configuration is:

```text
http://localhost:8080/
```

The current `AbstractViewTest` instead appends the literal
`bookstore-starter-flow-ui-1.1-SNAPSHOT/`. Because the application is actually
at the root context, Vaadin treats that segment as a route; the global login
check then reroutes unauthenticated tests to the login view. The tests pass, but
the URL is coupled to a project version and does not represent the deployment
context.

Prefer one explicit base URL derived from test properties:

```java
String baseUrl = System.getProperty("test.base.url",
        "http://localhost:8080/");
```

Then append only the route under test. This keeps local, CI, root-context, and
remote-grid execution configurable without changing Java source.

## Publish every test report

Surefire writes unit-test XML under `target/surefire-reports`. Failsafe writes
browser-test XML under `bookstore-starter-flow-it/target/failsafe-reports`.
The current workflow publishes other modules' reports but omits the IT module's
Failsafe reports.

Include the missing path in the test-results action:

```yaml
- name: Publish Test Results
  if: always()
  uses: EnricoMi/publish-unit-test-result-action/windows@v2
  with:
    files: |
      bookstore-starter-flow-backend/target/surefire-reports/*.xml
      bookstore-starter-flow-my-component/target/surefire-reports/*.xml
      bookstore-starter-flow-my-component/target/failsafe-reports/TEST-*.xml
      bookstore-starter-flow-ui/target/surefire-reports/*.xml
      bookstore-starter-flow-it/target/failsafe-reports/TEST-*.xml
```

Using `if: always()` ensures report publication still runs after a test failure.
The Maven step itself remains the source of the job's success or failure; the
publisher makes those results visible as a GitHub check.

The UI module currently has no integration-test suite, so a UI Failsafe glob is
not needed unless such tests are added later.

## Preserve browser failure evidence

`ScreenshotOnFailureExtension` captures the browser when a test fails. The
workflow uploads the IT module's `error-screenshots` directory with
`if: always()`:

```yaml
- name: Upload error screenshots
  if: always()
  uses: actions/upload-artifact@v7
  with:
    name: error-screenshots
    path: bookstore-starter-flow-it/error-screenshots
```

The directory can contain the actual PNG, an HTML comparison page, and visual
comparison output. Keep approved baselines under `reference-screenshots` in
version control. Do not replace a baseline until the UI change has been
reviewed; otherwise a genuine regression becomes the new expected result.

For deeper server failures, inspect:

```text
bookstore-starter-flow-it/target/server/standalone/log/server.log
```

Consider uploading that log only on failure. Review it first for secrets or
sensitive request data.

## Add another browser test

Name integration tests `*IT` so Failsafe discovers them, extend the common base,
and use `@BrowserTest`:

```java
@Execution(ExecutionMode.SAME_THREAD)
class OrdersViewIT extends AbstractViewTest {
    @BrowserTest
    void userCanOpenOrders() {
        // Interact through TestBench and assert the visible outcome.
    }
}
```

Use TestBench element classes for repeated selectors and actions. Prefer
condition-based waits such as `waitForFirst()` and `waitUntil()` over sleeps.
Add visual assertions only when layout itself is the contract; semantic DOM or
component assertions are usually more stable.

Run one class while iterating:

```powershell
mvn clean verify -pl bookstore-starter-flow-it -am -Pintegration-tests `
  -Dit.test=SampleCrudViewIT
```

Even for one class, retain the complete `verify` lifecycle so WildFly cleanup
and Failsafe verification still run.

## Harden the workflow

Before treating this as a required branch check:

1. Add the IT Failsafe XML path to the publishing action.
2. Replace the hard-coded application version in the test URL with
   `test.base.url` or the root URL.
3. Add `pull_request` only after deciding how licensed tests run without secrets
   for forked contributions.
4. Add a job timeout so a stalled browser or server cannot consume a runner
   indefinitely.
5. Upload WildFly logs on failure and keep screenshot artifacts for a defined
   retention period.
6. Pin third-party action revisions according to the repository's supply-chain
   policy; commit SHAs provide stronger immutability than moving tags.

The EAR production package is outside the root reactor and is not validated by
this workflow. Add a separate production-build job if the EAR is a release
artifact; browser validation of the IT WAR and packaging validation of the EAR
answer different questions.

## Troubleshoot failures

**WildFly does not start.** Check that ports `8080` and `9990` are free, then
inspect `target/server/standalone/log/server.log`.

**Chrome does not start.** Verify the installed browser and driver versions.
On CI, inspect the Chrome setup step and Selenium Manager messages.

**The browser receives 404.** Confirm the runtime deployment name and base URL.
`ROOT.war` means `/`, not a versioned WAR context.

**A screenshot differs only on CI.** Use the same viewport, fonts, browser
version, and operating system as the baseline environment. Review the generated
HTML diff before changing the 5 percent tolerance.

**The job fails but GitHub shows no browser-test details.** Verify that
`bookstore-starter-flow-it/target/failsafe-reports/TEST-*.xml` is included in
the publisher configuration and that the step uses `if: always()`.

With these boundaries in place, GitHub Actions remains a thin orchestrator:
Maven owns the repeatable validation lifecycle, WildFly hosts the real Jakarta
EE application, and TestBench verifies user-visible behavior in Chrome.
