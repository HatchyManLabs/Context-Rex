![Context Rex — Log your local LLM experiments. Raise a tiny dinosaur. Crowned Rex in a sunny meadow.](media/context-rex-banner.png#gh-light-mode-only)![Context Rex — Log your local LLM experiments. Raise a tiny dinosaur. Wizard Rex under a crescent moon.](media/context-rex-banner-night.png#gh-dark-mode-only)

<p align="center"><a href="#linux-beta"><strong>Linux beta</strong></a> · <a href="#meet-rex">Meet Rex</a> · <a href="#try-the-sample-data">Samples</a> · <a href="GUIDE.md">Guide</a></p>

Your model fit at 16K. At 32K, you ran out of VRAM. A week later, do you remember [which flags you used](GUIDE.md#find-a-saved-flag)?

**Context Rex is an offline journal for local LLM benchmarks.** Run your model in your usual engine. Log the hardware, prompt and launch arguments alongside the results. Compare speed, latency and memory use across runs.

> **Public beta preview · 100% vibe-coded.** I used Codex with GPT 6.3 Astra to build Context Rex. Please check imported measurements against your original logs and keep an independent backup of anything you care about.

## Linux beta

**[Download v0.1.0 for Linux Mint 22](https://github.com/HatchyManLabs/Context-Rex/releases)**

Under **Assets**, choose the installer for 64-bit Intel or AMD PCs.

**`context-rex_0.1.0-1_amd64.deb`**

GitHub’s ZIP and tar.gz archives contain documentation, images and license files. Use the `.deb` to install the app.

Context Rex is closed source and free for [personal, noncommercial use and qualifying creators](#license).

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

Already using Context Rex? Choose **Settings → Export data → Save SQLite copy** to [back up your runs and Rex](GUIDE.md#data-and-recovery). Close the app before upgrading.

1. Double-click the downloaded `.deb` file in Linux Mint and choose **Install** or **Upgrade** in Package Installer.
2. Open **Context Rex** from the application menu.
3. Review the license on first launch and choose **Accept** if you agree. No account or online activation is needed.

</details>

![Context Rex in Matcha cream. The simulated Overview shows 148 runs across three machines and plots generation speed for three models from 1K to 64K.](media/overview-matcha.png#gh-light-mode-only)![Context Rex in Polar night. The simulated Overview shows 148 runs across three machines and plots generation speed for three models from 1K to 64K.](media/overview-polar.png#gh-dark-mode-only)

*The built-in [sample data](#try-the-sample-data) lets you explore the charts without a model. The numbers are simulated.*

## Meet Rex

**Even an out-of-memory run can hatch Rex.** Your journal starts with an egg. The first attempt you save hatches it. Warmups and failures count toward growth. Edits and built-in samples don’t.

![Rex grows from Egg at zero runs to Baby at one, Junior at five, Teen at ten and Adult at twenty](media/rex-growth.png)

Pick a family while Rex is still in the egg. Once he hatches, give him a name and choose a color. At 20 saved runs, he unlocks eight outfits.

![Adult Rex previews the High score crown in a sunny meadow. The Growth panel shows the five stages.](media/rex-day.png#gh-light-mode-only)![Adult Rex previews the Wizard outfit under a crescent moon. The Growth panel shows the five stages.](media/rex-night.png#gh-dark-mode-only)

*Try either look with zero saved runs. Open **Rex → Growth → Adult**, pick [High score](media/rex-day.png) or [Wizard](media/rex-night.png), then choose **Back to Rex** to leave the preview.*

Click the pond for a drink or the hay for a nap. There are no penalties for taking time away. Turn off **Settings → Show Rex** to hide him. Your runs will [still count](GUIDE.md#rex).

## Try the sample data

Before you save your first run, open **Overview** with no filters. If the examples are hidden, choose **Show samples**. You can try this without adding anything to your history, backups or exports.

1. In **Sample models**, choose **Compare engines**. The dashboard switches from 148 sample runs to 42 simulated runs of **Demo 8B** on one desktop.
2. Choose **Generation speed**, open **View values** and find **8K** (8,192 tokens). The medians are **92 tok/s** for llama.cpp and **78 tok/s** for Basalt, each from three runs.
3. Change **Baseline** from **llama.cpp** to **Basalt**. The difference is still 14 tokens per second. Only the starting point changed.

| Baseline | Speed change at 8K |
| --- | --- |
| llama.cpp | Basalt −15.22% |
| Basalt | llama.cpp +17.95% |

<details>
<summary>See the seven context limits and the exact values</summary>

![Simulated generation speed for llama.cpp and Basalt on Demo 8B, with 21 runs each from 1K to 64K.](media/compare-engines.png)

![The 8K row shows 92 and 78 tokens per second, with llama.cpp as the baseline and three runs per engine.](media/sample-values.png)

The table divides the 14 tok/s gap by the baseline speed. That’s 14 ÷ 92 in one direction and 14 ÷ 78 in the other. [Read the chart guide](GUIDE.md#reading-the-chart) for missing values and sample counts.

</details>

<details>
<summary>Compare two machines by peak VRAM</summary>

Select **Compare machines** in the sample menu and choose **Peak VRAM** as the metric. This example keeps the model and engine fixed and compares a simulated desktop and laptop.

![Simulated peak VRAM for a desktop and laptop as the context limit increases, in the Mango jungle theme](media/compare-machines.png)

</details>

## Your first experiment

You can [practice without a model](GUIDE.md#practice-with-fictional-runs) using two fictional timing summaries. This exercise saves three runs and counts toward Rex’s growth.

1. **Set up.** Choose **Log run** or press **N**. Select a machine or choose **+ Add machine**. Enter your model, engine, prompt label and context limit in tokens.
2. **Record a result.** Type in measurements from any engine, or use **Paste log** for one supported llama.cpp or Basalt timing summary. Review the preview before choosing **Apply values**. Select **Save run**.
3. **Compare.** Open the run in **All runs** and choose **Repeat on another engine**. Keep the machine and model. Match the prompt, quantization, cache state, context and output length. Enter the second engine and measurements, then choose **Save & compare**.

In **View values**, choose an underlined median to see the runs behind it. **Copy table** gives you a Markdown comparison. Both actions use your own saved runs. Check the labels before sharing.

<details>
<summary>Why do three saved attempts produce only two bars?</summary>

Imagine the 32K attempt ran out of memory. You dropped to 16K and got 42 tokens per second on one engine and 38 on another. **All runs** keeps all three attempts. With both engines selected, **Overview** shows one bar per engine at 16K. Rex gets credit for all three.

![Fictional journal with three attempts and two 16K bars. Each bar has one successful run, marked n=1.](media/three-attempts.png)

</details>

[Compare engines or machines](GUIDE.md#compare-llamacpp-and-basalt) · [Save a comparison](GUIDE.md#save-a-comparison) · [Understand the measurements](GUIDE.md#measurements)

## Engines and launch arguments

Context Rex supports custom inference engines and launch arguments, with built-in offline command references for llama.cpp and Basalt. No inference engines or model weights are included.

Open **Engines → Add engine** to register a backend. Choose **Add argument** to define a flag or [**Import help**](GUIDE.md#add-an-engine-or-import-help) to review flags from pasted `--help` output. Your choices appear under **Log run → Launch arguments**.

<details>
<summary>Browse the offline command reference</summary>

![The Engines screen showing llama.cpp, Basalt, the Add engine button and a search for context in llama-cli](media/engine-reference.png)

Select a flag to see what it does, which aliases it has and whether it takes a value. You can also add a note about what worked on your machine.

![The llama.cpp argument guide showing the context size option, its alias and a sample value of 8192](media/context-flag.png)

The catalog describes a particular engine build. Check your installed version if a flag behaves differently. Context Rex reads pasted commands locally and never executes them.

</details>

**Running models in parallel?** Run them in your own engine. Record each result separately under one experiment and add a **Concurrency** setting. [Group runs by concurrency](GUIDE.md#parallel-workloads) to compare a model running alone with the same model sharing the machine.

## Backups and sharing

- **Keep your history and Rex together.** Choose **Settings → Export data → Save SQLite copy**. A JSON backup omits Rex. Restoring JSON keeps the companion on the destination machine. Both formats are unencrypted. [Backup and recovery guide](GUIDE.md#data-and-recovery)
- **Share selected results.** Filter **All runs** and choose **Export share-safe CSV**. Machine names become numbered aliases. Review model names, engine labels and timestamps before sharing. [See what each export includes](GUIDE.md#exporting-results)

## Help test the beta

I’d especially like to hear about a timing that imported incorrectly, a chart that looked wrong or a step where you got stuck. [Open an issue](https://github.com/HatchyManLabs/Context-Rex/issues) or check the [troubleshooting guide](GUIDE.md#troubleshooting).

- Include your Linux version, Context Rex installer filename and engine version if relevant.
- Tell me what you clicked, what you expected and what happened.
- For chart issues, include the metric, context limit and baseline.

Please use sample data or made-up values where possible. Remove private prompts, paths and credentials from examples and screenshots. Keep raw logs, databases and backups out of public reports.

## License

Hatchyman publishes Context Rex as proprietary software under the [Context Rex Personal and Creator License v1.1](LICENSE.txt).

- **Personal use** is free for noncommercial projects, learning and personal research.
- **Independent creators and editorial teams** can publish and monetize qualifying coverage, including sponsored reviews, when they control the testing, conclusions and publication. You can show the app and Rex in your coverage.
- **Other business and organizational uses** require separate permission. This includes internal testing, consulting and private client reports.

You retain your rights to your data and can retrieve and export existing records even if you decline the terms. Please share the [official download link](https://github.com/HatchyManLabs/Context-Rex/releases). The license restricts redistribution, resale and hosting the app as a service.

Read the [full license](LICENSE.txt) and [third-party notices](THIRD_PARTY_NOTICES.md) for the complete terms. For licensing questions, contact [Hatchyman](mailto:hatchymanlabs@gmail.com).
