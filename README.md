<p align="center">
  <img src="assets/dailyspotlight.svg" alt="DailySpotlight: fresh Jellyfin picks every day" width="100%">
</p>

<h1 align="center">DailySpotlight</h1>

<p align="center">Rediscover your Jellyfin library with a daily row of movie and series picks.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Jellyfin-12.4-AA5CC3?logo=jellyfin&amp;logoColor=white&amp;labelColor=black" alt="Targets Jellyfin 12.4">
  <img src="https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&amp;logoColor=white&amp;labelColor=black" alt="Built for .NET 10">
  <a href="https://github.com/MFerretti27/DailySpotlight/releases"><img src="https://img.shields.io/github/downloads/MFerretti27/DailySpotlight/total?label=downloads&amp;logo=github&amp;labelColor=black&amp;color=00B3A4" alt="Total GitHub release downloads"></a>
  <a href="https://github.com/MFerretti27/DailySpotlight/actions/workflows/ci.yml"><img src="https://github.com/MFerretti27/DailySpotlight/actions/workflows/ci.yml/badge.svg" alt="Checks on main"></a>
  <a href="https://github.com/MFerretti27/DailySpotlight/commits/main/"><img src="https://img.shields.io/github/last-commit/MFerretti27/DailySpotlight/main?label=updated&amp;labelColor=black&amp;color=00A4DC" alt="Last commit on main"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#using-dailyspotlight">Using DailySpotlight</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#common-questions">Common questions</a> ·
  <a href="#building-from-source">Building from source</a> ·
  <a href="#recommended-plugins">Recommended plugins</a>
</p>

## What does it do?

DailySpotlight adds a horizontally scrolling row of daily picks to the legacy Jellyfin Web home screen.

- **Personalized picks:** selects from the movies and series each signed-in user can access, respecting library permissions and content restrictions.
- **Daily shuffle:** picks are deterministic for each user and calendar day, with a configurable time zone and an optional shuffle button for a fresh selection.
- **Flexible selection:** choose movies, series, or both; show 1–50 picks; and optionally limit results to unwatched items.
- **Home placement:** choose where the row appears for everyone, or use the default position after My Media.
- **Native navigation:** selecting a poster opens its regular Jellyfin item details page.
- **Simple setup:** configure the plugin in the dashboard; its companion script is injected automatically.

> [!IMPORTANT]
> DailySpotlight targets **Jellyfin Server 12.4 / .NET 10** and the **legacy Jellyfin Web home layout**. It does not target Jellyfin 10.10/10.11, the modern web layout, or native TV/mobile home screens. A server plugin alone cannot add UI to every Jellyfin client.

## Installation

### Plugin catalog

1. Open **Dashboard > Plugins > Repositories** in Jellyfin.
2. Add a repository named **DailySpotlight** with this URL:

   ```text
   https://github.com/MFerretti27/DailySpotlight/releases/latest/download/manifest.json
   ```

3. Open **Catalog**, find **DailySpotlight**, and install it.
4. Restart Jellyfin, refresh the legacy Jellyfin Web page, and open Home.
5. Open **Dashboard > Plugins > Daily Spotlight** to configure the row.

### Manual installation

1. Download the plugin ZIP from [Releases](https://github.com/MFerretti27/DailySpotlight/releases), or build it from source.
2. Back up your Jellyfin configuration and stop Jellyfin.
3. Create a `DailySpotlight_<version>` folder inside the `plugins` folder in your Jellyfin data directory, replacing `<version>` with the version in the ZIP, and extract the ZIP there. For the official Docker image, this is normally `/config/plugins/DailySpotlight_<version>/`.
4. Start Jellyfin, reload the legacy Jellyfin Web page, and configure the plugin in **Dashboard > Plugins > Daily Spotlight**.

## Using DailySpotlight

After installation or an update, restart Jellyfin and reload the legacy Jellyfin Web page. DailySpotlight injects its companion script automatically; you do not need to edit `index.html` or reapply a script tag after Web updates.

- The row appears on the legacy Web home screen at the position selected by the administrator.
- Select a poster to open its Jellyfin item details. Use the shuffle button beside the row title to request a different set of picks for the current day.
- The row refreshes when Home is shown, when the browser becomes visible, and about once a minute while visible.
- The plugin row is not part of Jellyfin's built-in **Home > Section Order** list.
- Reverse proxies should preserve Jellyfin's base path when serving the Web page and plugin API.

To uninstall, stop Jellyfin, remove the plugin folder, and restart.

## Screenshots

<p align="center">
  <img width="1454" height="293" alt="Screenshot 2026-11-07 at 12 20 23 PM" src="https://github.com/user-attachments/assets/4d672b90-06f9-4103-b5bd-be8460d3f441" />
</p>
<p align="center">
  <img width="400" height="400" alt="Screenshot 2026-11-07 at 12 18 22 PM" src="https://github.com/user-attachments/assets/fcb07a60-07de-4132-8067-6afdf637b232" />
</p>

## Settings

Open **Dashboard > Plugins > Daily Spotlight**. Settings are applied server-wide unless noted.

| Setting | Default | Description |
| --- | --- | --- |
| Enabled | On | Disabling removes the row on its next refresh. |
| Title | Daily Spotlight | Heading displayed above the posters. |
| Item count | 20 | Number of picks, clamped to 1–50. |
| Include movies / series | Both on | Select the media types to include; at least one must remain selected. |
| Unwatched only | Off | Filters by Jellyfin's played state, including its series semantics. |
| Show shuffle button | On | Lets users request a different selection; administrators can hide it. |
| Time zone | UTC | IANA time zone ID, such as `America/New_York`; invalid identifiers fall back to UTC. |
| Home row position | After My Media | Choose the top of Home or a supported Home section. If the selected section is not shown for a user, the row falls back to after My Media. |
| Seed | DailySpotlight | Changes the selection pattern and daily picks for everyone. It is not a secret. |

Picks remain stable while the eligible library, watched state, user, and settings are unchanged, unless the user shuffles. New media, removals, permission changes, and watched-state changes can alter the row during the day. Consecutive days may include some of the same titles; this is daily random discovery, not a no-repeat scheduler. Small libraries may show fewer picks than requested.

The server re-queries eligible items for each request so permission changes are respected; it does not use an all-day permission cache. No recommendation database or scheduled task is required. Very large libraries may take longer because eligible candidates are loaded and sorted for each request.

### Positions

The row can be placed:

- At the top of Home
- After My Media
- After Continue Watching
- After Latest Media
- After Next Up
- After Continue Listening
- After Continue Reading
- After Live TV
- After Active Recordings

If the selected native section is not shown for a user, the row falls back to after My Media.

## Common questions

### Why don't I see the row?

The row is only injected into the **legacy Jellyfin Web home layout**. It is not displayed in the modern web layout or native TV/mobile apps. Confirm the plugin is enabled, restart Jellyfin after installation or updates, and reload the legacy Web page.

### Why are there fewer picks than the configured count?

The row only uses items the signed-in user can access that match the selected media types and watched filter. Small eligible libraries can contain fewer items than the requested count.

### Why did today's picks change?

The selection can change when eligible media, watched state, permissions, or settings change. A user can also request a different selection with the shuffle button.

### Is the seed a credential?

No. The seed affects the selection pattern and is not a secret.

### Where can I report a problem?

Open an [issue](https://github.com/MFerretti27/DailySpotlight/issues) and include your Jellyfin version, client, steps to reproduce, and relevant browser console errors. Do not post tokens or private information.

## API

The plugin exposes these endpoints relative to Jellyfin's configured base URL:

- `GET /DailySpotlight/Client.js` serves the companion script.
- `GET /DailySpotlight/Items` returns the picks for the authenticated signed-in user.

The items endpoint requires a user session token; administrator API keys are not a substitute. Identity comes from the authenticated `Jellyfin-UserId` claim, never a query parameter. Responses are marked `no-store`. The public JavaScript asset contains no tokens or library data; authenticated requests use Jellyfin Web's `ApiClient.ajax` and do not persist credentials.

The response is a standard JSON envelope:

```json
{
  "Enabled": true,
  "Title": "Daily Spotlight",
  "Date": "2026-11-05",
  "Items": []
}
```

`Items` contains Jellyfin `BaseItemDto` objects.

## Building from source

Install Node.js 22 or newer and the .NET 10 SDK, then run:

```sh
npm ci
npm run check
npm test
dotnet test tests/DailySpotlight.Tests/DailySpotlight.Tests.csproj -c Release
npm run build:plugin
```

The build command installs the Node test dependencies, runs the .NET and web tests, builds the plugin ZIP, and generates a manifest preview in `artifacts/`. The version is selected from local Git tags using the release workflow's next-version rule; pass `--version X.Y.Z` to choose a specific version. This command does not create or push a Git tag or publish a GitHub Release. The manifest preview points to the future release URL, so install the ZIP manually to test it before publishing.

The plugin DLL is built at:

```text
Jellyfin.Plugin.DailySpotlight/bin/Release/net10.0/Jellyfin.Plugin.DailySpotlight.dll
```

VS Code build, test, and package tasks are included. CI runs server, web, and release-manifest tests and uploads the plugin ZIP. `build.yaml` is for Jellyfin's plugin build tooling; it is not the hosted plugin repository manifest.

## Recommended plugins

After using Jellyfin for more than seven years, here are some community plugins and projects I recommend for customizing your setup:

- [StudioHubs](https://github.com/MFerretti27/StudioHubs)
- [HomeFusion](https://github.com/MFerretti27/HomeFusion)
- [Jellyfin Enhanced Search](https://github.com/MFerretti27/JellyfinEnhancedSearch)
- [Jellyfin Enhanced](https://github.com/n00bcodr/Jellyfin-Enhanced/blob/main/README.md)
- [Discord Notifier](https://github.com/cedev-1/jellyfin-plugin-DiscordNotifier)

List of known other Great Plugins:
[awesome-jellyfin](https://github.com/awesome-jellyfin/awesome-jellyfin)
