# Overview
There are a number of items of metadata specified in the main script file that determine how SwiftBar will work with the script.

# Bitbar Settings
The following metadata is used to define the plugin to SwiftBar for the about plugin page. It utilises the "*metadata format suggested by Bitbar*".

```
# <bitbar.title>Ste-Mux</bitbar.title>
# <bitbar.version>v0.0.0</bitbar.version>
# <bitbar.author>Stephen Millard</bitbar.author>
# <bitbar.author.github>sylumer</bitbar.author.github>
# <bitbar.desc>Personalised TMUX Manager for SwiftBar</bitbar.desc>
```

- The version number will vary by release.

# SwiftBar Settings
The following metadata is used to enable/disable features of SwiftBar.

```
# <swiftbar.hideAbout>true</swiftbar.hideAbout>
# <swiftbar.hideLastUpdated>true</swiftbar.hideLastUpdated>
# <swiftbar.hideRunInTerminal>true</swiftbar.hideRunInTerminal>
# <swiftbar.hideDisablePlugin>true</swiftbar.hideDisablePlugin>
# <swiftbar.refreshOnOpen>false</swiftbar.refreshOnOpen>
```

- The about, last updated, run in terminal, and disable plugin SwiftBar menu options are all hidden for this plugin.
- The refresh on open option is explicitly disabled.
    - If you are developing some additional scripts to your Ste-Mux scripts, you could set this to refresh on click rather than relying on the default refresh cycle (typically 10 seconds). Alternatively, triggering a call to [swiftbar://refreshplugin?name=ste-mux](swiftbar://refreshplugin?name=ste-mux) will trigger a refresh of the plugin.

## Automatic Refresh
As well as via an in-script-file-name option, SwiftBar also supports `<swiftbar.schedule>` as a means of scheduling refreshes.

By default the script runs every 10 seconds based on the file name. However, you can remove that section and use the shedule metadata to trigger a refresh. It utilises cron-style scheduling, which means it only has a granularity of per-minute. To employ the default refresh of every 10 seconds, this is why the file name definition of the schedule was applied.