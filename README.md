<img src="Jamf%20Profile%20Schema%20Icon.png" alt="Jamf Profile Schema" width="128">

# Jamf Profile Custom Schemas
![platform][platform-Jamf-shield] ![platform][platform-macOS-shield]

**macOS** custom schemas for use in **Jamf Pro** that render application and system preference domains as native settings UIs in configuration profiles.

---

## Overview

66 schemas across 3 categories. **Shared Domain** ✅ means another schema in this repo targets the same preference domain (see [Notes for Developers](#notes-for-developers)).

### Application Schemas (13)

| Custom Schema | Preference Domain | Settings | Shared Domain |
|---------------|-------------------|----------|---------------|
| [Application Brave Browser](Application%20Brave%20Browser.json) | `com.brave.Browser` | 314 | ❌ |
| [Application Claude Desktop](Application%20Claude%20Desktop.json) | `com.anthropic.claudefordesktop` | 156 | ❌ |
| [Application GlobalProtect](Application%20GlobalProtect.json) | `com.paloaltonetworks.GlobalProtect.client` | 3 | ❌ |
| [Application Google Chrome](Application%20Google%20Chrome.json) | `com.google.Chrome` | 305 | ❌ |
| [Application Google Drive](Application%20Google%20Drive.json) | `com.google.drivefs.settings` | 20 | ❌ |
| [Application Microsoft Edge](Application%20Microsoft%20Edge.json) | `com.microsoft.Edge` | 251 | ❌ |
| [Application Microsoft Office](Application%20Microsoft%20Office.json) | `com.microsoft.office` | 31 | ❌ |
| [Application Microsoft OneDrive working Tenant Block and Allow](Application%20Microsoft%20OneDrive%20working%20Tenant%20Block%20and%20Allow.json) | `com.microsoft.OneDrive` | 28 | ✅ |
| [Application Microsoft OneDrive](Application%20Microsoft%20OneDrive.json) | `com.microsoft.OneDrive` | 29 | ✅ |
| [Application Microsoft Outlook](Application%20Microsoft%20Outlook.json) | `com.microsoft.Outlook` | 31 | ❌ |
| [Application Mozilla Firefox](Application%20Mozilla%20Firefox.json) | `org.mozilla.firefox` | 87 | ❌ |
| [Application Support 2.5](Application%20Support%202.5.json) | `nl.root3.support` | 70 | ❌ |
| [Application Zoom](Application%20Zoom.json) | `us.zoom.config` | 162 | ❌ |

### macOS System Schemas (51)

| Custom Schema | Preference Domain | Settings | Shared Domain |
|---------------|-------------------|----------|---------------|
| [macOS Active Directory](macOS%20Active%20Directory.json) | `com.apple.DirectoryService.managed` | 38 | ❌ |
| [macOS Ad Tracking](macOS%20Ad%20Tracking.json) | `com.apple.AdLib` | 2 | ❌ |
| [macOS AirDrop](macOS%20AirDrop.json) | `com.apple.applicationaccess` | 3 | ✅ |
| [macOS AirPlay](macOS%20AirPlay.json) | `com.apple.applicationaccess` | 1 | ✅ |
| [macOS App Store Settings](macOS%20App%20Store%20Settings.json) | `com.apple.appstore` | 5 | ❌ |
| [macOS Apple Menu Commands](macOS%20Apple%20Menu%20Commands.json) | `com.apple.loginwindow` | 5 | ✅ |
| [macOS Bonjour](macOS%20Bonjour.json) | `com.apple.mDNSResponder` | 1 | ❌ |
| [macOS Content Caching Settings](macOS%20Content%20Caching%20Settings.json) | `com.apple.AssetCache.managed` | 5 | ❌ |
| [macOS Content Caching](macOS%20Content%20Caching.json) | `com.apple.applicationaccess` | 1 | ✅ |
| [macOS Control Center](macOS%20Control%20Center.json) | `com.apple.controlcenter` | 6 | ❌ |
| [macOS Date and Time Synchronization](macOS%20Date%20and%20Time%20Synchronization.json) | `com.apple.timed` | 1 | ❌ |
| [macOS Date and Time](macOS%20Date%20and%20Time.json) | `com.apple.MCX` | 2 | ✅ |
| [macOS Desktop Picture](macOS%20Desktop%20Picture.json) | `com.apple.desktop` | 2 | ❌ |
| [macOS Desktop Services](macOS%20Desktop%20Services.json) | `com.apple.desktopservices` | 2 | ✅ |
| [macOS Disable System Preferences](macOS%20Disable%20System%20Preferences.json) | `com.apple.systempreferences` | 1 | ✅ |
| [macOS Dock](macOS%20Dock.json) | `com.apple.dock` | 32 | ❌ |
| [macOS DS Store](macOS%20DS%20Store.json) | `com.apple.desktopservices` | 1 | ✅ |
| [macOS Energy Saver](macOS%20Energy%20Saver.json) | `com.apple.MCX` | 5 | ✅ |
| [macOS FileVault Restrictions](macOS%20FileVault%20Restrictions.json) | `com.apple.MCX` | 3 | ✅ |
| [macOS Firewall](macOS%20Firewall.json) | `com.apple.security.firewall` | 8 | ❌ |
| [macOS Game Center](macOS%20Game%20Center.json) | `com.apple.gamed` | 1 | ❌ |
| [macOS Global Preferences](macOS%20Global%20Preferences.json) | `.GlobalPreferences` | 7 | ❌ |
| [macOS Guest User](macOS%20Guest%20User.json) | `com.apple.MCX` | 2 | ✅ |
| [macOS iCloud Password for Local Accounts](macOS%20iCloud%20Password%20for%20Local%20Accounts.json) | `com.apple.preferences.users` | 1 | ❌ |
| [macOS iCloud Settings](macOS%20iCloud%20Settings.json) | `com.apple.applicationaccess` | 13 | ✅ |
| [macOS Lock Screen Message Settings](macOS%20Lock%20Screen%20Message%20Settings.json) | `com.apple.shareddeviceconfiguration` | 2 | ❌ |
| [macOS Login Window Access](macOS%20Login%20Window%20Access.json) | `com.apple.loginwindow` | 7 | ✅ |
| [macOS Login Window Hidden Users](macOS%20Login%20Window%20Hidden%20Users.json) | `com.apple.loginwindow` | 1 | ✅ |
| [macOS Login Window Options](macOS%20Login%20Window%20Options.json) | `com.apple.loginwindow` | 7 | ✅ |
| [macOS Login Window Password Settings](macOS%20Login%20Window%20Password%20Settings.json) | `com.apple.loginwindow` | 2 | ✅ |
| [macOS Login Window](macOS%20Login%20Window.json) | `com.apple.loginwindow` | 37 | ✅ |
| [macOS Media Sharing](macOS%20Media%20Sharing.json) | `com.apple.preferences.sharing.SharingPrefsExtension` | 3 | ❌ |
| [macOS Menu Bar Items](macOS%20Menu%20Bar%20Items.json) | `com.apple.systemuiserver` | 1 | ❌ |
| [macOS Mobile Account Deletion](macOS%20Mobile%20Account%20Deletion.json) | `com.apple.MCX` | 1 | ✅ |
| [macOS Notifications](macOS%20Notifications.json) | `com.apple.notificationsettings` | 1 | ❌ |
| [macOS Parental Controls](macOS%20Parental%20Controls.json) | `com.apple.applicationaccess.new` | 4 | ❌ |
| [macOS Password Policy](macOS%20Password%20Policy.json) | `com.apple.mobiledevice.passwordpolicy` | 12 | ❌ |
| [macOS Python Warning](macOS%20Python%20Warning.json) | `com.apple.python` | 1 | ❌ |
| [macOS Restrictions](macOS%20Restrictions.json) | `com.apple.applicationaccess` | 80 | ✅ |
| [macOS Safari](macOS%20Safari.json) | `com.apple.Safari` | 50 | ❌ |
| [macOS Screensaver](macOS%20Screensaver.json) | `com.apple.screensaver` | 5 | ❌ |
| [macOS Security](macOS%20Security.json) | `com.apple.security` | 1 | ❌ |
| [macOS Setup Assistant](macOS%20Setup%20Assistant.json) | `com.apple.SetupAssistant.managed` | 11 | ❌ |
| [macOS Siri Settings](macOS%20Siri%20Settings.json) | `com.apple.Siri` | 2 | ❌ |
| [macOS Siri](macOS%20Siri.json) | `com.apple.assistant.support` | 2 | ❌ |
| [macOS SoftwareUpdate Settings](macOS%20SoftwareUpdate%20Settings.json) | `com.apple.SoftwareUpdate` | 8 | ❌ |
| [macOS System Policy Control](macOS%20System%20Policy%20Control.json) | `com.apple.systempolicy.control` | 2 | ❌ |
| [macOS System Policy Managed](macOS%20System%20Policy%20Managed.json) | `com.apple.systempolicy.managed` | 1 | ❌ |
| [macOS System Preferences](macOS%20System%20Preferences.json) | `com.apple.systempreferences` | 5 | ✅ |
| [macOS Terminal](macOS%20Terminal.json) | `com.apple.terminal` | 1 | ❌ |
| [macOS Web Content](macOS%20Web%20Content.json) | `com.apple.webcontent-filter` | 24 | ❌ |

### Update Workflow Schemas (2)

| Custom Schema | Preference Domain | Settings | Shared Domain |
|---------------|-------------------|----------|---------------|
| [SUPER](SUPER.json) | `com.macjutsu.super` | 50 | ✅ |
| [SUPER4](SUPER4.json) | `com.macjutsu.super` | 53 | ✅ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [Where It Looks](#where-it-looks)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Defines JSON Schema (draft-07) files for the Application & Custom Settings payload in Jamf Pro
- Renders each preference domain as a form in Jamf Pro instead of a raw plist upload
- Covers third-party apps, built-in macOS payloads, and the S.U.P.E.R.M.A.N. update workflow
- Documents every key with a title, description, and default where one exists

---

## Where It Looks

**Managed preferences (written by the deployed profile):**
```
/Library/Managed Preferences/<preference domain>.plist
```

**Preference domains:**
- Listed per schema in the [Overview](#overview) tables

---

## How It Works

1. **Schema is uploaded**
   - The raw JSON is pasted into the Custom Schema field of an Application & Custom Settings payload

2. **Jamf Pro builds the form**
   - Each `properties` key becomes a setting, sorted by `property_order`, with its `title` and `description` shown in the UI

3. **Admin picks settings**
   - Only the settings that are filled in are added to the payload

4. **Profile is deployed**
   - The Mac computer receives the profile and macOS writes the keys to the matching managed preferences domain

---

## Usage

Intended to be deployed as a Jamf configuration profile:

- Paste the schema's raw JSON into **Application & Custom Settings > Custom Schema**, then set the payload's preference domain to exactly the one listed in the [Overview](#overview)
- Scope the profile to computers or groups like any other configuration profile
- Validate the JSON before pasting, Jamf Pro rejects malformed schemas without a clear error

---

## Notes for Developers

- Format is JSON Schema draft-07, not `.pfm` or Apple's configuration profile format
- **Several schemas share a preference domain.** Don't scope more than one to the same computers at the same time, or the last applied wins unpredictably:
  - `com.apple.loginwindow` — Apple Menu Commands, Login Window, Login Window Access, Login Window Hidden Users, Login Window Options, Login Window Password Settings (6 files)
  - `com.apple.applicationaccess` — AirDrop, AirPlay, Content Caching, iCloud Settings, Restrictions (5 files)
  - `com.apple.MCX` — Date and Time, Energy Saver, FileVault Restrictions, Guest User, Mobile Account Deletion (5 files)
  - `com.apple.desktopservices` — Desktop Services, DS Store (2 files) — Desktop Services has both network and USB keys, DS Store is network only
  - `com.apple.systempreferences` — Disable System Preferences, System Preferences (2 files)
  - `com.microsoft.OneDrive` — Microsoft OneDrive, Microsoft OneDrive working Tenant Block and Allow (2 files) — pick one based on whether you need tenant allow/block lists
  - `com.macjutsu.super` — SUPER, SUPER4 (2 files) — SUPER4 is current, SUPER is legacy
- `SUPER.json` and `SUPER4.json` back the S.U.P.E.R.M.A.N. update-deferral script
- `Application Support 2.5.json` backs the root3 Support app menu bar icon used in classrooms
- Naming convention: `Application <Name>.json` for third-party app schemas, `macOS <Feature>.json` for Apple system payloads
- When adding a schema, add a row to the matching Overview table and update the category counts

[platform-Jamf-shield]: https://img.shields.io/badge/platform-Jamf-blue
[platform-macOS-shield]: https://img.shields.io/badge/platform-macOS-blue
