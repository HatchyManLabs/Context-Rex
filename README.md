![Context Rex — Log your local LLM experiments. Raise a tiny dinosaur. Crowned Rex in a sunny meadow.](media/context-rex-banner.png#gh-light-mode-only)![Context Rex — Log your local LLM experiments. Raise a tiny dinosaur. Wizard Rex under a crescent moon.](media/context-rex-banner-night.png#gh-dark-mode-only)

<p align="center"><a href="#linux-beta"><strong>Download</strong></a> · <a href="#try-the-sample-data">Compare runs</a> · <a href="#your-first-experiment">Log a run</a> · <a href="#meet-rex">Meet Rex</a> · <a href="GUIDE.md">User guide</a> · <a href="#license">License</a></p>

Your model fit at 16K. At 32K, you ran out of VRAM. A week later, can you remember [which flags you used](GUIDE.md#find-a-saved-flag)?

**Context Rex is an offline journal for local LLM benchmarks.** Run your model in your usual engine. Keep the prompt, hardware and launch settings with each result, including failed attempts. Compare speed, latency and memory across machines, models and engines.

**[Download v0.1.0 for Linux Mint 22](https://github.com/HatchyManLabs/Context-Rex/releases)** · 64-bit Intel or AMD · [Installation and verification](#linux-beta)

![Context Rex in Matcha cream. The simulated Overview shows 148 runs across three machines and plots generation speed for three models from 1K to 64K.](media/overview-matcha.png#gh-light-mode-only)![Context Rex in Polar night. The simulated Overview shows 148 runs across three machines and plots generation speed for three models from 1K to 64K.](media/overview-polar.png#gh-dark-mode-only)

*Simulated runs from the built-in examples. [Try the comparison](#try-the-sample-data) without downloading a model.*

## Linux beta

Under **[Releases → Assets](https://github.com/HatchyManLabs/Context-Rex/releases)**, choose **`context-rex_0.1.0-1_amd64.deb`**. The ZIP and tar.gz archives contain the guide, artwork and license files.

The supported target is **Linux Mint 22.x on x86-64**, tested on Mint 22.3. This package requires the system Python 3.12 libraries. Other distributions and ARM machines are outside this beta’s tested configuration.

<details>
<summary>How to install or upgrade Context Rex</summary>

Already using Context Rex? Choose **Settings → Export data → Save SQLite copy** to [back up your runs and Rex](GUIDE.md#data-and-recovery). Close the app before upgrading.

1. Double-click the downloaded `.deb` file in Linux Mint and choose **Install** or **Upgrade** in Package Installer.
2. Open **Context Rex** from the application menu.
3. Review the license on first launch and choose **Accept** if you agree. No account or online activation is needed.

</details>

<details>
<summary>Verify the download before installing (optional)</summary>

Download the `.deb`, `SHA256SUMS`, `SHA256SUMS.asc` and `HatchymanLabs-public.asc` into a new folder. Open a terminal in that folder and display the signing key’s fingerprint.

```sh
gpg --show-keys --fingerprint HatchymanLabs-public.asc
```

Check all 40 characters. For independent confirmation, compare with a fingerprint you obtained from Hatchyman separately from GitHub.

```text
9225 8C15 4669 C19A CF8B  8778 C6CF E95E 3236 0DA4
```

If the fingerprint matches, run these commands together. They create a local copy of the public key, check the signature on the list of checksums, then check the installer.

```sh
gpg --dearmor --output HatchymanLabs-public.gpg HatchymanLabs-public.asc &&
gpgv --keyring ./HatchymanLabs-public.gpg SHA256SUMS.asc SHA256SUMS &&
sha256sum --check SHA256SUMS
```

Look for **Good signature** from Hatchyman and **`context-rex_0.1.0-1_amd64.deb: OK`**. Stop if the fingerprint differs or either check fails.

</details>

## Try the sample data

In **Overview → Sample models**, choose **Compare engines**. Open **View values** for generation speed and find the **8K** row. On the same simulated desktop, the same model reached **92 tok/s with llama.cpp** and **78 tok/s with Basalt**. Each number is the median of three runs.

![Simulated generation speed for the same Demo 8B model on two engines across seven context limits](media/compare-engines.png)

Change **Baseline** to see why the same 14 tok/s gap can read as −15.22% or +17.95%. Then try **Compare machines → Peak VRAM** to compare hardware while keeping the model and engine fixed. [Read the chart guide](GUIDE.md#reading-the-chart).

## Your first experiment

1. Press **N**. Choose a machine or **+ Add machine**, then enter the model, engine, prompt label and context limit.
2. Enter measurements from any engine, or use **Paste log** for a single supported llama.cpp or Basalt timing summary. Check the preview before choosing **Apply values**.
3. In a measurement field, press **Enter** to save and keep your setup. Change the context limit, enter the next result and repeat. **Ctrl+Enter** saves and closes.

To test a different engine, open a saved run and choose **Repeat on another engine**. Keep the workload the same and choose **Save & compare**. **Copy table** gives you a Markdown comparison.

[Practice with fictional runs](GUIDE.md#practice-with-fictional-runs) · [Compare machines and engines](GUIDE.md#compare-llamacpp-and-basalt) · [Save a comparison](GUIDE.md#save-a-comparison)

## Engines and launch arguments

I use [llama.cpp](https://github.com/ggml-org/llama.cpp) and [Basalt](https://github.com/jesdga95/basalt), a local inference engine for selected models on NVIDIA Blackwell hardware. That’s why Context Rex includes offline flag references and timing importers for both. You can log results from any engine. Context Rex doesn’t include models or run inference.

<details>
<summary>Look up a flag or add your own engine</summary>

![The offline llama.cpp reference showing the context size flag, its aliases and a sample value](media/context-flag.png)

Open **Engines** to check a flag’s meaning, syntax and examples for a particular command. Check your installed version if it behaves differently. Use **Add engine** for another backend, then [import its help text](GUIDE.md#add-an-engine-or-import-help) or add individual flags.

</details>

## Meet Rex

**Even an out-of-memory run can hatch Rex.** Your first saved attempt hatches the egg. Pick a family before it hatches, then choose a name and color. At 20 saved attempts, Rex unlocks eight outfits. Warmups and failures count. Edits and built-in samples don’t.

![Rex grows from Egg at zero runs to Baby at one, Junior at five, Teen at ten and Adult at twenty](media/rex-growth.png)

<details>
<summary>Try a crown or wizard outfit before saving a run</summary>

![Adult Rex previews the High score crown in a sunny meadow. The Growth panel shows the five stages.](media/rex-day.png#gh-light-mode-only)![Adult Rex previews the Wizard outfit under a crescent moon. The Growth panel shows the five stages.](media/rex-night.png#gh-dark-mode-only)

Open **Rex → Growth → Adult**, pick [High score](media/rex-day.png) or [Wizard](media/rex-night.png), then choose **Back to Rex**. Previewing an outfit leaves your companion unchanged.

</details>

Click the pond for a drink or the hay for a nap. There’s no penalty for taking time away. Hide Rex in **Settings → Show Rex** and your saved attempts [still count](GUIDE.md#rex).

## Privacy and backups

Context Rex works offline. Your journal lives in a SQLite database on your computer. The app sends no telemetry, requires no account or online activation, and never executes pasted commands or contacts your inference server.

- **Back up your journal.** Choose **Settings → Export data → Save SQLite copy** to keep your history and Rex together. JSON backups omit Rex. Both formats are unencrypted, so keep them private. [Backup and recovery guide](GUIDE.md#data-and-recovery)
- **Share a comparison.** Filter **All runs** and choose **Export share-safe CSV**. Review model names, engine labels and timestamps before sharing. [What each export includes](GUIDE.md#exporting-results)

## Help test the beta

For v0.1.0, 219 automated tests ran against the compiled app extracted from the `.deb`. All passed, including a backup and restore of 100,000 synthetic records. Please check imported measurements against your original logs and keep an independent backup.

[Report a bug or share feedback](https://github.com/HatchyManLabs/Context-Rex/issues/new/choose) · [Troubleshooting](GUIDE.md#troubleshooting)

Use sample data or made-up values in reports. Remove private prompts, paths and credentials from screenshots. Keep raw logs, databases and backups private.

## License

| Use | Terms for v0.1.0 |
| --- | --- |
| Personal, noncommercial experiments, learning and research | Free. Your job or device doesn’t determine whether a project is personal. |
| Independent reviews, tutorials and other qualifying coverage | Free, including monetized or sponsored work when you control the testing, conclusions and publication. |
| Other business, employer, organizational or client work | [Ask Hatchyman for permission](mailto:hatchymanlabs@gmail.com) before using the app. |

**A note from Hatchyman**

This is my first software release. I built Context Rex to keep track of my own experiments. It’s 100% vibe-coded with Codex and GPT 6.3 Astra. I’m keeping this beta closed source while I work through early feedback. I’m strongly considering making Context Rex open source.

For now, the [Context Rex Personal and Creator License v1.1](LICENSE.txt) applies. You keep the rights to your data and can export existing records even if you decline the license. Please share the [official download link](https://github.com/HatchyManLabs/Context-Rex/releases) instead of redistributing the installer. [Third-party notices](THIRD_PARTY_NOTICES.md) · [Licensing questions](mailto:hatchymanlabs@gmail.com)

<p align="center">
  <img src="media/hatchyman-labs.png" alt="HatchyMan Labs" width="152" height="152">
</p>
