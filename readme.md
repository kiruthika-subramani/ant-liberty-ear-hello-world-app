# Minimal Liberty EAR (Ant + Ivy)

This project builds a JSP-only WAR, packages it into an EAR, and runs it on IBM WebSphere Liberty.

## Prerequisites

- JDK 11 (required by build script)
- Apache Ant 1.10+

## Project layout

- `web/` JSP + `WEB-INF/web.xml`
- `ear/META-INF/application.xml`
- `liberty/server.xml`
- `build/` Ant + Ivy config

## Build and deploy locally

1. Set JDK 11:

```bash
export JAVA_HOME=/path/to/jdk11
export PATH="$JAVA_HOME/bin:$PATH"
```

2. Run deploy (this downloads and installs Liberty to `/ibm/liberty/wlp`, creates `defaultServer`, packages EAR, and deploys it):

```bash
ant -f build/build.xml deploy
```

This command is safe to run repeatedly. If `defaultServer` already exists, it is reused, and `liberty/server.xml` is copied again on every deploy so configuration changes are applied.

If `/ibm` is not writable in your environment, use a writable override:

```bash
ant -f build/build.xml -Dliberty.base.dir="$PWD/.local-liberty" deploy
```

Windows example (PowerShell, recommended base dir override):

```powershell
$env:JAVA_HOME="C:\path\to\jdk11"
$env:Path="$env:JAVA_HOME\bin;$env:Path"
ant -f build\build.xml -Dliberty.base.dir=C:/ibm/liberty deploy
```

3. Start Liberty:

```bash
/ibm/liberty/wlp/bin/server start defaultServer
```

If you used the override path:

```bash
$PWD/.local-liberty/wlp/bin/server start defaultServer
```

## Verify

Open:

- `http://localhost:9080/`

Expected page content:

- `Hello`

## Stop server

```bash
/ibm/liberty/wlp/bin/server stop defaultServer
```

If you used the override path:

```bash
$PWD/.local-liberty/wlp/bin/server stop defaultServer
```
