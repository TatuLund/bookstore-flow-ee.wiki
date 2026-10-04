# How to Use CDI Scopes and Events with Vaadin

Vaadin applications have lifecycles that plain Jakarta CDI does not model
directly. A browser session can contain multiple Vaadin UIs, navigation creates
and destroys route chains, and a Vaadin service lives as long as its servlet.
The Vaadin CDI integration adds scopes and events for those boundaries.

The `bookstore-starter-flow-ui` module demonstrates how to combine standard CDI
with Vaadin-specific scopes. It stores authentication in the HTTP session,
caches view data in the Vaadin session, creates views for a route lifecycle,
registers service-wide providers, and observes Vaadin lifecycle events without
manual listener registration.

## Add the CDI integration

The UI module is a WAR deployed to WildFly. It uses the Jakarta EE API supplied
by the server and adds Vaadin CDI:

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

Its `WEB-INF/beans.xml` uses annotated bean discovery. A class must therefore
have a bean-defining annotation or a stereotype such as `@CdiComponent` to be
discovered.

## Choose the narrowest useful scope

The module uses these scopes:

| Scope | Lifetime | Example |
| --- | --- | --- |
| `@ApplicationScoped` | CDI application | `LoggerProducer` |
| `@SessionScoped` | HTTP session | `CurrentUser`, `BasicAccessControl` |
| `@VaadinServiceScoped` | Vaadin servlet/service | I18N and system-message providers |
| `@VaadinSessionScoped` | One `VaadinSession` | `ProductDataProvider` |
| `@RouteScoped` | Active route owner | Login, inventory, and admin views |
| `@Dependent` | Owning bean or injection point | Presenters, layouts, and observers |

Use the shortest lifetime that safely contains the state. This limits stale
state and avoids accidentally sharing UI-specific objects between users, tabs,
or routes.

## Store login state in the HTTP session

`CurrentUser` and `BasicAccessControl` use Jakarta CDI's `@SessionScoped`.
Authentication should survive navigation and remain available to all Vaadin
objects backed by the same HTTP session:

```java
@SessionScoped
public class CurrentUser implements Serializable {
    private String username;

    public String get() {
        return username == null ? "" : username;
    }
}
```

`BasicAccessControl` injects this state and invalidates the underlying servlet
session on sign-out. Because CDI session scope is passivation capable, its beans
must be serializable, and their state and dependencies must be safe to store in
the session.

Do not use session scope for a component instance. A component belongs to one
UI and cannot safely be shared across browser tabs.

## Cache data in the Vaadin session

`ProductDataProvider` uses `@VaadinSessionScoped`:

```java
@VaadinSessionScoped
@CdiComponent
public class ProductDataProvider extends ListDataProvider<Product> {
    // Loaded products and filter state
}
```

One instance serves the views in a `VaadinSession`. This is a good fit for the
module's short-lived product cache: it survives route changes but is not shared
application-wide.

A Vaadin session usually corresponds to a user session for one Vaadin service,
but it is a more precise boundary than the servlet's HTTP session. Use it for
state that belongs to Vaadin rather than to the whole web application.

Vaadin-scoped instances are stored in the session. Keep them serializable when
the deployment persists or replicates sessions. The example also supplies a
no-argument constructor because its proxied/inherited data-provider state needs
one during CDI construction.

## Scope components to navigation

The login and inventory views are `@RouteScoped` components:

```java
@Route(value = "inventory", layout = MainLayout.class)
@RouteScoped
@CdiComponent
public class SampleCrudViewImpl extends HorizontalLayout {
    // View state
}
```

`@RouteScoped` keeps a component while its owner remains in the active route
chain and destroys it after navigation leaves that owner. If no owner is
specified, a route component owns its own scope. This makes route scope the
natural home for form state, selected records, and other state that should end
when the user leaves a view.

Vaadin provides two route-scope variants:

* `@RouteScoped` is a pseudo-scope intended for components. Injection yields the
  actual component instance, which is important for Vaadin's component tree.
* `@NormalRouteScoped` is a normal, client-proxied scope for non-component
  services associated with a route.

The module uses `@CdiComponent` on route-scoped components because
`@RouteScoped` is a pseudo-scope and is not by itself a bean-defining
annotation in an annotated bean archive.

### Share a scope with a route owner

`AdminView` is registered dynamically under `MainLayout` and declares that
layout as its owner:

```java
@RouteScoped
@RouteScopeOwner(MainLayout.class)
@CdiComponent
public class AdminView extends VerticalLayout {
}
```

An owner is useful when several child targets or route-scoped collaborators
must live while the same parent layout remains active. Put the same
`@RouteScopeOwner` qualifier on a non-component bean and its injection points
when sharing such a bean. Leaving the owner's route chain destroys the owned
scope.

The UI-scoped alternatives, `@UIScoped` and `@NormalUIScoped`, live for one
Vaadin `UI`, normally one browser tab. This module does not use them because its
state is either route-specific or should survive navigation across the whole
Vaadin session.

## Register service-wide Vaadin providers

`CustomI18NProvider` and `CustomSystemMessagesProvider` live for the
`VaadinService`, whose lifetime matches the Vaadin servlet:

```java
@VaadinServiceEnabled
@VaadinServiceScoped
public class CustomI18NProvider implements I18NProvider {
}
```

`@VaadinServiceEnabled` tells Vaadin to select the CDI bean as an implementation
of a service interface. Vaadin recognizes service beans such as
`I18NProvider`, `SystemMessagesProvider`, `ErrorHandler`, and `Executor` this
way. `@VaadinServiceScoped` is suitable because these providers are shared by
all sessions served by that servlet and contain no user-specific state.

## Observe Vaadin events through CDI

The Vaadin CDI add-on publishes lifecycle events to CDI. An observer needs only
an `@Observes` parameter; there is no listener registration file or callback
wiring.

The module observes `BeforeEnterEvent` to protect every navigation:

```java
private void authorize(@Observes BeforeEnterEvent event) {
    if (!accessControl.isUserSignedIn()
            && event.getNavigationTarget() != LoginView.class) {
        event.rerouteTo(LoginView.class);
    }
}
```

Because the event is fired before entering a target, the observer can reroute
unauthenticated users before the requested view is shown.

It also observes `ServiceInitEvent` once during Vaadin service startup:

```java
private void initialize(@Observes ServiceInitEvent event) {
    event.addRequestHandler((session, request, response) -> {
        // Synchronize the locale cookie.
        return false;
    });
}
```

Service initialization is the right time to install request handlers,
bootstrap listeners, dependency filters, or session/UI initialization
listeners. Keep the observer itself small and register the longer-lived
behavior on the event's service.

Vaadin CDI also publishes `BeforeLeaveEvent`, `AfterNavigationEvent`,
`PollEvent`, `UIInitEvent`, `SessionInitEvent`, `SessionDestroyEvent`, and
`ServiceDestroyEvent`. Observe only the events needed by the application. An
unqualified observer receives matching events from all UIs and sessions, so
its dependencies and side effects must respect that reach.

## Do not confuse callbacks with CDI observers

The module also implements interfaces such as `AfterNavigationObserver`,
`BeforeLeaveObserver`, and `LocaleChangeObserver`. For example, the inventory
view loads data in `afterNavigation()` and can postpone navigation in
`beforeLeave()` while the user confirms discarding edits.

These are Vaadin component lifecycle callbacks, not CDI event observers. Use a
callback interface when behavior belongs to one component instance. Use
`@Observes` when a CDI bean should react without being registered on a
component, such as the global authorization check.

## Keep scope boundaries visible through injection

Constructor injection makes a view's lifetime dependencies clear:

```java
@Inject
public SampleCrudViewImpl(ProductDataProvider dataProvider,
        SampleCrudPresenter presenter) {
    this.dataProvider = dataProvider;
    this.presenter = presenter;
}
```

Here a route-scoped view receives a longer-lived Vaadin-session data provider
and a dependent presenter. The presenter is created for the view and destroyed
with it. Injecting a shorter-lived pseudo-scoped component into a longer-lived
bean should be avoided: the direct reference can outlive the component's
active context.

The application-wide `LoggerProducer` shows another CDI pattern. Its producer
uses `InjectionPoint` to create a logger named for each consuming bean, while
the producer itself has no UI or session state.

## Test CDI and Vaadin together

The UI tests use Weld JUnit and Vaadin Browserless Test. Their shared base class:

* starts an automatic Weld container
* activates Jakarta `@SessionScoped`
* installs Vaadin's `VaadinExtension`
* creates a `CdiVaadinServlet`
* starts the mocked Vaadin environment with a CDI-aware instantiator
* registers the route components explicitly

The essential setup is:

```java
@EnableAutoWeld
@ActivateScopes(SessionScoped.class)
@AddExtensions({ BeanManagerProvider.class, VaadinExtension.class })
abstract class AbstractViewTest extends BrowserlessTest {
}
```

The real test base also lists the application's beans and routes. That matters
because CDI bean discovery and Vaadin route registration are separate steps.
A bean can be injectable without being registered as a navigation target.

Run the UI tests from the project root with:

```powershell
mvn test -pl bookstore-starter-flow-ui -am
```

Tests navigate through CDI-created login, inventory, and admin views. This
checks more than construction: it exercises session-backed login, route-scoped
view creation, injected service providers, navigation callbacks, and the
global `BeforeEnterEvent` observer in one lightweight environment.

## Scope selection checklist

Before assigning a scope, ask who owns the state:

1. Is it shared by the entire deployment? Use `@ApplicationScoped`.
2. Does it belong to the whole HTTP session? Use `@SessionScoped`.
3. Does it belong to one Vaadin servlet or service? Use
   `@VaadinServiceScoped`.
4. Should all UIs in one Vaadin session share it? Use
   `@VaadinSessionScoped`.
5. Should it live for one browser tab? Use `@UIScoped` for a component or
   `@NormalUIScoped` for a service.
6. Should it disappear when its route owner leaves the route chain? Use
   `@RouteScoped` for a component or `@NormalRouteScoped` for a service.
7. Should it live exactly as long as its consumer? Use `@Dependent`.

Then decide how lifecycle behavior should run. Put local behavior on the
component's observer interface; use a CDI `@Observes` method for cross-cutting
Vaadin events. This keeps both state and behavior attached to the smallest
correct lifecycle.
