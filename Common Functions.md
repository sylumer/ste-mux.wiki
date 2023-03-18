# Overview
The functions file that must be deployed alongside the main script file contains a number of common functions that are used by not only the main script file, but also the custom script files too.

# Functions

## `namedSessionAddition`
**Description:** 

Build the commands for named sessions. A session name is only created when the session does not already exist. The menus are in effect updating dynamically to show the option to start the named session only if it is not already running.

| Parameter | Description |
|:---------:|-------------|
| 1         | Path to the original (main) script file. |
| 2         | Name to be shown in SwiftBar menus. |
| 3         | Name of the TMUX session to be created. |
| 4         | Command to execute within TMUX session when created. |
| 5         | Boolean (`true`/`false`) to specify if you should stay attached (`true`), or detach from the session `false`, effectively setting it to run in the background immediately.<sup id="a1">[1](#f1)</sup> |

**Example**

```sh
# Set up an entry called "Start my website session", in a TMUX session called "Web".
# When run, it would change to a directory and run a Jekyll web server, and the tmux session would be immediately detached.

namedSessionAddition "$OSP" "my website" "Web" "cd ~/Web && bundle exec jekyll serve" "false"
```

<b id="f1">1:</b> An indicator icon is shown against the menu entry in SwiftBar. An empty circle indicates the session will start detached, and a filled circled indicates the session will start attached. [↩](#a1)

## `sshSessionAddition`
**Description:** 

Build the commands for an SSH session

| Parameter | Description |
|:---------:|-------------|
| 1         | Path to the original (main) script file. |
| 2         | Name to be shown in SwiftBar menus. |
| 3         | User name to connect with. |
| 4         | Server to connect to. |
| 5         | SSH port for destination server (default 22). |
| 6         | The level of sub-menu (0=root, 1=first, etc.) <sup id="a2">[2](#f2)</sup> |

<b id="f2">2:</b> This parameter is optional. If omitted, the SSH command will be added at the menu's root level. [↩](#a2)

**Example**

```sh
# The command below would set up an entry called "SSH: Mac Mini".
# When run, it would attempt to open an ssh-session for user 'hal9000' 
# on a server called 'macmini' (on local), via port 22 at the root menu level.
sshSessionAddition "$OSP" "SSH: Mac Mini" "hal9000" "macmini.local" "22"
```


## `runCommand`
**Description:** 

Build the command to run an arbitrary command to run in the background.

| Parameter | Description |
|:---------:|-------------|
| 1         | Path to the original (main) script file. |
| 2         | Name to be shown in SwiftBar menus. |
| 3         | Command to execute. |
| 4         | The level of sub-menu (0=root, 1=first, etc.) <sup id="a3">[3](#f3)</sup> |

<b id="f3">3:</b> This parameter is optional. If omitted, the shell command will be added at the menu's root level. [↩](#a3)

- When the command is built, it is actually held by SwiftBar, encoded as a base64 string. This allows it to be passed around with variable elements intact until such time as those placeholders should finally be substituted.

**Example**

```sh
# Open the Terminal application (added to a first level sub menu)
runCommand "$OSP" "Open Terminal" "open -a Terminal" 1
```