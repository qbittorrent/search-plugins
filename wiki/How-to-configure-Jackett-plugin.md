# Jackett Integration for qBittorrent

qBittorrent comes with a few built-in search plugins. While these are
sufficient for most users, those who want to search a wider array of indexing
sites can install [Jackett][jackett] and run it alongside qBittorrent to
access a much larger catalog of indexers (584, as of November 2025) and retrieve
results more efficiently. \
Setup simply requires configuring the `Jackett qBittorrent plugin` (essentially by adding your API key).

> [!NOTE]
> Use only indexers and content you are legally authorized to access in your jurisdiction.

## What Is Jackett

As explained in the project's [README file][jackett-readme] (emphasis added):

> Jackett works as a proxy server: it translates queries from apps ([including]
> qBittorrent […]) into site-specific HTTP queries for any number of
> [BitTorrent] trackers, parses the HTML or JSON responses, then sends the
> results back to the requesting software. This allows for getting recent
> uploads (like RSS) and performing searches. Jackett is a single repository of
> **maintained indexer scraping and translation logic** — removing the burden
> from other apps.

More plainly, while qBittorrent is a download manager that has evolved to
include torrent discovery features, Jackett is purpose-built to perform
those searches on a much larger scale. When using the Jackett plugin,
qBittorrent passes the query to Jackett, which broadcasts it simultaneously to a
user-defined list of potentially hundreds of indexing sites and gathers the
results as they arrive.

The main advantages of this setup include:

- Faster performance \
  Because searching is its sole function, Jackett processes queries and parses results much faster.
- Broader, fresher catalog \
  You gain access to a larger, frequently updated list of indexers, with new sites added quickly
  and dead ones removed promptly.
- Better resilience \
  Jackett adapts rapidly to frequent structural changes on indexer sites as they work to mitigate disruptions.

The indexer catalog updates almost daily and includes hundreds of sites that
never had, and likely never would receive, their own dedicated qBittorrent
search plugin.

## Installation

### Prerequisites

Jackett is built on .NET and requires the .NET 8 Runtime to be installed on your
system. Microsoft provides runtime installers for [Windows][dotnet-windows-support],
[Linux][dotnet-linux-support], and [macOS][dotnet-macos-support] (see the
preceding links for each operating system's minimum requirements).

**[Microsoft .NET Downloads][dotnet-downloads]**

**Official .NET installation guides**:

- [Windows][dotnet-windows-install]
- [Linux][dotnet-linux-install]
- [macOS][dotnet-macos-install]

### Jackett

Once the .NET Runtime is installed, follow the official documentation linked
below to install and configure Jackett.

- [Installation on Windows][install-windows]
- Installation on Linux:
  - [AMD64 (x86_64)][install-linux-amd64]
  - [ARMv7 and newer][install-linux-armv7]
  - [ARMv6 and older][install-linux-armv6]

### Jackett Plugin

> [!NOTE]
> The full download URL for the Jackett plugin is
> <https://raw.githubusercontent.com/qbittorrent/search-plugins/master/nova3/engines/jackett.py>

Follow these steps to manually install the plugin:

1. Launch qBittorrent and click the `Search` tab (only available when `Search
   Engine` is enabled in the `View` menu).
2. Highlight and copy the plugin file URL shown in the `Note` above to the clipboard.
3. Click `Search plugins...` in the bottom-right corner of qBittorrent, select
   `Install a new one`, and choose `Web link` as the search plugin source.
4. qBittorrent will attempt to auto-fill the URL field if a link is on the
   clipboard. If it does not, paste the URL manually.

## Plugin Configuration

> [!IMPORTANT]
> Remember to [start Jackett](https://github.com/Jackett/Jackett#supported-systems)
> first. :)

The Jackett plugin uses an external configuration file so that future updates to the
plugin itself do not overwrite or reset your settings. The configuration file
must be named `jackett.json` and placed in the same directory as the
qBittorrent search plugins. By default, this directory is located at:

- Windows:
  - Command Prompt: `%LOCALAPPDATA%\qBittorrent\nova3\engines`
  - PowerShell: `"${Env:LOCALAPPDATA}\qBittorrent\nova3\engines"`
- Linux:
  - Current: `"${XDG_DATA_HOME:-$HOME/.local/share}/qBittorrent/nova3/engines"`
  - Former: `"${XDG_DATA_HOME:-$HOME/.local/share}/data/qBittorrent/nova3/engines"`
  - Flatpak: `"${HOME}/.var/app/org.qbittorrent.qBittorrent/data/qBittorrent/nova3/engines"`
- macOS: `"~/Library/Application Support/qBittorrent/nova3/engines"`

If for some reason the configuration file does not exist, create one with the
following contents:

```json
{
    "api_key": "YOUR_API_KEY_HERE",
    "url": "http://127.0.0.1:9117",
    "tracker_first": false,
    "thread_count": 20
}
```

> [!TIP]
> If qBittorrent and Jackett are running on separate hosts (for example, when
> accessing a remote headless qBittorrent instance), Jackett's default binding
> address (`127.0.0.1`) must be replaced with a routable address (such as a
> private LAN IP, DDNS hostname, or IPv6 Global Unicast Address) so the two
> endpoints can communicate. \
> Additional firewall rules or port forwarding may also be required.
>
> Avoid exposing Jackett directly to the public internet. \
> Prefer private connectivity (such as a VPN, Tailscale, or WireGuard) or a reverse
> proxy with TLS and authentication.
>
> Enable external access in the Jackett UI and update the `url` key in the plugin configuration file. \
> For example:
>
> ```diff
>  {
>      "api_key": "YOUR_API_KEY_HERE",
> -    "url": "http://127.0.0.1:9117",
> +    "url": "http://yourserver.example.com:9117",
>      "tracker_first": false,
>      "thread_count": 20
>  }
> ```

### Configuration File Properties

| Property name   | Initial value           | Description                                                                                         |
| :-------------- | :---------------------- | :-------------------------------------------------------------------------------------------------- |
| `api_key`       | `YOUR_API_KEY_HERE`     | Jackett API key, shown in the upper-right corner of the Jackett UI ([screenshot below][api-key-ss]) |
| `url`           | `http://127.0.0.1:9117` | Jackett service address (without a trailing slash)                                                  |
| `tracker_first` | `false`                 | Whether to prepend the indexer site name to each search result (boolean value)                      |
| `thread_count`  | `20`                    | Maximum number of concurrent requests to Jackett (to disable concurrent requests, set to `1`)       |

## Disabling or Removing the Jackett Plugin

The Jackett plugin is enabled by default in qBittorrent. You can disable or
remove it at any time by following these steps:

1. In the `Search` tab, click `Search plugins...` in the bottom-right corner.
2. Locate `Jackett` in the list.
3. Choose one of the following actions:
   - To disable: Right-click the entry and uncheck `Enabled`.
   - To uninstall: Right-click the entry and select `Uninstall`.
4. Click `Close`.

## Screenshots

### Jackett API Key

![Jackett UI screenshot showing API key location][api-key]

### Search Results

Once Jackett is installed and integrated with qBittorrent, search results appear as shown below:

![qBittorrent Search tab with Jackett results][search-tab-results]

[jackett]: https://github.com/Jackett/Jackett "Jackett: API support for your favorite torrent trackers"
[jackett-readme]: https://github.com/Jackett/Jackett/blob/master/README.md "Jackett: README.md"
[dotnet-windows-support]: https://github.com/dotnet/core/blob/main/release-notes/8.0/supported-os.md#windows
[dotnet-macos-support]: https://github.com/dotnet/core/blob/main/release-notes/8.0/supported-os.md#macos
[dotnet-linux-support]: https://github.com/dotnet/core/blob/main/release-notes/8.0/supported-os.md#linux
[dotnet-downloads]: https://dotnet.microsoft.com/download/dotnet/8.0
[dotnet-windows-install]: https://github.com/dotnet/core/blob/main/release-notes/8.0/install-windows.md
[dotnet-macos-install]: https://github.com/dotnet/core/blob/main/release-notes/8.0/install-macos.md
[dotnet-linux-install]: https://github.com/dotnet/core/blob/main/release-notes/8.0/install-linux.md
[install-windows]: https://github.com/Jackett/Jackett#installation-on-windows
[install-linux-amd64]: https://github.com/Jackett/Jackett#installation-on-linux-amdx64
[install-linux-armv7]: https://github.com/Jackett/Jackett#installation-on-linux-armv7-or-above
[install-linux-armv6]: https://github.com/Jackett/Jackett#installation-on-linux-armv6-or-below
[api-key-ss]: #jackett-api-key
[api-key]: images/jackett_api_key.png
[search-tab-results]: images/jackett_plugin_search_results.png
