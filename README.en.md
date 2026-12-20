# RestartWLAN · Wi-Fi Adapter Restart Tool

> Wi-Fi acting up? Check it, restart the adapter, and confirm whether it recovered — all in one run.

**Best for**: web pages that stall now and then, spiky game latency or packet loss, or game accelerators reporting network errors.

**Version** v4.1　|　**OS** Windows 10 / 11　|　[中文](README.md)

---

## ⚡ Quick Start

1. Download `RestartWLAN.bat` and `RestartWLAN.ps1` and keep them in the **same folder**
2. Double-click `RestartWLAN.bat` and confirm the UAC prompt
3. Follow the prompts:
   - **Want it fast?** Type `y` at startup to skip tests and restart immediately
   - **Want to see diagnostics first?** Press Enter for the full flow, then choose `d` (recommended)

> Restarting the adapter briefly disconnects the network for a few seconds. Make sure no important network task is running.

---

## ✨ What It Does For You

| | |
| --- | --- |
| 🔍 **Automatic check** | Checks whether your network has packet loss or high latency |
| ⚡ **Fast action** | Stops testing as soon as an issue is found and asks whether to restart |
| 🔁 **Automatic retest** | Waits for the network to come back, then checks again to confirm recovery |
| 🔋 **One-step fix** | The recommended action also turns off adapter power saving to reduce recurrence |
| 🌐 **Bilingual** | Follows your Windows language by default, or switch manually |

---

## 🚀 How It Flows

```text
Start → Skip tests? → Check network → Choose action → Restart adapter → Wait for reconnection → Summary
```

- **Choose `y` at startup**: skip all tests and restart right away
- **Loss / high latency found**: you are asked whether to restart; choosing `y` skips the remaining tests
- **Everything looks good**: finish the tests and pick an action from the menu

---

## 🎮 Action Menu

| Choice | What it does |
| :---: | --- |
| `d` | **Disable power saving and restart adapter** (recommended) |
| `r` | Restart adapter only |
| `p` | Change power saving only |
| `n` | Cancel without changing anything (default on Enter) |

---

## 🧪 Just Want a Preview?

```powershell
RestartWLAN.bat -DryRun
```

Shows the test results and what it would do, without changing anything or requiring administrator rights.

---

## 🛠 Common Options

| Option | Description |
| --- | --- |
| `-Lang zh` / `-Lang en` | Switch UI language (defaults to your system language) |
| `-HighPingMs 80` | Customize the high-latency threshold (default 100 ms) |
| `-Yes` | Use the recommended action automatically with no prompts (for automation) |
| `-NoPause` | Do not wait for Enter at the end |

Add options directly after `RestartWLAN.bat`, for example `RestartWLAN.bat -Lang en`.

---

## ❓ Quick Q&A

**Could it restart my adapter by accident?**
No. Every prompt defaults to not restarting; it only restarts if you explicitly type `y`.

**Why does it still wait after I choose `y`?**
It waits for the network to reconnect and then runs a quick check to confirm recovery.

**Not sure which adapter to use?**
With multiple adapters, specify one with `-Adapter "Adapter Name"`.

---

> Results are for reference. If problems persist after the restart, check your router, Wi-Fi signal, or contact your ISP.
