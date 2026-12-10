<p align="center">
  <img src="https://raw.githubusercontent.com/fabric-android/.github/main/LOGO/logo.png" width="112" alt="fabric-android" />
</p>

<h1 align="center">Fabric Android Framework</h1>

<p align="center">
  <b>One bridge, three platforms.</b><br/>
  The Android half of the Hyperse <b>Fabric</b> native container —
  the <code>lib-*</code> base libraries and <code>plugin-*</code> H5 bridge plugins.
</p>

---

**Fabric** is the native container kernel behind the Hyperse ecosystem's H5 ⇄ Native hybrid apps.
This organization hosts the **Android** side: the base libraries and bridge plugins that expose
platform capabilities to H5 through a single, consistent JavaScript bridge.

Every module is published as an Android Library (AAR) to the organization's
[GitHub Packages](https://github.com/orgs/fabric-android/packages) registry — a business app adds
one `maven` repository and depends on the modules it needs, or includes them as local Gradle
projects during development.

## Repositories

| Group | What it covers |
| --- | --- |
| [`lib-*`](https://github.com/orgs/fabric-android/repositories?q=lib-) | Base libraries — core, UI, networking, routing, storage, device, media and tracking. |
| [`plugin-*`](https://github.com/orgs/fabric-android/repositories?q=plugin-) | H5-facing capabilities registered into the WebView bridge. |
| [`android-mo-*`](https://github.com/orgs/fabric-android/repositories?q=android-mo-) | Low-level native modules — binary diff, network, secure storage, local web server. |
| [`publish-plugin`](https://github.com/fabric-android/publish-plugin) · [`maven`](https://github.com/fabric-android/maven) | The Gradle `fabric-publish` plugin and the Maven registry host. |

**Base libraries** — `lib-core`, `lib-ui`, `lib-net`, `lib-router`, `lib-cache`, `lib-screen`,
`lib-scan`, `lib-location`, `lib-bluetooth`, `lib-calendar`, `lib-upgrade`, `lib-office`,
`lib-analytics`, `lib-debug`, `lib-risk`, `lib-imageselector`, `lib-magicindicator`,
`lib-statusbarutil`, `lib-photoview`, `lib-offline`, `lib-sentry-ext`, `lib-aop` … and [more](https://github.com/orgs/fabric-android/repositories?q=lib-).

**Bridge plugins** — `plugin-core`, `plugin-http`, `plugin-auth`, `plugin-location`,
`plugin-photo`, `plugin-share`, `plugin-face`, `plugin-idcard`, `plugin-storage`,
`plugin-toast`, `plugin-toolbar`, `plugin-utils`, `plugin-web`, `plugin-map`.

## Design at a glance

- **One bridge, three platforms.** The same `fabric_*` namespace is exposed by the Android, iOS and
  HarmonyOS containers, so an H5 page calls one API regardless of the host platform.
- **Pluggable and non-pluggable.** Core libraries are always linked; heavier capabilities ship as
  plugins that can be added or dropped per app.
- **Gradle-native.** Each module builds an AAR and publishes through the `fabric-publish` plugin;
  apps switch between local project dependencies and the remote Maven registry with one flag.

## Getting started

```groovy
// settings.gradle
repositories {
    maven {
        url 'https://maven.pkg.github.com/fabric-android/maven'
        credentials { username = ...; password = ... }
    }
}

// app/build.gradle
dependencies {
    implementation 'com.fabric.lib:core:4.0.0'
    implementation 'com.fabric.plugin:http:4.0.0'
    implementation 'com.fabric.plugin:web:4.0.0'
}
```

See the unified documentation site
[**fabric-docs**](https://github.com/fabric-biz-apps/fabric-docs) for per-library integration,
local-dependency setup and the full bridge API reference.

## Related organizations

- [**fabric-ios**](https://github.com/fabric-ios) — iOS `Lib*` / `Plugin*` counterparts.
- [**fabric-biz-apps**](https://github.com/fabric-biz-apps) — business apps, shared templates and the docs site.

## License

[LICENSE.md](./LICENSE.md) — GPLv3 community edition, with a commercial license available.
