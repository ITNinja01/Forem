# 🌐 Forem for PowerShell

![PowerShell 5.1+](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?logo=powershell&logoColor=white)
[![PowerShell Gallery](https://img.shields.io/powershellgallery/v/Forem?label=PowerShell%20Gallery)](https://www.powershellgallery.com/packages/Forem)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)

Browse article feeds from **Forem-powered communities** right from your PowerShell terminal. The module calls each community's articles API and displays article titles, publication timestamps, and links.

## ✨ Features

- 📰 Read article feeds from DEV, Forem, and community-specific Forem sites
- ⚡ Install and update directly from the PowerShell Gallery
- 🔗 Get article URLs in the terminal to open and read the full posts
- 🧰 No module dependencies are declared

## 📦 Install

Install the published module from the PowerShell Gallery for your current user:

```powershell
Install-Module -Name Forem -Repository PSGallery -Scope CurrentUser
```

Import it into your session:

```powershell
Import-Module Forem
```

To update an existing installation:

```powershell
Update-Module -Name Forem
```

Check the installed module and available commands:

```powershell
Get-Module -Name Forem -ListAvailable
Get-Command -Module Forem
```

> **Requirements:** PowerShell 5.1 or later and an internet connection to retrieve feeds.

## 🚀 Quick start

Call a feed command with no parameters:

```powershell
Get-DevTo
Get-Forem
Get-Security
```

Each command fetches articles and prints the title, publication timestamp, and URL. The feeds come from external community APIs, so availability and returned articles depend on those services.

## 🧭 Available feeds

| Command | Community |
| --- | --- |
| `Get-Core` | Core |
| `Get-Crypto` | Crypto |
| `Get-Design` | Design |
| `Get-DevTo` | DEV Community |
| `Get-DumbDevTo` | Dumb Dev.to |
| `Get-Forem` | Forem |
| `Get-Gamers` | Gamers |
| `Get-Golf` | Golf |
| `Get-HMPLJS` | HMPL.js |
| `Get-Maker` | Maker |
| `Get-Music` | Music |
| `Get-OpenForem` | OpenForem |
| `Get-Parenting` | Parenting |
| `Get-Popcorn` | Popcorn |
| `Get-Scale` | Scale |
| `Get-Security` | Security |
| `Get-VibeCoding` | Vibe Coding |

## 🛠️ Troubleshooting

- **The command cannot reach a feed:** Check your internet connection and try again. The module checks connectivity before requesting articles.
- **The command is not recognized:** Confirm that the module is installed and imported with `Get-Module -Name Forem -ListAvailable` and `Import-Module Forem`.
- **Installation is blocked:** PowerShell Gallery access may require an available repository and permission to install modules. `-Scope CurrentUser` avoids requiring a machine-wide install.

## 🔗 Links

- [Forem on the PowerShell Gallery](https://www.powershellgallery.com/packages/Forem)
- [Source repository](https://github.com/ITNinja01/Forem)
- [Forem platform](https://forem.com)

## 📜 License

Licensed under the [GNU General Public License v3.0](./LICENSE).
