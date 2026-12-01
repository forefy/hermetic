# Installing Hermetic

Hermetic has two halves, and both have to be on:

- **Agent**: the backend part. It records costs and routing, and serves the AAI and HDR data.
- **Desktop**: the button in the status bar and the popover it opens.

Hermes installs plugins switched off by default. The install command below turns on the Agent half, but the Desktop half stays off until you turn it on. That is why an agent can report "installed" while no button appears.

## Install

From the [Hermes plugin catalog](https://hermes-agent.nousresearch.com/docs/plugins/hermetic):

```bash
hermes plugins install hermetic --enable
```

Or straight from GitHub, for the latest commit before it reaches the catalog:

```bash
hermes plugins install forefy/hermetic --enable --force
```

Why `--force` from GitHub: Hermes scans every plugin before installing it. Hermetic's HDR view watches sensitive places such as `~/.ssh`, cloud keys and startup folders, so its code names those paths, and the scan reads a list of them as a possible credential grab. That gives a "caution" verdict, which Hermes blocks for plugins from GitHub unless you pass `--force`. Catalog installs skip that prompt because a maintainer read the same findings at the pinned commit. Hermetic never opens those files: it only checks whether a tool call touched them. The list is `SENSITIVE` in `hdr_rules.py`, and you can read the scan yourself by running the GitHub command without `--force` first.

Then:

1. **Restart the Hermes desktop app**: Hermes menu, **Quit and Keep Windows**, then open Hermes again. This loads the backend and copies the Desktop half into the app. Until then the Plugins page shows the Desktop half as "copying…".
2. **Turn on the Desktop half**: open **Capabilities**, then **Plugins**, find **Hermetic**, and switch **Desktop** on. **Agent** is already on.
3. **Check the status bar**, bottom right.

## How you know it worked

A spend button appears in the status bar, bottom right: a small chart of recent spend, the total, and the current cost per hour.

<p align="center">
  <img src="docs/hermetic-statusbar.png" alt="The Hermetic button in the Hermes status bar" width="203">
</p>

Click it. A popover opens with **Hermetic Costs** at the top; the arrow at the top right moves to **AAI** and **HDR**.

<p align="center">
  <img src="docs/hermetic-costs.png" alt="The Hermetic popover, Costs view" width="320">
</p>

## If something is missing

| What you see | Why | Fix |
|---|---|---|
| A GitHub install stops with "Blocked (community source + caution verdict)" | Hermes' install scan flags HDR's list of watched paths | Review the findings, then add `--force` as shown above, or install from the catalog |
| The agent says it is installed, but there is no button | The Desktop half is off | Capabilities, Plugins, Hermetic: switch **Desktop** on |
| The Plugins page shows "copying…" next to Desktop | Hermes has not restarted since the install | Quit and Keep Windows, then open Hermes |
| The button is there, but AAI or HDR asks you to restart | The backend is not loaded in this profile | Restart Hermes, and check that **Agent** is on for this profile |
| Provider routing, the policy bar or the OpenRouter account card are missing | Costs is set to the profile of the chat you are in (the pill next to the total names it), and that profile does not use OpenRouter | Open a chat in an OpenRouter profile, or click the profile pill next to the total to go back to all profiles |
| A bar on top says "Limited view, install hermetic on …" | The window is connected to another machine, and that machine has no Hermetic | See [Hermes on another machine](#hermes-on-another-machine) |
| A bar on top says "Limited view of …" | The chat in front of you runs on a second connection, and this Hermes cannot let plugins reach it | See [Hermes on another machine](#hermes-on-another-machine) |

Hermes turns plugins on per profile. To use Hermetic in another profile, switch to it, open **Capabilities**, then **Plugins**, and click **Install here** on Hermetic.

## Hermes on another machine

Hermes Desktop can also connect to a Hermes that runs somewhere else, a server over SSH for example, as the window's primary connection or as a second one whose bots are listed next to this computer's own. The popover always comes from this computer and follows the chat in front of you: it asks the Hermetic on the machine that chat runs on, so the costs, the providers and the settings you see there are that machine's. That machine needs no screen, only Hermetic's Agent half.

Until it has that, the popover shows a limited Costs view of that machine, from what Hermes itself keeps for each chat (tokens, cost, model and times). A chat counts on the day it was last active, a bot's own chat only while it is the one in front of you (from its live token count, at list prices), and AAI and HDR stay empty. A bar on top says which machine it is, and its copy button gives you a request to paste into the chat in front of you, whose agent runs on that machine and installs Hermetic there. It comes down to this, run on that machine:

```bash
hermes plugins install hermetic --enable
```

If the bar is still there a minute after the install, quit and reopen Hermes Desktop.

The two machines can run different versions of Hermetic for a while, since each one updates on its own. The popover shows what that machine's Hermetic can answer, and its version is at the bottom of the popover.

For a bot on a second connection this needs a Hermes whose plugin SDK can name that connection (`ctx.restProfile`). An older Hermes cannot let plugins reach it, so such a bot gets a limited view with its OpenRouter bill when it uses one, and its HDR, AAI and guard questions do not reach this popover.

## Update

Hermetic does not update itself. Updates come through Hermes:

- **Catalog install**: the Plugins page shows **Update to x.y** when the catalog moves to a newer reviewed commit, or run `hermes plugins update hermetic`.
- **GitHub install**: reinstall to pick up the latest commit:

```bash
hermes plugins install forefy/hermetic --enable --force
```

Either way, restart Hermes afterwards as in step 1.

The popover tells you, for this computer and for every other machine it can ask, when hermetic there is behind the latest version and Hermes will not update it by itself (`plugins.auto_apply` is off, or the install is held at one commit), and when an update waits for Hermes to restart.

## Remove

```bash
hermes plugins remove hermetic
```

## Working on Hermetic itself

Clone the repo and link your Hermes install to the checkout, so Hermes loads your edits:

```bash
git clone https://github.com/forefy/hermetic.git
cd hermetic
./scripts/dev-link.sh
```

Edits to `desktop/plugin.js` show up in the popover as you save. The backend (routes, hooks, guard rules) loads once when Hermes starts, so after a backend edit reload it without quitting the app:

```bash
python3 scripts/reload-backend.py
```

It waits until no chat is working, then lets Hermes start a fresh backend. `--check` only reports, and `--now` skips the wait.
