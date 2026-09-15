# How to Use Vaadin BrowserlessTest in a Java EE CDI Project

Vaadin BrowserlessTest tests Flow views as an in-memory component tree. It can
navigate to routes, locate components, trigger server-side component events,
and inspect component state without starting an application server or a real
browser.

This project combines BrowserlessTest with Weld JUnit so that views are created
by Vaadin CDI and receive their normal CDI dependencies. The examples below are
based on the `bookstore-starter-flow-ui` module.

## When to use BrowserlessTest

BrowserlessTest is useful for fast tests of server-side Vaadin behavior:

* route navigation and access checks
* CDI injection into views, layouts, presenters, and services
* form input, button clicks, dialogs, and notifications
* server-backed Grid and VirtualList contents
* validation and component state

It does not run a browser or execute client-side JavaScript. Keep browser-only
behavior, visual checks, and JavaScript integration in end-to-end tests.

## 1. Add the test dependencies

The parent POM in this project defines the versions and imports the
BrowserlessTest BOM:

```xml
<properties>
    <version.weld-junit>5.0.3.Final</version.weld-junit>
    <browserless-test.version>1.1.2</browserless-test.version>
    <version.junit-jupiter>6.0.3</version.junit-jupiter>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.junit</groupId>
            <artifactId>junit-bom</artifactId>
            <version>${version.junit-jupiter}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.vaadin</groupId>
            <artifactId>browserless-test-bom</artifactId>
            <version>${browserless-test.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

The UI module adds BrowserlessTest, Weld's JUnit 5 integration, and JUnit:

```xml
<dependency>
    <groupId>org.jboss.weld</groupId>
    <artifactId>weld-junit5</artifactId>
    <version>${version.weld-junit}</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>browserless-test-junit6</artifactId>
    <version>${browserless-test.version}</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

Use the BrowserlessTest artifact matching the JUnit generation used by the
project. This repository uses JUnit 6, hence `browserless-test-junit6`.

The application itself already uses `vaadin-cdi` and the Jakarta EE API:

```xml
<dependency>
    <groupId>jakarta.platform</groupId>
    <artifactId>jakarta.jakartaee-api</artifactId>
    <scope>provided</scope>
</dependency>
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>vaadin-cdi</artifactId>
</dependency>
```

In a deployed Java EE application, CDI discovery is enabled by a
`WEB-INF/beans.xml` file. The unit tests do not deploy that WAR; Weld JUnit
starts a small CDI container directly in the test JVM.

## 2. Create a CDI-aware base test

Put the common setup in an abstract test class. The project's implementation is
`bookstore-starter-flow-ui/src/test/java/com/vaadin/samples/AbstractViewTest.java`.
Its essential structure is:

```java
@EnableAutoWeld
@SetBeanDiscoveryMode(BeanDiscoveryMode.ALL)
@AddPackages(CdiInstantiator.class)
@ActivateScopes(SessionScoped.class)
@AddBeanClasses({
        MainLayout.class,
        LoginView.class,
        SampleCrudViewImpl.class,
        AdminView.class,
        BasicAccessControl.class,
        CurrentUser.class,
        MockDataService.class,
        ProductDataProvider.class,
        SampleCrudPresenter.class
        // Add every application bean needed by the tested view graph.
})
@AddExtensions({ BeanManagerProvider.class, VaadinExtension.class })
@ViewPackages(classes = {})
public abstract class AbstractViewTest extends BrowserlessTest {

    @Produces
    @ApplicationScoped
    private final CdiVaadinServlet vaadinServlet = new CdiVaadinServlet();

    @BeforeEach
    @Override
    protected void initVaadinEnvironment() {
        scanTesters();
        MockVaadin.setup(MockedUI::new, vaadinServlet, lookupServices());

        RouteConfiguration.forApplicationScope()
                .setAnnotatedRoute(LoginView.class);
        RouteConfiguration.forApplicationScope()
                .setAnnotatedRoute(SampleCrudViewImpl.class);
        RouteConfiguration.forApplicationScope()
                .setRoute(AdminView.VIEW_NAME, AdminView.class,
                        MainLayout.class);
    }
}
```

### What each part does

`@EnableAutoWeld` starts and stops Weld around each test class. It gives the
test a real CDI `BeanManager` without deploying to WildFly.

`@SetBeanDiscoveryMode(BeanDiscoveryMode.ALL)` controls discovery inside the
synthetic bean archive created by Weld JUnit. It does not apply the deployed
WAR's `WEB-INF/beans.xml` or automatically turn every application dependency on
the test classpath into a bean. `ALL` allows classes in that test archive to be
discovered even when they have no bean-defining annotation; Weld 5 otherwise
defaults to `ANNOTATED`.

There is one subtle qualification: `@EnableAutoWeld` scans the test class's
Java package and its subpackages on the runtime classpath. That scan is not
limited to files compiled from `src/test`; application classes under the same
package tree can also be discovered. In this project, the tests and application
both live below `com.vaadin.samples`, so some application beans are candidates
for automatic discovery. Application classes outside that package tree are not
included merely because discovery mode is `ALL`.

`@AddBeanClasses` explicitly adds the listed classes to the synthetic test
archive. The bookstore base class uses it to make the application bean graph
intentional and visible instead of relying only on package scanning. Include
the view, its layout, concrete injected implementations, event listeners,
producers, and transitive CDI dependencies. This also becomes necessary for
required classes outside the automatically scanned package tree. Listing the
shared graph once keeps concrete tests small.

The annotation accepts `Class<?>` values, so Java lets you list an interface,
but an interface is not a CDI managed bean class and Weld cannot instantiate it.
For an injection point such as `AccessControl`, register an actual bean class
such as `BasicAccessControl.class`, not `AccessControl.class`.

`@AddPackages(CdiInstantiator.class)` adds Vaadin CDI infrastructure classes to
the Weld test archive.

`@AddExtensions` installs Vaadin's CDI extension and its BeanManager bridge.
These allow Vaadin to resolve navigation targets and other managed objects
through CDI.

`@ActivateScopes(SessionScoped.class)` activates the CDI session context. This
is required here because authentication state (`CurrentUser` and
`BasicAccessControl`) is session scoped.

The `CdiVaadinServlet` producer gives CDI and BrowserlessTest the same servlet
instance. Passing that servlet to `MockVaadin.setup` makes the mocked Vaadin
service use `CdiInstantiator`, so view construction follows the same CDI path as
the deployed application.

`@ViewPackages(classes = {})` prevents BrowserlessTest's normal view package
setup from owning route discovery. The base class instead registers the routes
needed by these tests after the CDI-aware MockVaadin environment exists.

### Why `initVaadinEnvironment()` is overridden

BrowserlessTest has its own setup hook, but CDI must already be running before
the Vaadin environment is created. The override deliberately repeats
`@BeforeEach`, causing JUnit to register the hook at the concrete test level,
after Weld JUnit has started the container.

The method performs three operations:

1. `scanTesters()` discovers BrowserlessTest component tester implementations.
2. `MockVaadin.setup(...)` creates an in-memory UI, servlet, session, and Vaadin
   service using CDI.
3. `RouteConfiguration` registers the application's navigation targets.

If a new test calls `navigate(NewView.class)`, add `NewView` and its CDI
dependencies to `@AddBeanClasses`, then register its route in this method.

### Replace an application bean in a test

Explicit registration also makes it possible to provide a test-specific
implementation of an application interface. Use CDI alternative selection for
the replacement; simply adding two ordinary implementations with the same bean
types and qualifiers makes the injection point ambiguous.

For example, define a concrete test bean:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Alternative;

@Alternative
@ApplicationScoped
public class TestAccessControl implements AccessControl {
    // Deterministic behavior needed by the test.
}
```

Then add and enable that concrete class in the test archive:

```java
import org.jboss.weld.junit5.auto.AddBeanClasses;
import org.jboss.weld.junit5.auto.EnableAlternatives;

@AddBeanClasses(TestAccessControl.class)
@EnableAlternatives(TestAccessControl.class)
class RestrictedViewTest extends AbstractViewTest {
    // ...
}
```

`@EnableAlternatives` is the Weld JUnit 5 annotation that enables the
alternative in this test container. `@AddBeanClasses` ensures the concrete test
implementation belongs to the synthetic archive. An enabled alternative is
selected over an ordinary application bean such as `BasicAccessControl`.

No `@Priority` is needed when one enabled test alternative competes with an
ordinary application bean. Alternative priority is useful when CDI must choose
between multiple enabled alternatives. Prefer enabling only one replacement
for a bean type in a focused test. Qualifiers are another good option when the
application contract already uses them.

## 3. Add reusable application actions

The base class can expose actions shared by tests. This project logs in through
the real login view instead of bypassing authentication:

```java
protected void login(String username, String password) {
    navigate(LoginView.class);
    var language = find(Select.class).id("language");
    test(language).selectItem("en_GB");
    test(find(LoginForm.class).single()).login(username, password);
}
```

This demonstrates the three core BrowserlessTest operations:

* `navigate(View.class)` performs Flow navigation and returns the view instance.
* `find(Component.class)` queries the server-side component tree.
* `test(component)` returns a component-specific tester that performs realistic
  user actions or exposes otherwise client-maintained state.

## 4. Write a view test

Concrete tests extend the base class and navigate in `@BeforeEach`:

```java
class AdminViewTest extends AbstractViewTest {

    private AdminView adminView;

    @BeforeEach
    void setup() {
        login("admin", "admin");
        adminView = navigate(AdminView.class);
    }

    @Test
    void shouldNavigateToAdminView() {
        assertNotNull(adminView);
    }
}
```

Every test receives a fresh BrowserlessTest Vaadin environment. Keep mutable
state local to a test or reset it explicitly when a mock service has a wider
scope.

## 5. Find components precisely

The finder searches the server-side component tree. Prefer stable component IDs
for interactive controls:

```java
var filter = find(TextField.class).id("filter");
var grid = find(Grid.class).single();
var notification = find(Notification.class).last();
```

Other patterns used by this project include matching visible button text and
limiting a query to a component subtree:

```java
var add = find(Button.class).withText("Add new category").single();
var name = find(TextField.class).from(categoryEditor).single();
```

Cardinality methods such as `single()` are assertions as well as lookups: the
test fails when the component count does not match the expectation. Use
`first()` or `last()` only when ordering is part of the UI behavior.

## 6. Interact through component testers

Use `test(component)` for user-like interaction. Calling a component's Java API
directly may skip events or state transitions that a real interaction would
cause.

```java
test(find(Button.class).id("new-product")).click();
test(find(TextField.class).id("product-name")).setValue("New Product");
test(find(Select.class).id("availability")).selectItem("Coming");
test(find(MultiSelectComboBox.class).id("category"))
        .selectItem("Children's books", "Best sellers");
test(find(ConfirmDialog.class).single()).confirm();
```

The tester is also the right place to inspect data-driven components:

```java
var grid = find(Grid.class).single();

assertEquals("New Product", test(grid).getCellText(0, 0));
assertEquals("Coming", test(grid).getLitRendererPropertyValue(
        0, 2, "availability", String.class));

test(grid).select(0);
```

BrowserlessTest includes testers for common Vaadin components. Calling
`scanTesters()` in the base setup makes those tester implementations available.

## 7. Assert resulting server-side state

After an interaction, assert the result visible in the component tree or the
view model:

```java
test(find(Button.class).id("save-button")).click();

assertEquals("\"New Product\" created",
        test(find(Notification.class).last()).getText());
assertFalse(find(Dialog.class).single().isOpened());
```

The bookstore tests cover several useful patterns:

* filter a Grid and compare its row count
* inspect Grid cell and LitRenderer property values
* select a Grid row to open an editor
* confirm a `ConfirmDialog`
* inspect a `Notification` through its tester
* verify `isInvalid()`, `isEnabled()`, `isOpened()`, and CSS class names
* inspect a `VirtualList` with `size()` and `getItemComponent(index)`

For example, the Admin view test adds and removes a category entirely in
memory:

```java
@Test
void addAndRemoveCategory() {
    var categories = find(VirtualList.class).single();
    var originalSize = test(categories).size();

    test(find(Button.class).withText("Add new category").single()).click();

    assertEquals(originalSize + 1, test(categories).size());
    var editor = test(categories).getItemComponent(originalSize);
    var name = find(TextField.class).from(editor).single();
    var delete = find(Button.class).from(editor).single();

    test(name).setValue("New category");
    assertEquals("Category saved.",
            test(find(Notification.class).last()).getText());
    assertTrue(delete.isEnabled());

    test(delete).click();
    assertEquals(originalSize, test(categories).size());
}
```

## 8. Run the tests

From the project root, run all unit tests needed by the UI module:

```powershell
mvn -pl bookstore-starter-flow-ui -am test
```

To run one UI test while still building required reactor modules:

```powershell
mvn -pl bookstore-starter-flow-ui -am `
    -Dtest=AdminViewTest `
    -Dsurefire.failIfNoSpecifiedTests=false test
```

These are unit tests: WildFly, Node.js, and a browser do not need to be started.

## Troubleshooting

### The view cannot be navigated to

Register the view with `RouteConfiguration` after `MockVaadin.setup`. For an
annotated route use `setAnnotatedRoute`. For a programmatic route, supply the
path, view, and layout explicitly.

### CDI reports an unsatisfied dependency

Add the missing bean, producer, or package to the Weld test archive. Follow the
injection graph from the view through its layout, presenter, listeners, and
services. In this project that normally means extending `@AddBeanClasses` with
the concrete implementation, not only its interface.

### CDI reports an ambiguous dependency

Check whether both the application implementation and a test implementation
are ordinary enabled beans with the same types and qualifiers. Mark the test
implementation `@Alternative` and enable it with `@EnableAlternatives`, or use
qualifiers to make the intended bean explicit.

### A session-scoped bean is unavailable

Activate its context with `@ActivateScopes(SessionScoped.class)`. Add other
scopes only when the tested application graph requires them.

### Vaadin creates the view without CDI injection

Check that the setup uses `CdiVaadinServlet`, includes `VaadinExtension` and
`BeanManagerProvider`, and runs only after Weld has started. Do not call the
default BrowserlessTest environment setup first and replace it later.

### A component interaction has no expected effect

Use the component tester API, for example `test(button).click()` or
`test(field).setValue(...)`, rather than invoking low-level listeners or
mutating internals. BrowserlessTest models server-side Vaadin behavior, but it
cannot execute logic that exists only in browser JavaScript.

## Recommended project structure

Keep one CDI-aware base class under `src/test/java`, then organize concrete
tests beside the packages of their views:

```text
src/test/java/
└── com/vaadin/samples/
    ├── AbstractViewTest.java
    ├── AdminViewTest.java
    ├── about/AboutViewTest.java
    ├── authentication/LoginViewTest.java
    └── crud/SampleCrudViewTest.java
```

This keeps the Weld and MockVaadin wiring in one place while each test reads as
a short description of user behavior. When the application gains a route or a
CDI dependency, update the shared archive and route registration first, then
write the concrete test with `navigate`, `find`, and component testers.