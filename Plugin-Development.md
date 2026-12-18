# Plugins

Most things are already built in, but AquariusProxy can also load plugins: extra modules and commands in a `.jar` file.

## Install a plugin

1. Put the `.jar` in the `plugins` folder next to AquariusProxy.
2. Restart the bot. `plugins` lists what loaded.

Plugins need the normal Java version of AquariusProxy (the one the launcher and Aquarius Bot Manager use).

## ZenithProxy plugins

Plugins made for ZenithProxy won't load as-is. Their author (or you) needs to rebuild them against AquariusProxy: the code stays the same apart from the package name (`com.zenith` becomes `com.aquarius`).

## Write your own

Start from the [plugin template](https://github.com/aquariusnetwork9/aquariusproxy-plugin-template): it's a working example with build instructions in its README. The AquariusProxy source ([modules](https://github.com/aquariusnetwork9/AquariusProxy/tree/1.21.4/src/main/java/com/aquarius/module), [commands](https://github.com/aquariusnetwork9/AquariusProxy/tree/1.21.4/src/main/java/com/aquarius/command)) is the best reference.
