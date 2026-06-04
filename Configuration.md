# Configuration

ModSync aims to be customizable to your needs as a either a server admin or a player joining an SPT server.
These sections will help you if you are wanting to sync new files, exclude certain files from syncing, or change the way syncing works.
The following sections will break down the configurations you have available to you on both the server and client.

- [Server](#server)
	- [`syncPaths`](#syncpaths)
		- [Options](#options)
	- [`exclusions`](#exclusions)
	- [`headlessIncludes`](#headlessincludes)
	- [`managedIncludes`](#managedincludes)
	- [`headlessManagedIncludes`](#headlessmanagedincludes)
- [Client](#client)
	- [BepInEx Configuration Manager](#bepinex-configuration-manager)
		- [Options](#options-1)
	- [Exclusions.jsonc](#exclusionsjsonc)

# Server

The serverside is really the heart of ModSync configuration, here you can pretty extensively customize your server's syncing behavior.
The main place you'll look to configure the server is in `SPT/user/mods/Corter-ModSync/config.jsonc`.

> [!NOTE]
> **SPT 4 path layout.** The SPT 4 server runs from `<gameRoot>/SPT/`, not the game root directly.
> This means paths to client-side files (BepInEx, Managed, etc.) must use `../` to step up to the game root.
> `user/mods/` and `ModSync.Updater.exe` are exceptions — they live under `SPT/` and need no prefix.

## `syncPaths`

The `syncPaths` section is where you'll configure what files to sync and how they should be synced. Below, you'll find the default `syncPath` value
and a breakdown of what each option does.

```jsonc
{
	"syncPaths": [
		"../BepInEx/plugins",
		"../BepInEx/patchers",
		"../BepInEx/config"
	],
    // ...
}
```

> [!NOTE]
> <details>
> <summary>There are two hardcoded syncPaths built into the server mod. They are defined as follows</summary>
>
> ```json
> {
> 	"enabled": true,
> 	"enforced": true,
> 	"silent": true,
> 	"restartRequired": false,
> 	"path": "../ModSync.Updater.exe",
> 	"name": "(Builtin) ModSync Updater"
> },
> {
> 	"enabled": true,
> 	"enforced": true,
> 	"silent": true,
> 	"restartRequired": true,
> 	"path": "../BepInEx/plugins/Corter-ModSync",
> 	"name": "(Builtin) ModSync Plugin"
> }
> ```
> </details>

### Options

If all you want is to add a new path and keep the [default sync behavior](./SyncBehavior), you can simply specify the path as a string.

```jsonc
// Adding a new sync path
{
    "syncPaths": [
        // ...
        "../BepInEx/plugins"
    ]
}
```

For more control over *how* files are synced, you can specify an object for the path. Any of the following options can be specified to customize
behavior, or they can be omitted to inherit the default value.

- `path` (string, required) - What path will be synced by this entry
    - Path must be relative to the SPT server root (`<gameRoot>/SPT/`). BepInEx paths therefore start with `../BepInEx/`.
    - These paths can be to folders, recursively including all children, or individual files.
    - [Exclusions](#exclusions) can be overridden by more specific syncPaths (ie. An exclusion of `../BepInEx/plugins/Amands*` can be overridden by adding `../BepInEx/plugins/AmandsGraphics` explicitly as a syncPath)
    - Globs are **not** permitted
- `name` (string, optional) Default: value of path - Name shown to clients in F12 sync menu
    - Allows admins to specify a more user-friendly name for syncPaths such as the name of the mod or things like "client-side mods", "server mods (self-hosting only)".
- `enabled` (boolean, optional) Default: `true` - Will clients sync this path by default
    - Clients are able to toggle all non-enforced syncPaths individually on their end, this option sets the default state for a given entry
    - `"enabled": true` makes a syncPath opt-out, while a value of `false` makes it opt-in.
    - *A value of false does not prevent syncing, it just requires users to check a box before syncing will occur*
- `enforced` (boolean, optional) Default: `false` - Will clients be forced to match the server exactly
    - This [changes sync behavior]() so that clients must strictly match the files present on the server
    - Files that are modified or deleted by the client will be redownloaded and files added by clients will be removed
    - Enforced syncPaths will override any client side exclusions users have set
        > Enforced paths can cause issues when files are generated client-side or excluded server-side. Ensure that all files a client
        > needs for mods in enforced paths are either present on the server or added to the [exclusions](#exclusions) list!
- `restartRequired` (boolean, optional) Default: `true` - Will clients have to restart their game after updating these files
    - Some files, like server mods, do not require a restart when syncing to the client
    - If a user is attempting to sync an update with any files marked `"restartRequired": true` will be required to restart
        > Files synced with `"restartRequired": true` are downloaded directly into the client's SPT folder, so make sure they won't be
        > in use when the update is applied, otherwise it ***will*** fail.
- `silent` (boolean, optional) Default: `false` - Will clients receive a prompt when this path is updated
    - When this option is `true` and updates are available they will be automatically applied in the background as the game loads
    - If a user is attempting to sync an update with any files marked `"silent": false` a prompt will be shown with all changes visible
    - This option plays well with `"restartRequired": false` and updates will be applied in the background while the game loads as usual

> [!TIP]
> Sync Paths are processed from most specific to most general, so its possible to override settings for some
> files in a directory. For instance, to enforce only a subset of `../BepInEx/config`

## `exclusions`

The antithesis to the [`syncPaths`](#syncpaths) setting is `exclusions`. This section of the config lets you specify files not to sync.
Exclusions can be specified as a list of paths or patterns not to include. You can find the default configuration for this setting below.

```jsonc
{
    // ...
    "exclusions": [
        // SPT Installer files — not mods, they come with the SPT install
        "../BepInEx/plugins/spt",
        "../BepInEx/patchers/spt-prepatch.dll",

        // Fika headless DLL — must never reach regular players
        "../BepInEx/plugins/Fika/Fika.Headless.dll",

        // Universal per-file opt-out — drop a .nosync or .nosync.txt file
        // next to any mod folder/file to skip it
        "**/*.nosync",
        "**/*.nosync.txt",

        // Git repo metadata
        "**/.git"
    ]
}
```

> [!TIP]
> If you ever run into a file that changes every time you try to sync, such as a log file or a configuration,
> it can be easily added here to prevent clients being bombarded by update prompts.

> [!TIP]
> **Excluding from players but still delivering to headless:** add the path to `exclusions` AND to [`headlessIncludes`](#headlessincludes). Entries in `headlessIncludes` override `exclusions`, so headless clients still receive the file while regular players never do. This is the correct pattern for mods like RAID_REVIEW that should only run on headless:
> ```jsonc
> "exclusions": [
>     "../BepInEx/plugins/RAID_REVIEW.dll"  // blocked for regular players
> ],
> "headlessIncludes": [
>     "../BepInEx/plugins/RAID_REVIEW.dll"  // override: headless still receives it
> ]
> ```

> [!TIP]
> Sync Paths can override exclusions if they are more specific. For instance, if you wanted to exclude all files
> in the `../BepInEx/plugins/SAIN` directory except the plugin itself *(don't do this)*. You could add an exclusion of
> `../BepInEx/plugins/SAIN` and a sync path of `../BepInEx/plugins/SAIN/SAIN.dll`

## `headlessIncludes`

When a Fika headless client connects, ModSync serves it only the plugins explicitly listed in `headlessIncludes` (scoped to `../BepInEx/plugins` only). Patchers and config files pass through to headless unfiltered — only plugins are gated.

An **empty list means the headless client receives zero plugins.** You must populate this if you run a headless instance.

```jsonc
{
    // ...
    "headlessIncludes": [
        // Fika (Core + Headless.dll both live in this folder) and ModSync itself
        "../BepInEx/plugins/Fika",
        "../BepInEx/plugins/Corter-ModSync",

        // Bot AI — add whatever your headless needs:
        // "../BepInEx/plugins/SAIN",
        // "../BepInEx/plugins/DrakiaXYZ-BigBrain.dll",
        // "../BepInEx/plugins/DrakiaXYZ-Waypoints"
    ]
}
```

> [!NOTE]
> Entries in `headlessIncludes` override `exclusions` — if a file appears in both lists it **will** be sent to headless.
> This is intentional: it lets you keep `Fika.Headless.dll` in `exclusions` (so regular players never receive it)
> while still delivering it to headless clients via `headlessIncludes`.

> [!WARNING]
> Do not use globs (e.g. `*.dll`) here. The allowlist exists to be deliberate about what reaches headless — a broad glob
> defeats the purpose and can accidentally re-include files you meant to exclude.

## `managedIncludes`

Some mods ship Unity assemblies that must be installed into `EscapeFromTarkov_Data/Managed/` on every player client. List the **filenames** (not full paths) of those DLLs here.

```jsonc
{
    // ...
    "managedIncludes": [
        // Example — DynamicMaps ships these Unity assemblies. Replace with your own:
        // "Unity.VectorGraphics.dll",
        // "Unity.InternalAPIEngineBridge.003.dll"
    ]
}
```

The server reads from `../EscapeFromTarkov_Data/Managed/` but only serves files you list here. This is intentionally restrictive:

- **Docker/Linux server:** that folder is a staging area with only mod DLLs — safe to serve everything in it, but the allowlist keeps things explicit.
- **Windows host-is-also-a-player:** that folder contains the full EFT install — without the allowlist, vanilla Unity DLLs would be synced to all clients.

**Backup behaviour:**
- On install: if the file already exists on the client, the original is backed up as `<filename>.modsync-bak` before being replaced.
- On removal: if a `.modsync-bak` exists, the original is restored automatically. If no backup was made (file was new), the file is deleted.

## `headlessManagedIncludes`

The headless equivalent of [`managedIncludes`](#managedincludes). Headless runs the game simulation without the rendering stack, so Managed assemblies are almost never needed there. Leave this empty unless a mod's install instructions specifically say it is required on headless.

```jsonc
{
    // ...
    "headlessManagedIncludes": []
}
```

# Client

Clients are also given a few powerful tools for customizing how sync works for them. Plenty of clients will want to customize their config with tweaks to all sorts of client-side plugins.

> <small>Be sure to familiarize yourself with [how syncing works]() if you run into any edge cases, but by and large the following tools are all you should need to make sure you can keep all your tricked out configs as a client.</small>

## BepInEx Configuration Manager

If you are playing SPT with any mods, you are likely already familiar with the BepInEx Configuration Manager. ModSync makes use of this excellent system to expose client-side configuration. Clients can access the menu with `F12` by default and scroll to where they see ModSync in the list.

### Options

- `Delete Removed Files` (boolean) Default: `true` - Will files that get deleted on the server be automatically removed
    - Enforced sync paths will have their files removed regardless of what the client sets this to
    - To understand how removed files are determined, review [how syncing works]()
- `Synced Paths` (list) - What syncPaths from the server will the client sync
	- Clients can toggle on and off any non-enforced paths
	- This might be good if server admins want to allow clients to download optional mods only when they want them

## Exclusions.jsonc

The `Exclusions.jsonc` can be thought of as the client-side equivalent of the [Exclusions section in the server config](#exclusions). By creating a new JSONC file at `ModSync_Data/Exclusions.jsonc`, clients can prevent syncing all sorts of files to their install.

There are a couple of important things to remember about client-side exclusions. Just like on the server-side, entries in this config can be files, folders, or globs. Local exclusions are always ignored when processing files in an [enforced sync path](#options).

```jsonc
[
    // Examples — add any paths you don't want synced to your machine:
    "../BepInEx/plugins/AmandsGraphics.dll",
    "../BepInEx/plugins/MoreCheckmarks",
    "../BepInEx/plugins/DynamicMaps"
]
```

> [!TIP]
> If you were using the older `Exclusions.json` (from v0.12.0 or earlier), ModSync will automatically migrate it to
> `Exclusions.jsonc` on first run. You don't need to do anything manually.
