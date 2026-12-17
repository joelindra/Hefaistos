# Hefaistos v5.6.0

Hefaistos is a Java extension for Burp Suite. Its six tabs cover HTTP messages, JSON Web Token (JWT) analysis, collection management, traffic settings, session privacy, and update checks.

**Version** — This README describes the source code for `v5.6.0`. To see which version Burp is running, open **Update → Current Version**. Changing the version in the repository does not affect a JAR that Burp has already loaded.

[Features](#features) · [Data flow](#data-flow) · [Privacy and retention](#privacy-and-retention) · [Updates](#updates) · [Troubleshooting](#troubleshooting) · [Project structure](#project-structure) · [Changelog](CHANGELOG.md)

> Use Hefaistos only on systems you manage or have permission to test. HTTP requests, JWTs, logs, and collections may contain credentials or personal data. Use sample data in screenshots and reports you share.

## Features

| Tab | What it covers | What to keep in mind |
| --- | --- | --- |
| **Forge** | HTTP messages, test settings, data libraries, results, and statistics | Burp stores some preferences. Raw request exports may contain sensitive data. |
| **Hammer** | JWT editing, decoded headers and payloads, signature status, and structural analysis | Decoding a token does not verify its signature. |
| **Misc** | DigiPwn, MyReshaper, HTTP transport settings, and logs | Both traffic handlers start disabled. Each has its own scope policy. |
| **xRepeater** | cURL, Postman collections, variables, message viewers, and history | Hiding values on screen leaves the source file unchanged. |
| **Privacy & Health** | Session cleanup, retention limits, JVM health, and diagnostics | Lowering a limit can immediately remove older entries. |
| **Update** | Installed version and stable releases on GitHub | Hefaistos checks for updates only when you ask. |

### Navigation

```mermaid
flowchart LR
    Home["Hefaistos"] --> F["Forge"]
    Home --> H["Hammer"]
    Home --> M["Misc"]
    Home --> X["xRepeater"]
    Home --> P["Privacy & Health"]
    Home --> U["Update"]
    F --> F1["HTTP messages and results"]
    H --> H1["JWT editor"]
    M --> M1["Traffic and logs"]
    X --> X1["Collections and history"]
    P --> P1["Session and retention"]
    U --> U1["Stable releases"]
```

The header keeps the tabs, traffic handler status, and **Stop activities** button on one row. In narrow windows, hover over the shortened status label to see the full text. Hefaistos follows Burp’s theme. Burp’s built-in message editors may use different colors and controls.

### Forge

- **Fuzzer** displays request settings, a results table, filters, statistics, and comparisons of original and modified HTTP requests and responses.
- **Attack** groups general and custom settings in a searchable list. The layout adapts to the panel width.
- **Payloads** displays categories, a text editor, entry counts, directories, and local files.
- **Exports and external integrations** include results export and SQLmap integration. The privacy implications depend on what you export. Raw HTTP requests can expose cookies, authorization headers, and form data to files on disk or to another process.

### Hammer

The **JWT editor** displays the encoded token, decoded header and payload, analysis summary, and edited token. It also shows the algorithm and signature status. You can copy the result or revert your edits.

The **Security tests** tab groups checks for JWT structure, key references, algorithms, and secret strength. The output panel shows progress and logs. Treat tokens, keys, clipboard contents, and log files as sensitive data.

### Misc

| Section | Purpose |
| --- | --- |
| **DigiPwn** | Encrypts and decrypts traffic that meets its scope policy. |
| **MyReshaper** | Manages session keys and the choice of signature algorithm. Key fields are masked. |
| **HTTP transport** | Covers HTTP/1 and HTTP/2 connection preferences, ALPN, line ending normalization, and connection header handling. |
| **Log** | Displays activity with a configurable line limit and a control to clear the log. |

**Burp scope** follows the scope defined in Burp. **Local only** accepts only literal loopback addresses with a matching protocol and port. The handlers reject destinations they cannot verify. Clearing the scope checkbox still restricts traffic to local destinations.

### xRepeater

- **cURL** provides a command editor, character count, status, and request and response viewers. **Tabs** and **Split** display the same messages.
- **Postman collection** lists endpoints by method, name, and URL. The header checkbox reflects whether all rows are selected.
- **Variables** displays variable names in a read-only view and hides their values.
- **History** shows the method, name, and status of each entry. Burp maintains its own separate history.

| JSON collection import limit | Maximum |
| --- | ---: |
| File size | 5 MiB |
| Request entries | 2,000 |
| Collection variables | 2,000 |
| Folder depth | 32 levels |

Hefaistos validates a new collection before replacing the active one. If validation fails, the existing table stays intact. A successful import clears the previous collection’s history.

## Data flow

Use this diagram to identify where data lives and what you may need to clean up after a session.

```mermaid
flowchart LR
    App["Hefaistos"] --> Session["Session memory"]
    App --> Prefs["Burp extension settings"]
    App --> Files["Local files"]
    App --> Outside["Outside the extension"]
    Session --> S1["Session keys, logs, and history"] --> Clear["Clear by tab"]
    Prefs --> S2["Preferences and retention limits"] --> Saved["Persist across sessions"]
    Files --> S3["Exports and diagnostics"] --> Review["Review separately"]
    Outside --> S4["Clipboard and Burp history"] --> Review
```

| Location | What persists and how to manage it |
| --- | --- |
| Session memory | **Privacy & Health** can clear MyReshaper session keys, Misc logs, and xRepeater collections and history. |
| Burp settings | Forge preferences may include configuration text, library contents, file paths, and external tool settings. Algorithm choices and retention limits can also persist across sessions. Keep secrets out of preferences. |
| Disk | Original collection files, reports, and user-saved exports remain on disk. Temporary file cleanup applies only to eligible exports. A crash may leave files behind. |
| Outside the extension | The clipboard, Burp history, backups, and external processes each have their own lifecycle. |

Forge checks for preference changes every 30 seconds, when you switch main tabs, and when Burp unloads the extension. Autosave skips unchanged settings. If Forge cannot load a saved configuration, it suspends autosave to protect the previous data.

## Privacy and retention

### Choosing a cleanup action

| Control | What it does | What remains |
| --- | --- | --- |
| **Stop activities** | Requests cancellation of extension tasks, disables both traffic handlers, and cancels any update check. | Session data remains. Requests already passed to Burp and external processes may continue. |
| **Clear logs** | Clears the Misc log. | xRepeater history and settings. |
| **Clear history** | Clears xRepeater history. | The open collection and Misc log. |
| **Clear Misc and xRepeater** | After confirmation, disables the handlers, restores their default scope, and clears session keys, logs, collections, history, and xRepeater message views. | Forge and Hammer data, clipboard contents, external files, and Burp history. |
| **Delete legacy keys** | After confirmation, removes the MyReshaper key setting saved by older versions. | Current session keys and backups outside the extension. |

Hefaistos does not reload legacy keys into the session table. If **Delete legacy keys** is disabled, the old setting may already be absent. Clearing data from the interface does not guarantee physical erasure from JVM memory, disk, or backups.

### Retention limits

| Setting | Default | Range |
| --- | ---: | ---: |
| **Misc log lines** | 1,000 lines | 1–5,000 |
| **History rows** | 500 rows | 1–5,000 |

Edit the values directly or choose **Import limits** to load a draft. **Pending changes** means the draft has not taken effect. **Reset draft** restores the default values in the draft. **Apply limits** saves and applies the draft. **Export applied limits** always exports the limits currently in effect, even if you have pending changes.

> If your history contains 450 rows and you lower the limit to 300, clicking **Apply limits** immediately removes the 150 oldest rows. Raising the limit again will not restore them.

```mermaid
flowchart TD
    Input["Edit values or import JSON"] --> Draft["Draft"]
    Reset["Reset draft"] --> Draft
    Draft --> Apply["Apply limits"]
    Apply --> Saved{"Valid and saved?"}
    Saved -->|No| Keep["Keep current limits"]
    Saved -->|Yes| Active["Applied"]
    Active --> Trim["Remove oldest entries above the limit"]
    Active --> Export["Export applied limits"]
```

The `hefaistos-limits.json` file uses UTF-8. Imports are limited to 4 KiB and must contain exactly three properties. The `schema` value must be the integer `1`. Both `logs` and `history` must be integers within the ranges above.

```json
{
  "schema": 1,
  "logs": 1000,
  "history": 500
}
```

### Diagnostics

**System health** refreshes every two seconds while the tab is visible. **Export diagnostics** creates `hefaistos-health.json` with six properties.

| Property | Meaning |
| --- | --- |
| `version`, `java` | The running extension and Java versions. |
| `usedMiB`, `maxMiB` | Current JVM heap usage and maximum heap size in MiB. |
| `handlersEnabled` | Whether at least one traffic handler is active. |
| `forgePreferences` | The status of Forge preference storage. |

The report excludes request and response contents, session keys, and collection variable values. Review the metadata before sharing it. Both diagnostics and retention exports require a new filename.

## Updates

The **Update** tab shows the version Burp has loaded under **Current Version**. **Check for Updates** requests metadata for the latest stable release from [GitHub Releases](https://github.com/joelindra/Hefaistos/releases). **View on GitHub** opens the releases page in your browser.

```mermaid
flowchart TD
    Check["Check for Updates"] --> Meta{"Valid stable release?"}
    Meta -->|No| Unknown["Could not verify the latest version"]
    Meta -->|Yes| Newer{"Newer than installed?"}
    Newer -->|Yes| Available["Update available"]
    Newer -->|No| Current["No newer stable release"]
    Check -->|Cancelled| Cancelled["Check stopped"]
```

The update check excludes drafts and prereleases. It does not download or replace the JAR, verify artifact signatures, or roll back the installed version.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The displayed version differs from the README | Compare **Current Version** with `version` in the diagnostics report. Both identify the loaded extension. The README describes the source version. |
| The version appears as `vUNKNOWN` | Hefaistos could not read the version metadata. Check that [config.yaml](src/main/resources/config.yaml) exists and contains a valid version. |
| Colors differ after a theme change | Check whether the affected control belongs to the extension or Burp’s built-in editor. When reporting the issue, include the Java version, theme, display scale, and sequence of theme changes. |
| A collection import fails | Check the JSON structure and the [xRepeater import limits](#xrepeater). A failed import leaves the active table intact. |
| Retention limits have not changed | Look for **Pending changes** and check that both values are integers within the allowed range. |
| A diagnostics or retention export fails | Choose a writable location and a filename that is not already in use. |
| **Load failed - autosave suspended** | Forge could not read the saved preferences. Back up any data you need before manually replacing the configuration. |
| **Unavailable** on the Update tab | Hefaistos could not verify the latest stable release. Your installed version may still be out of date. |

## Project structure

The project uses Java Swing, Maven, and the Burp Extender API. The [Maven POM](pom.xml) targets Java 11 and declares Burp Extender API 2.3 with `provided` scope. Burp itself may require a different Java version.

| Location | Responsibility |
| --- | --- |
| [core](src/main/java/burp/core) | Extension lifecycle, tab registration, configuration, and export management. |
| [panels](src/main/java/burp/panels) | The six main panels and release version comparisons. |
| [ui](src/main/java/burp/ui) | Navigation, responsive layouts, and Swing component styling. |
| [utils](src/main/java/burp/utils) | Themes, scope policies, validation, resource management, and data utilities. |
| [config.yaml](src/main/resources/config.yaml) | The version number read by [ConfigManager](src/main/java/burp/core/ConfigManager.java). |
| [Tests](src/test/java/burp) | Regression tests for the interface, privacy, retention, release metadata, scope policies, and file cleanup. |
| [Changelog](CHANGELOG.md) | Changes by version. |

The project version in `pom.xml` and the `version` value in `config.yaml` must match. Omit the leading `v` in both files. [BurpExtender](src/main/java/burp/core/BurpExtender.java) adds the prefix for display and diagnostics.

## License

Earlier documentation listed the MIT License and copyright © 2026 Hefaistos Security Suite. This repository does not include a `LICENSE` file. Confirm the licensing terms with the project owner before redistributing the software.
