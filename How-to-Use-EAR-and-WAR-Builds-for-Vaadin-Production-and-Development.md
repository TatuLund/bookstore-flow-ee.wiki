# How to Use EAR and WAR Builds for Vaadin Production and Development

A Jakarta EE Vaadin application can use different deployment shapes for local
development and production without maintaining two applications. During
development, deploy the UI as a standalone WAR so edits have a short path to
the browser. For production, build an optimized UI WAR and place it together
with the backend JAR in an EAR.

The bookstore project demonstrates this split with
`bookstore-starter-flow-ui` and `bookstore-starter-flow-ear`. The UI module owns
Vaadin's development and production frontend configuration. The EAR module
does not build the frontend itself; it assembles the already-built production
WAR with its backend dependency.

## Understand the two artifacts

The UI module has `war` packaging. It contains the Vaadin views, CDI setup,
servlet resources, and frontend sources:

```xml
<artifactId>bookstore-starter-flow-ui</artifactId>
<packaging>war</packaging>
```

The EAR module has `ear` packaging and declares both application modules:

```xml
<dependency>
    <artifactId>bookstore-starter-flow-backend</artifactId>
    <type>jar</type>
</dependency>
<dependency>
    <artifactId>bookstore-starter-flow-ui</artifactId>
    <type>war</type>
</dependency>
```

The Maven EAR plugin records the UI as a web module and places shared JARs,
including the backend, under the configured `lib` directory. WildFly deploys
the EAR as one Jakarta EE application. The resulting web context is
`/bookstore-starter-flow-ui`.

The deployment choices are therefore:

| Workflow | Deployable | Backend location | Frontend mode |
| --- | --- | --- | --- |
| Development | UI WAR | Included in standalone WAR | Vaadin development mode |
| Production | EAR | JAR under the EAR's `lib/` directory | Optimized production bundle in UI WAR |

## Prepare the reactor dependencies

The root reactor includes the backend, UI, custom component, and integration
test modules. It does not include the EAR module. This means the EAR resolves
the backend JAR and UI WAR from the local Maven repository rather than building
them in the same reactor.

Before the first development run, install the reactor artifacts from the
project root:

```powershell
mvn clean install -DskipTests
```

Reinstall when a dependency outside the UI module changes, such as the custom
component. The development profile packages the backend into the WAR, so
backend changes also require rebuilding the WAR.

## Run the standalone WAR in development mode

The UI normally declares the backend with `provided` scope because the
production EAR supplies it as a separate module. A standalone development WAR
cannot rely on the EAR, so the `runWar` profile redeclares the backend with
`compile` scope:

```xml
<profile>
    <id>runWar</id>
    <dependencies>
        <dependency>
            <artifactId>bookstore-starter-flow-backend</artifactId>
            <scope>compile</scope>
        </dependency>
    </dependencies>
</profile>
```

The same profile configures the WildFly Maven plugin with frontend hot deploy:

```xml
<javaOpts>-Dvaadin.frontend.hotdeploy=true</javaOpts>
```

Start development mode from the project root:

```powershell
mvn clean wildfly:run -f bookstore-starter-flow-ui/pom.xml -PrunWar
```

Open:

```text
http://localhost:8080/bookstore-starter-flow-ui-1.1-SNAPSHOT/
```

The WildFly plugin provisions and runs a local server, then deploys the UI WAR.
The `vaadin-dev` dependency enables Vaadin development tooling. With
`vaadin.frontend.hotdeploy=true`, Vaadin uses the Vite development server for
frontend changes and browser live reload instead of serving only the
precompiled development bundle.

The base Vaadin Maven plugin execution runs `prepare-frontend`. This goal
synchronizes frontend dependencies and generated imports and updates Vaadin's
Vite configuration. It does not replace the production `build-frontend` step.

Stop the Maven process when development is finished; the provisioned WildFly
instance is a local development server, not a production installation.

## Build an optimized UI WAR

The UI's `production` profile controls production mode. It sets the Vaadin
build property, adds the production runtime, and runs `build-frontend` during
the Maven `compile` phase:

```xml
<profile>
    <id>production</id>
    <properties>
        <vaadin.productionMode>true</vaadin.productionMode>
    </properties>
    <dependencies>
        <dependency>
            <groupId>com.vaadin</groupId>
            <artifactId>flow-server-production-mode</artifactId>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>com.vaadin</groupId>
                <artifactId>vaadin-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>compile</phase>
                        <goals>
                            <goal>build-frontend</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</profile>
```

`build-frontend` discovers frontend dependencies, compiles TypeScript, and
creates the optimized Vite bundle consumed by the packaged WAR. Production mode
removes development behavior and optimizes the resources sent to the browser.

Build and install the production WAR and its reactor dependencies from the
project root:

```powershell
mvn clean install -Pproduction -DskipTests
```

Although the profile is declared only in the UI POM, Maven activates profiles
by ID across the selected reactor projects. The UI is therefore built in
production mode and installed as
`com.vaadin:bookstore-starter-flow-ui:1.1-SNAPSHOT`.

For a narrower rebuild after changing only the UI, use:

```powershell
mvn clean install -pl bookstore-starter-flow-ui -am -Pproduction -DskipTests
```

The `-am` option also builds the UI's reactor dependencies.

## Assemble the production EAR

After installing the production UI WAR, package the standalone EAR module:

```powershell
mvn clean package -f bookstore-starter-flow-ear/pom.xml
```

The EAR build resolves the installed backend JAR and production UI WAR, then
creates:

```text
bookstore-starter-flow-ear/target/bookstore-starter-flow-ear.ear
```

Deploy that EAR through the configured WildFly plugin for a local production
check:

```powershell
mvn wildfly:run -f bookstore-starter-flow-ear/pom.xml
```

Open:

```text
http://localhost:8080/bookstore-starter-flow-ui/
```

For a real production environment, deploy the generated EAR using the target
WildFly installation's normal deployment process rather than `wildfly:run`.
The Maven goal is useful for local verification because it provisions a fresh
server.

## Put the production profile on the correct build

The EAR POM has no `production` profile, and the EAR is not a root reactor
module. Consequently, this command does not rebuild the UI in production mode:

```powershell
mvn wildfly:run -f bookstore-starter-flow-ear/pom.xml -Pproduction
```

Maven currently warns that the requested profile does not exist. Even if the
EAR goal continues, it packages whichever UI WAR version is already installed
in the local repository. A previous development build could therefore be
assembled accidentally.

Keep the boundary explicit:

1. Run the UI or root build with `-Pproduction`.
2. Confirm that build succeeds and installs the WAR.
3. Package or run the EAR without `-Pproduction`.

For stronger build reproducibility, add the EAR to the root reactor or create a
separate production aggregator that includes dependencies in build order. That
allows one reactor invocation to build the production WAR and EAR without
relying on previously installed snapshots.

## Keep development tooling out of production

The current UI POM declares `vaadin-dev` directly because the WAR also supports
development mode. As currently configured, the production WAR still contains
`vaadin-dev`, `vaadin-dev-server`, Copilot, and related development libraries.
Vaadin recommends marking `vaadin-dev` optional when the same project produces
a production bundle:

```xml
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>vaadin-dev</artifactId>
    <optional>true</optional>
</dependency>
```

This prevents the Vite server and live-reload dependencies from being included
transitively in the production package. The production profile should retain
`flow-server-production-mode` and `build-frontend`.

Also avoid editing `vite.generated.ts`, generated frontend imports, or files
under `target`. Put deliberate Vite customizations in `vite.config.ts`; Vaadin
regenerates the other files during frontend preparation.

## Verify the artifacts

A practical release check is:

```powershell
mvn clean install -Pproduction
mvn clean package -f bookstore-starter-flow-ear/pom.xml
```

Then inspect the build results:

* the UI build must report execution of `vaadin:build-frontend`
* the UI WAR must contain its generated production frontend resources
* the EAR must contain the UI WAR and the backend JAR under `lib/`
* starting the EAR must not launch a Vite development server or Vaadin
  development tools
* the application must load at `/bookstore-starter-flow-ui/`

Do not infer production readiness from the `.ear` extension alone. The EAR
plugin assembles modules; only the UI's production profile creates the
production frontend bundle.

## Choose the workflow

Use the standalone WAR while editing the application:

```powershell
mvn clean wildfly:run -f bookstore-starter-flow-ui/pom.xml -PrunWar
```

Use the two-stage EAR workflow for production packaging:

```powershell
mvn clean install -Pproduction -DskipTests
mvn clean package -f bookstore-starter-flow-ear/pom.xml
```

This separation keeps local feedback fast while preserving the production
architecture: one optimized Vaadin web module and one backend module assembled
into a deployable Jakarta EE application.
