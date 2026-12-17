# Daily builds (nightlies): channels, feeds and workloads

Read this for any SDK installed with `--quality daily`: step 1 of the procedure for its feeds, the
rest before installing workloads. A released preview or RC (`--quality preview`) has its manifests
and packs on nuget.org and needs none of it.
Every command below runs through the local `./.dotnet/dotnet` (`.\.dotnet\dotnet.exe` on Windows).

## 1. The channel, the version and the band

A daily *channel* is the name of a build lane of [dotnet/dotnet](https://github.com/dotnet/dotnet):
`11.0.1xx-rc2` (the RC 2 release branch, while it lasts), `11.0.1xx` (the release branch, servicing
builds after the release), `11.0.2xx` (the next feature band), `12.0.1xx` (`main`, branded for the
next major). What a name serves changes over the year, and the
[builds table](https://github.com/dotnet/dotnet/blob/main/docs/builds-table.md) lags behind.
Resolve a channel to the build it serves without downloading: the install script's `--dry-run`
(`-DryRun` in PowerShell) prints the payload URL, which carries the version. A HEAD request on the
aka.ms archive link gives the same answer, since the link redirects to that URL.

```bash
bash dotnet-install.sh --channel <CHANNEL> --quality daily --dry-run
# dotnet-install: URL #0 - aka.ms: .../Sdk/11.0.100-rc.2.26509.113/dotnet-sdk-11.0.100-rc.2.26509.113-osx-arm64.tar.gz
curl -sIL -o /dev/null -w '%{url_effective}\n' "https://aka.ms/dotnet/<CHANNEL>/daily/dotnet-sdk-linux-x64.tar.gz"
```

The URL must contain `/Sdk/<version>/`. An unknown channel is not a 404: its aka.ms link lands on a
search page, so no such URL means no such channel.

Read the version, not the channel name: `rc.2` is the release candidate lane, `alpha.1` the next
major, and `11.0.102` with no label a servicing build. The last one already has its *final version
number*, though it is not released: only the folder of the URL tells its build
(`/Sdk/11.0.102-servicing.26579.107/dotnet-sdk-11.0.102-…`), and the next build has the same number.

The SDK's *band* is the version without patch and build number (`11.0.100-rc.2.26509.113` is band
`11.0.100-rc.2`, `11.0.102` is `11.0.100`, `11.0.200-preview.26610.126` is `11.0.200`). Workload
manifest packages are named after it (`Microsoft.NET.Sdk.iOS.Manifest-11.0.100-rc.2`). A later
feature band uses the manifests of the earlier ones until it has its own: on an `11.0.2xx` daily,
`…/11.0.100` in `workload list` is right.

## 2. Why a plain `workload install` goes wrong on a daily

| Symptom | Cause |
|---|---|
| `No workload update found`, then packs of an older preview (iOS `26.5.11720-net11-p6` on an RC 2 SDK) | nuget.org has no manifests for a daily band, and .NET 10+ SDKs look for *workload sets* by default, which dailies do not publish; the installer falls back to the manifests bundled with the SDK, which can be months old |
| `Version 10.0.13 of package microsoft.netcore.app.runtime… is not found in NuGet feeds` | The `*-net<previous>` compat workloads reference the previous major's servicing runtime, on nuget.org only from Patch Tuesday |
| `Version 11.0.2 of package microsoft.netcore.app.runtime… is not found` on SDK `11.0.102`, though `dotnet11` is configured | Builds with a final version number are not on `dotnet<major>`, but on an isolated feed named after their commit |
| `Version 27.2.11106 of package microsoft.ios.sdk.net11.0_27.2 is not found` on a `12.0.1xx` SDK (or `microsoft.android.sdk.darwin`) | The same, for the previous major's pack that the new iOS or Android workload carries |
| `Successfully installed workload(s)`, but `workload list` shows `…-net11-rc.1/11.0.100-rc.1` on a `12.0.100-alpha.1` SDK | The same fallback: the install succeeded with the wrong band |

## 3. Procedure

1. **Feeds.** Every daily needs its feeds in the `NuGet.config` that applies to the project, with or
   without workloads: a restore pulls `Microsoft.NETCore.App.Ref` and the runtime packs of the daily
   version, which are not on nuget.org (NU1102 otherwise). All are at
   `https://pkgs.dev.azure.com/dnceng/public/_packaging/<feed>/nuget/v3/index.json`:

   | Feed | When |
   |---|---|
   | `dotnet<major>` | Every daily |
   | `darc-pub-dotnet-dotnet-<commit>` | The SDK has a final version number (`11.0.102`). `<commit>` is the first 8 digits of the first line of `.dotnet/sdk/<version>/.version` |
   | `darc-pub-dotnet-macios-<commit>`, `darc-pub-dotnet-android-<commit>` | A workload manifest refers to a pack of an unreleased build: step 3 finds which |
   | `general-testing` | `maui` for an alpha: dotnet/maui's `main` publishes its CI builds there, not on `dotnet<major>` |

   Do not take the isolated feeds from a branch of dotnet/maui that looks like the right one: which
   branch builds for a band changes with every phase of a release.

   If the repository already has a `NuGet.config`, add the sources to it and keep everything else:
   existing sources, credentials, and `packageSourceMapping`. `./.dotnet/dotnet nuget add source
   <url> --name <name> --configfile <existing file>` adds a source without touching other settings,
   but it never writes mappings: when the file has a `<packageSourceMapping>` section, add a
   `<packageSource key="<name>">` entry for each new source by hand, or restores that use mappings
   never look at it. Scope each entry to what the feed serves, never a catch-all `*`, which would
   make every dependency eligible from every feed. For `dotnet<major>` and the dotnet/dotnet commit
   feed, the families a daily restore pulls: `Microsoft.NETCore.App.*`,
   `Microsoft.AspNetCore.App.*`, `Microsoft.WindowsDesktop.App.*`, `Microsoft.NETCore.DotNetAppHost*`,
   `Microsoft.NETCore.DotNetHost*`, `Microsoft.NET.Sdk.*`, `Microsoft.NET.Workload.*`,
   `Microsoft.NET.Runtime.*`, `Microsoft.NET.ILLink.*`, `Microsoft.DotNet.ILCompiler*` and
   `runtime.*` (the RID-specific runtime and ILCompiler packs). The mobile families,
   `Microsoft.Android*`, `Microsoft.iOS.*`, `Microsoft.MacCatalyst.*`, `Microsoft.macOS.*` and
   `Microsoft.tvOS.*`, go to `dotnet<major>` (the current major's packs) and to the android or macios
   feeds (the older ones) alike; `Microsoft.Maui.*`, `Microsoft.NET.Sdk.Maui.*` and
   `Microsoft.AspNetCore.Components.WebView.Maui` to the feed the maui manifest came from. Give
   nuget.org all of these too, next to its `*`: the longest pattern wins, and released packs of the
   same families are only there. The file is `NuGet.Config`, `NuGet.config` or
   `nuget.config`, whichever the repository has, since NuGet reads all three on a case-sensitive file
   system. Only create the standalone file below, with its `<clear />`, when the repository has none.

   ```xml
   <configuration>
     <config>
       <add key="globalPackagesFolder" value=".dotnet/nuget-packages" />
     </config>
     <packageSources>
       <clear />
       <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
       <add key="dotnet11" value="https://pkgs.dev.azure.com/dnceng/public/_packaging/dotnet11/nuget/v3/index.json" />
       <!-- plus the other feeds of the table that apply -->
     </packageSources>
   </configuration>
   ```

   The separate `globalPackagesFolder` matters for a final version number: its packages are called
   `11.0.2` like the release, and a copy in the machine's cache would be used instead of the released
   one, in every project, after release day.

2. **Manifests, not workload sets.**

   ```bash
   ./.dotnet/dotnet workload config --update-mode manifests
   ./.dotnet/dotnet workload install <ids>
   ```

   With the feeds configured, the installer now fetches the newest `<id>.Manifest-<band>` packages
   and installs their packs.

3. **If a package is not found**, look at its version.

   *An older iOS, Android or Mac Catalyst pack* (`microsoft.ios.sdk.net11.0_27.2 27.2.11106`): the
   installer printed the manifest it chose, `Installing workload manifest microsoft.net.sdk.ios
   version 27.2.12273-net12-p1...`. That package names the commit it was built from, and the
   `NuGet.config` of that commit lists the isolated feeds its older packs are on:

   ```bash
   FEEDS=https://pkgs.dev.azure.com/dnceng/public/_packaging
   PKG=microsoft.net.sdk.ios.manifest-12.0.100-alpha.1; VERSION=27.2.12273-net12-p1; FEED=dotnet12
   SOURCE="$(curl -fsSL "$FEEDS/$FEED/nuget/v3/flat2/$PKG/$VERSION/$PKG.nuspec" | grep -o '<repository [^>]*>')"
   REPO="$(echo "$SOURCE" | sed -E 's#.*github\.com/dotnet/([^"]*)".*#\1#')"
   COMMIT="$(echo "$SOURCE" | sed -E 's#.*commit="([0-9a-f]*)".*#\1#')"
   curl -fsSL "https://raw.githubusercontent.com/dotnet/$REPO/$COMMIT/NuGet.config" | grep -oE "$FEEDS/darc-pub-dotnet-(macios|android)-[^\"]*"
   ```

   Add what it prints and install again. A feed that answers 404 is gone: leave it out, since the
   installer stops at a source that does not exist.

   *A `<previous>.0.x` runtime package* (`10.0.17` while nuget.org has `10.0.16`): the compat
   manifests point at an unreleased servicing runtime. Either wait for Patch Tuesday, or: run
   `./.dotnet/dotnet workload update` so the band's manifests are in place, change that version to the
   newest public `<previous>.0.x` in
   `.dotnet/sdk-manifests/<band>/microsoft.net.workload.mono.toolchain.net<previous>/*/WorkloadManifest.json`
   and in the sibling `microsoft.net.workload.emscripten.net<previous>` manifest, delete
   `.dotnet/metadata/workloads/<architecture>/<band>/InstallState/default.json` if it exists
   (`<architecture>` is the process architecture, `Arm64` or `X64`), and install with
   `--skip-manifest-update`. Those packs only serve builds for the previous major from the new SDK.
   Tell the user this is a local edit of a throwaway SDK.

4. **Check the band and the lane, not only the exit code.** `./.dotnet/dotnet workload list` must
   show each requested workload from the SDK's band (`maui 11.0.0-rc.2.…/11.0.100-rc.2`) or, for a
   later feature band, from an earlier release band of the same version (`…/11.0.100` on `11.0.2xx`).
   It lists only the workloads you asked for: `maui` brings in the Android, iOS and Mac Catalyst
   manifests without a row of their own. So check the lane on disk too: in `.dotnet/sdk-manifests/<band>/`,
   the highest version folder of every manifest id (the one the resolver takes) must carry the
   band's label (`37.2.0-rc.2.84`, `27.0.12212-net11-rc.2`, `11.0.100-rc.2.26508.107`; the Apple
   manifests of a preview band shorten it to `-p2`, an RC band's never do). Highest is by SemVer, where
   `37.2.0` is above `37.2.0-rc.2.84`, unlike in `sort -V`. A release or alpha band has no label to
   look for; there, and on any band, see that no id of `.dotnet/sdk/<version>/KnownWorkloadManifests.txt`
   is only in the folder of an older prerelease band: a workload that needs it silently uses those
   packs. Several lanes publish into one band and the installer takes the highest version: on an RC 2
   daily, `workload update` picked Android `37.99.0-preview.1.4` (a `main` build) over the band's
   `37.2.0-rc.2.x`, and an iOS `27.1.…-xcode27.1-net11.0` build over `27.0.12212-net11-rc.2`,
   while `workload list` showed only a correct `maui` row.
   If the wrong lane won, place the manifest by hand: download the `<id>.Manifest-<band>` package of
   the right build and extract its `data/` folder into `.dotnet/sdk-manifests/<band>/<id>/<version>/`.
   Then delete the other version folders of that id, the wrong-lane one included: the resolver takes
   the highest version folder, so a higher wrong-lane folder left in place wins again. Delete
   `.dotnet/metadata/workloads/<architecture>/<band>/InstallState/default.json` too if it exists, since
   it pins manifest versions, and install with `--skip-manifest-update`.

   The same steps give the newest build of a manifest when the installer keeps an older one. On a band
   without a label it may keep the released one: on `11.0.1xx` (`11.0.102`) in December 2026 it
   installed `maui 11.0.0` from nuget.org, while `dotnet11` had `11.0.30-ci.inflight.26616.5`, a build
   with the fixes of the next service release. When the user asked for the newest bits or for such a
   fix, take the highest version of `<id>.Manifest-<band>` on the feed by SemVer and place it as
   above; `workload list` then shows `maui 11.0.30-ci.inflight.26616.5/11.0.100`. Tell the user it is a
   CI build, not a release.

5. **Build servers.** After manifests or packs changed, run `./.dotnet/dotnet build-server shutdown`.
   MSBuild nodes and the compiler server outlive a build and keep the manifests they loaded; the next
   build would otherwise import the targets of a manifest version that no longer exists.

6. **Update.** For a daily with a label, install again and repeat the steps: the new build has a new
   version. A final version number stays the same from build to build, and `dotnet-install` answers
   `already installed`. Compare the first line of `.dotnet/sdk/<version>/.version` with `sdk_commit` in
   `productCommit-linux-x64.txt`, in the folder of the payload URL. If they differ, the runtime and the
   packs of the old build have the same numbers as the new ones, so replace the folder, but only once
   the new build is complete: install it with `--install-dir .dotnet.new`, check that the first line
   of `.dotnet.new/sdk/<version>/.version` is the new commit, then delete `.dotnet` and rename
   `.dotnet.new` to `.dotnet`. A failed download leaves the working SDK in place. The new folder has
   no workloads yet, and its commit names a new feed: change that feed in step 1 and repeat from
   step 2.

7. **Report truthfully.** A workload that no manifest of the band defines, on any of the feeds above,
   cannot come from that lane: say so, install the rest, and point out that the SDK is usable without
   workloads. Never report a workload as installed when `workload list` shows a band older than the
   SDK's, other than the earlier release bands of step 4.

Verified on macOS in December 2026 with these commands only: `maui`, `ios` and `android` on
`12.0.1xx` (`12.0.100-alpha.1.26615.120`, also with source mappings), `maui` on `11.0.1xx`
(`11.0.102`, with the edit of step 3, then its newest CI build placed as in step 4, and an update of
step 6) and on `11.0.2xx`; and in October 2026 on `11.0.1xx-rc2`. On .NET 12 a `net12.0-android`
project also needs a `Microsoft.Android` package reference: the build stops with XA1052, which names
the version.
