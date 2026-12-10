# Fabric Android Framework

**Fabric** is the native container kernel behind the Hyperse ecosystem's H5 ⇄ Native hybrid apps.
This organization hosts the **Android** side: the `lib-*` base libraries and `plugin-*` bridge
plugins that expose platform capabilities to H5 through a single, consistent JavaScript bridge.

Every library is published as an Android Library (`AAR`) to the organization's
[GitHub Packages](https://github.com/orgs/fabric-android/packages) registry, so a business app adds
one `maven` repository and depends on the modules it needs — or includes them as local Gradle
projects during development.

## What's here

| Group | Repos | Purpose |
| --- | --- | --- |
| **Base libraries** | [`lib-*`](https://github.com/orgs/fabric-android/repositories?q=lib-) | Core foundation, UI, networking, routing, storage, device, media and tracking modules. |
| **Bridge plugins** | [`plugin-*`](https://github.com/orgs/fabric-android/repositories?q=plugin-) | H5-facing capabilities registered into the WebView bridge (auth, http, photo, share, location, map…) |
| **Native modules** | [`android-mo-*`](https://github.com/orgs/fabric-android/repositories?q=android-mo-) | Low-level native modules: binary diff, network, secure storage, local web server. |
| **Publishing** | [`publish-plugin`](https://github.com/fabric-android/publish-plugin) · [`maven`](https://github.com/fabric-android/maven) | Gradle `fabric-publish` plugin and the Maven registry host. |

## Design at a glance

- **One bridge, three platforms.** The same `fabric_*` namespace is exposed by the Android, iOS and
  HarmonyOS containers, so an H5 page calls one API regardless of the host platform.
- **Pluggable and non-pluggable.** Core libraries (`lib-core`, `lib-ui`, `lib-net`, `lib-router`…)
  are always linked; heavier capabilities ship as plugins that can be added or dropped per app.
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

- [fabric-ios](https://github.com/fabric-ios) — iOS `Lib*` / `Plugin*` counterparts.
- [fabric-biz-apps](https://github.com/fabric-biz-apps) — business apps, shared templates and the docs site.

## License

See [LICENSE.md](./LICENSE.md). Community edition is GPLv3; a commercial license is available.
