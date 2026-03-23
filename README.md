# ResetGoogle

A lightweight Python utility that patches Google Chrome's local configuration to enable the **Gemini sidebar** feature for users outside the United States.

## Motivation

Google's Gemini sidebar in Chrome is an incredibly useful AI assistant — but it's geo-restricted and only available to users in the US. To unlock it, you need to meet several conditions at once: connect through a US VPN, set your Google account language to **English (United States)**, and change your account region to **United States**. Even then, Chrome's local feature eligibility flags may still not be activated, leaving the sidebar invisible. This tool solves that final piece — it directly patches Chrome's local state file to force those eligibility flags on, completing the unlock alongside the steps above.

## What It Does

Chrome stores user preferences and feature eligibility flags in a local JSON file called `Local State`. This script modifies three specific fields in that file:

1. **`is_glic_eligible`** — Sets all occurrences to `true`, marking your profile as eligible for Gemini/AI features.
2. **`variations_country`** — Sets the country to `us`, so Chrome's feature flag system treats you as a US user.
3. **`variations_permanent_consistency_country`** — Locks the region to `us` for consistency across Chrome updates.

The script handles the full flow automatically: it shuts down Chrome, applies the patch, then restarts Chrome for you.

## Features

- Cross-platform: supports **Windows**, **macOS**, and **Linux**
- Handles all Chrome variants: **Stable**, **Canary**, **Dev**, and **Beta**
- Automatically detects installed Chrome versions and their data paths
- Gracefully kills and restarts Chrome so the patch takes effect immediately
- Safe: only modifies the specific fields needed, leaves everything else untouched

## Requirements

- Python 3.6+
- [`psutil`](https://pypi.org/project/psutil/)

Install the dependency with:

```bash
pip install psutil
```

## Usage

1. Clone or download this repository.
2. Install the dependency (see above).
3. Run the script:

```bash
python resetgoogle.py
```

The script will:
- Detect your Chrome installation(s)
- Shut down any running Chrome processes
- Patch the `Local State` file
- Restart Chrome automatically

> **Note:** You may need to run the script again after a Chrome update resets the flags.

## Supported Platforms

| Platform | Stable | Canary | Dev | Beta |
|----------|--------|--------|-----|------|
| Windows  | ✅     | ✅     | ✅  | ✅   |
| macOS    | ✅     | ✅     | ✅  | ✅   |
| Linux    | ✅     | ✅     | ✅  | ✅   |

## License

MIT

## Next Steps — Enabling Gemini Sidebar

1. After running the script, Chrome will restart automatically. Open Chrome DevTools in any tab.
2. Open DevTools **Settings** (click the gear icon, usually in the top-right corner of DevTools).
3. Click **AI innovation**, then enable **Gemini sidebar**.
