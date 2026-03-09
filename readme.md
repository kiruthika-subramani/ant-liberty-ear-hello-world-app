# Minimal Liberty EAR (Ant + Ivy)

This project builds a JSP-only WAR, packages it into an EAR, and runs it on IBM WebSphere Liberty.

## Prerequisites

- Java 21+ (`java -version`)
- Apache Ant 1.10+
- Open Liberty runtime (`wlp`), or WebSphere Liberty with the `server` command available

## Project layout

- `web/` JSP + `WEB-INF/web.xml`
- `ear/META-INF/application.xml`
- `liberty/server.xml`
- `build/` Ant + Ivy config

## Build and deploy locally

1. Create a Liberty server (one time):

```bash
server create defaultServer
```

2. Copy project server config:

```bash
cp liberty/server.xml "$WLP_USER_DIR/servers/defaultServer/server.xml"
```

If `WLP_USER_DIR` is not set, it is usually `<wlp-install>/usr`.

3. Build and deploy EAR:

```bash
ant -f build/build.xml -Dserver.apps.dir="$WLP_USER_DIR/servers/defaultServer/apps" deploy
```

4. Start Liberty:

```bash
server start defaultServer
```

## Verify

Open:

- `http://localhost:9080/`

Expected page content:

- `Hello`

## Stop server

```bash
server stop defaultServer
```
