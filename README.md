![Context Rex — Log your local LLM experiments. Raise a tiny dinosaur. Crowned Rex in a sunny meadow.](media/context-rex-banner.png#gh-light-mode-only)![Context Rex — Log your local LLM experiments. Raise a tiny dinosaur. Wizard Rex under a crescent moon.](media/context-rex-banner-night.png#gh-dark-mode-only)

<p align="center"><a href="#linux-beta">Linux beta</a> · <a href="#meet-rex">Meet Rex</a> · <a href="#try-the-sample-data">Try the sample data</a> · <a href="GUIDE.md">User guide</a> · <a href="#license">License</a></p>

> **Public beta preview · 100% vibe-coded.** I used Codex with GPT 6.3 Astra to build Context Rex. Please check imported measurements against your original logs and keep an independent backup of anything you care about.

Your model worked at 16K. At 32K, you ran out of VRAM. A week later, you remember both numbers. Do you remember which flags you used?

**Context Rex is an offline journal for local LLM benchmarks.** Keep your hardware, model, prompt, launch arguments and results together. Run inference in your usual engine, then compare speed, latency and memory use on your own machine.

![Context Rex Overview in Matcha cream with three model curves, a breakdown by engine and recent sample runs](media/sample-overview.png)

*Overview in Matcha cream. All performance screenshots use built-in simulated data. Actual speeds depend on your hardware and setup.*

## Linux beta

**[Download Context Rex v0.1.0 for Linux Mint 22](https://github.com/HatchyManLabs/Context-Rex/releases/tag/v0.1.0)**

Under **Assets**, choose **`context-rex_0.1.0-1_amd64.deb`** for a 64-bit Intel or AMD PC. The ZIP and tar.gz archives contain this guide, images and license files. Use the `.deb` to install the app.

Context Rex is closed source and free for personal, noncommercial use and qualifying independent creators.

<details>
<summary>Verify the download before installing (optional)</summary>

Download the `.deb`, `SHA256SUMS`, `SHA256SUMS.asc` and `HatchymanLabs-public.asc` into a new folder. Open a terminal in that folder and display the signing key’s fingerprint.

```sh
gpg --show-keys --fingerprint HatchymanLabs-public.asc
```

Compare all 40 characters with Hatchyman’s release key fingerprint. For independent confirmation, compare it with a copy you already trust or confirm it with the publisher.

```text
9225 8C15 4669 C19A CF8B  8778 C6CF E95E 3236 0DA4
```

If it matches, run these commands together. They create a local copy of the public key, check the signature on the list of checksums, then check the installer.

```sh
gpg --dearmor --output HatchymanLabs-public.gpg HatchymanLabs-public.asc &&
gpgv --keyring ./HatchymanLabs-public.gpg SHA256SUMS.asc SHA256SUMS &&
sha256sum --check SHA256SUMS
```

Look for **Good signature** from Hatchyman and **`context-rex_0.1.0-1_amd64.deb: OK`**. Stop if the fingerprint differs or either check fails.

</details>

<details>
<summary>How to install or upgrade Context Rex</summary>

Already using Context Rex? Choose **Settings → Export data → Save SQLite copy** to back up your runs and Rex. Close the app before upgrading.

1. Double-click the downloaded `.deb` file in Linux Mint and choose **Install** or **Upgrade** in Package Installer.
2. Open **Context Rex** from the application menu.
3. Review the license on first launch and choose **Accept** if you agree. No account or online activation is needed.

You can explore the built-in examples without downloading a model or setting up an inference server.

</details>

## Meet Rex

**Even an out-of-memory run can hatch Rex.** Every new journal starts with an egg. Your first saved attempt hatches it. Warmups and failures count toward growth. Edits and built-in samples don’t.

![Rex grows from Egg at zero runs to Baby at one, Junior at five, Teen at ten and Adult at twenty](media/rex-growth.png)

Choose one of five families, give Rex a name and pick a color when he hatches. At 20 saved runs, he unlocks eight outfits. To try the crown early, open **Rex → Growth → Adult** and choose **High score**.

![Adult Rex wearing the High score crown in the daytime meadow, with the growth stages and outfit picker visible](media/rex-day.png)

*The adult outfit is in preview mode. You can try it with zero saved runs.*

<details>
<summary>See Rex after dark in the Wizard outfit</summary>

![Rex in the Polar night palette wearing the Wizard outfit under a crescent moon](media/rex-night.png)

Choose **Night** in the meadow, then try the **Polar night** color and **Wizard** outfit. **Back to Rex** leaves the preview without changing your companion.

</details>

Click the pond for a drink or the hay for a nap. There are no penalties for taking time away. Turn off **Settings → Show Rex** to hide him. Your saved runs will still count.

## Try the sample data

Before saving your first run, open **Overview → Sample models → Compare engines**. This switches to a separate example with 42 simulated runs of the same Demo 8B model on one machine. Follow the lines from 1K to 64K to see how generation speed changes with the context limit.

![Simulated llama.cpp and Basalt generation speeds across seven context limits in the Polar night theme](media/compare-engines.png)

<details>
<summary>View the exact numbers and switch the baseline</summary>

Choose **View values** and find the **8K** row. The sample medians are 92 and 78 tokens per second, with three simulated runs each. Change **Baseline** from llama.cpp to Basalt. The difference changes from −15.22% to +17.95%, while both speeds stay the same.

![Sample values showing medians, run counts and percentage differences with llama.cpp as the baseline](media/sample-values.png)

</details>

<details>
<summary>Compare two machines by peak VRAM</summary>

Select **Compare machines** in the sample menu and choose **Peak VRAM** as the metric. This example keeps the model and engine fixed and compares a simulated desktop and laptop.

![Simulated peak VRAM for a desktop and laptop as the context limit increases, in the Mango jungle theme](media/compare-machines.png)

</details>

Sample data stays out of your history, backups and exports.

## Engines and launch arguments

Context Rex supports custom inference engines and launch arguments, with built-in offline command references for llama.cpp and Basalt. No inference engines or model weights are included.

Open **Engines → Add engine** to register your own backend. Choose **Add argument** to define a flag or **Import help** to review flags from pasted `--help` output. Your selections appear under **Log run → Launch arguments**.

<details>
<summary>Browse the offline command reference</summary>

![The Engines screen showing llama.cpp, Basalt, the Add engine button and a search for context in llama-cli](media/engine-reference.png)

Select a flag to see its aliases, required value and an example. You can also add a note about what worked on your machine.

![The llama.cpp argument guide showing the context size option, its alias and a sample value of 8192](media/context-flag.png)

The catalog describes a particular engine build. Check your installed version if a flag behaves differently. Context Rex reads pasted commands locally and never executes them.

</details>

## Your first experiment

1. **Record a baseline.** Press **N** and enter the machine, model, engine and context limit. Use **Paste log** for a supported llama.cpp or Basalt timing summary, or enter measurements from any engine by hand.
2. **Repeat the workload.** Open the saved run and choose **Repeat on another engine**. Match the prompt, quantization, context, cache state and output length. Enter the second engine and its measurements, then choose **Save & compare**.
3. **Inspect a result.** Open **View values**. Choose an underlined median to see the runs behind it, or use **Copy table** to share a Markdown comparison.

<details>
<summary>Hatch Rex with two fictional runs, no model required</summary>

Unlike the built-in samples, these entries will be saved in your journal. Press **N**, name the experiment **Rex demo**, and enter **Demo 8B** as the model. Use the same setup for both rows.

| Context | Status | Generation | Button |
| ---: | --- | --- | --- |
| 32768 | Out of memory | Leave blank | Save & next |
| 16384 | Success | 42 tok/s | Save run |

Open **Rex** to meet your hatchling. In a new journal, **All runs** shows two attempts and **Overview** plots one speed. The failed run stays in history and contributes nothing to the median.

</details>

<details>
<summary>Keep your results and Rex together</summary>

Your runs live in a local SQLite database. **Settings → Export data → Save SQLite copy** keeps the full history and Rex together. A JSON backup omits Rex. Restoring it keeps the destination’s companion. Both backup formats are unencrypted, so keep them private.

For a smaller export, filter **All runs** and choose **Export share-safe CSV**. Machine names become numbered aliases. Review model names, engine labels and timestamps before sharing.

</details>

## Help test the beta

I’d especially like to hear about a log that imported incorrectly, a comparison that looks off or a step where you got stuck. Use [Issues](https://github.com/HatchyManLabs/Context-Rex/issues) to share your OS, app and engine versions, the steps you took, what you expected and what you saw.

Remove private prompts, personal paths and credentials from screenshots or examples. Please keep raw logs, databases and backups out of public reports.

## License

Hatchyman publishes Context Rex as proprietary software under the [Context Rex Personal and Creator License v1.1](LICENSE.txt).

- **Personal use** is free for noncommercial projects, learning and personal research.
- **Independent creators and editorial teams** can publish and monetize qualifying coverage, including sponsored reviews, when they control the testing, conclusions and publication. You can show the app and Rex in your coverage.
- **Other business and organizational uses** require separate permission. This includes internal testing, consulting and private client reports.

You retain your rights to your data and can retrieve and export existing records even if you decline the terms. Please share the [official download link](https://github.com/HatchyManLabs/Context-Rex/releases). The license restricts redistribution, resale and hosting the app as a service.

Read the [full license](LICENSE.txt) and [third-party notices](THIRD_PARTY_NOTICES.md) for the complete terms. For licensing questions, contact [Hatchyman](mailto:hatchymanlabs@gmail.com).
