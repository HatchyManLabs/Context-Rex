# Context Rex user guide

[Context Rex](README.md) · [Linux setup](README.md#linux-beta) · [Beta feedback](README.md#help-test-the-beta)

**First visit?** [Try the built-in comparison](#try-the-built-in-comparison) without saving anything. To test the log importer and hatch Rex, [practice with fictional runs](#practice-with-fictional-runs). If you already have results, start with [your first experiment](#first-experiment).

- **Set up** · [Machines](#machines) · [Engines](#engines-and-launch-arguments) · [Find a saved flag](#find-a-saved-flag) · [Appearance](#appearance) · [Rex](#rex)
- **Compare** · [Engines or machines](#compare-llamacpp-and-basalt) · [Parallel workloads](#parallel-workloads) · [Filters](#overview-filters) · [Save a comparison](#save-a-comparison)
- **Read results** · [Measurements](#measurements) · [Charts](#reading-the-chart) · [Speed records](#speed-records) · [Troubleshooting](#troubleshooting)
- **Keep your data** · [Backups](#data-and-recovery) · [Recover JSON](#recovering-a-json-backup) · [Recover SQLite](#recovering-a-sqlite-copy) · [Export results](#exporting-results)

## Try the built-in comparison

With no saved runs, open **Overview** with no filters. **Sample models** shows 148 simulated runs on three machines. If the samples are hidden, choose **Show samples** or go straight to **Preview sample comparison**.

1. Choose **Compare engines** in the sample menu. This switches to one model on one machine. Each engine has three simulated runs at each of seven context limits.
2. Choose **Generation speed** and open **View values**. At 8K, the llama.cpp median is 92 tokens per second and the Basalt median is 78. Select **Basalt** as your baseline. The difference of 14 is now measured against 78, so the table shows +17.95%.
3. Close the table, choose **Compare machines** and switch to **Peak VRAM**. This holds the model and engine constant. Look at the two machines at the same context limit.

**Hide samples** and **Show samples** are reversible, including after you add a machine. You can also change the preference under **Settings → Sample overview**. Examples stay out of filters, saved runs, backups and exports. Once you save a run, Overview shows your own data.

[Full sample dashboard](media/sample-overview.png) · [Engine comparison](media/compare-engines.png) · [Exact values](media/sample-values.png) · [Memory comparison](media/compare-machines.png)

## First experiment

1. Choose **Log run** or press **N**. Try “Context sweep” as the experiment. Select a machine or use **+ Add machine** in the dropdown. Enter your model, engine, prompt label and context limit in tokens. Give a recurring setup a preset name and click **Save** beside it.
2. Enter only the measurements you have. A successful run needs at least one measurement in addition to any context limit. Choose **Fields** to change the measurement row. **Add measurement** lets you enter a custom name with a unit, such as “Power (W)”. Settings like thread count go under **Settings & prompt text**. Use the same spelling on later runs.
3. Press **Enter** in a measurement field to save, retain the setup and clear the results. Change the context limit or another setting. **Ctrl+Enter** saves and closes. Record a failed attempt by changing **Status**.
4. Under **All runs**, select rows to compare individual attempts. Or open **Experiments** and choose **Compare** to group all matching runs by context, engine or another setting. **Ctrl+K** jumps to search.
5. Select a row to inspect it, correct a mistake, or repeat its setup. Under **Library**, save copies of prompts and presets as new versions. Historical runs keep their original values.

## Practice with fictional runs

**This exercise adds a machine and three runs to your journal.** Deleting the runs later won’t undo Rex’s growth. For a preview that leaves your history and Rex untouched, use the [built-in comparison](#try-the-built-in-comparison).

The example timings are fictional. Use them to try both importers without a model.

### 1. Record a failed attempt

Press **N**. If an earlier setup appears, choose **Clear setup** first. Enter **Context sweep** for **Experiment**. In **Machine**, choose **+ Add machine** and save a machine named **Demo desktop**. Only the name is required.

Set **Model** to **Demo 8B**, **Engine** to **llama.cpp**, **Quantization** to **Q4_K_M** and **Prompt** to **Short summary**. Set **Context** to **32768**, leave speeds blank and choose **Out of memory** for **Status**. Choose **Save & next**. If this is your first saved attempt, Rex hatches.

### 2. Try a smaller context

Keep the setup, change **Context** to **16384** and check that **Status** is **Success**. Under **Measurements → Paste log**, paste this single fictional llama.cpp result.

```text
[ Prompt: 1024.0 t/s | Generation: 42.0 t/s ]
```

<details>
<summary>See the 16K log preview before applying the measurements</summary>

![An example log preview shows 1024 tokens per second for the prompt and 42 for generation. The context limit is 16384.](media/paste-timing.png)

</details>

Check the preview. Choose **Apply values** and then **Save run**. You now have two attempts and one generation speed.

### 3. Repeat on another engine

In **All runs**, open the successful **16K** entry. Select **Repeat on another engine**. Keep the named machine, model and context. Choose **Basalt** and use **Paste log** again.

```text
prompt 512 tokens = 0 reused + 512 read in 500 ms (1024 tok/s), 152 generated in 4 s (38 tok/s)
```

Check for **38 tok/s** under generation, choose **Apply values** and select **Save & compare**. Select **Generation speed** if needed.

<details>
<summary>See the two 16K bars and all three attempts on Overview</summary>

![Three attempts recorded. The 16K generation chart shows one measurement each for llama.cpp at 42 tokens per second and Basalt at 38.](media/three-attempts.png)

</details>

**Why two bars?** The failed 32K attempt stays in history. The two successes share one context limit. Each has a sample count of one, shown as **n=1**. To come back to this chart later, [save the comparison](#save-a-comparison) from **Overview**.

Open **View values**. With llama.cpp as the baseline, Basalt shows **−9.52%**. Choose the underlined **42** to filter **All runs** to the matching result. Select the row to inspect it.

With your own measurements, repeat the same workload several times before drawing conclusions. Keep the prompt, output length, quantization, cache state and other settings consistent.

## Appearance

In **Settings → Appearance**, choose any of 12 themes. Use **Tab** to reach the selected theme and the arrow keys to try others. The app, charts and dialogs change immediately. The first theme is **Matcha cream**. Your selection stays in the current desktop profile. All themes are available from the start and leave Rex’s colors, outfit, progress and visibility alone.

## Rex

Open **Rex** to visit your companion. He grows with your first 20 saved runs, including any already in your history.

Turn off **Settings → Show Rex** to hide the tab, growth badge and animations. Earned progress and appearance stay in the database. New runs still count while Rex is hidden. Turning the option back on restores the tab.

Rex wanders around the meadow, stops at the pond for a drink and naps in the hay. Click the grass to send him to a spot, the pond for a drink or the hay for a nap. Click the pond again while he drinks to queue another sip. If you put him to bed, use **Wake** or another action to get him up. He wakes from his own naps automatically. Motion stops when you leave the tab or minimize the window. With reduced motion enabled, Rex waits for you to choose a spot and shows still poses.

Click Rex for a pat, use **Feed** to share a meat stick or choose **Play** for a game of ball. You can rename him with the pencil, switch between day, sunset and night, and try eight outfits or keep him in **Plain**. There are no penalties for taking time away.

| Saved runs | Stage | What changes |
| --- | --- | --- |
| 0 | Egg | Choose a family from Classic, Spire, Brick, Tugboat or Bean. |
| 1 | Baby | Rex hatches. Pick any of 12 colors. |
| 5 | Junior | Rex leaves the shell behind. |
| 10 | Teen | Rex grows taller and takes longer strides. |
| 20 | Adult | Try eight outfits or keep the plain look. |

Rex keeps the same family as he grows. You can change families at any time without losing progress. Click a stage under **Growth** or try a locked color or outfit to preview it. **Back to Rex** discards the preview. Unlocked choices save automatically outside preview. Each saved attempt counts, including warmups and failures. Sample data and edits add nothing. Rex keeps earned growth if you delete a run.

Existing histories get credit for up to 20 saved runs. The local profile travels with a [SQLite copy](#data-and-recovery). CSV and JSON exports omit it. Restoring JSON keeps the local profile and credits a larger restored history without counting the same runs twice.

## Machines

Open **Machines → Add machine**. Only a name is required. You can list CPU, GPU, RAM, VRAM, storage, operating system, driver, other hardware and notes. Names already used by runs and presets appear here automatically. Use **Add hardware details** or the pencil to fill in the specs later.

- **View runs** opens that machine’s history. Select runs to compare or export the filtered table.
- **Overview** opens the dashboard for that machine. Open the machine menu and choose **Reset → Apply** to switch back. Changing the date range or metric keeps the selection.
- **Log run** reuses the latest setup matching the selected machines, engines, model and launch filters. Each run still belongs to a single machine and engine. A flag filter only retrieves options you actually logged.
- Renaming a machine updates linked runs and presets. Each new run records the hardware at the time of entry. Changing hardware later preserves those snapshots. Older runs with unknown specs stay blank. Reassigning a run to another machine records the new machine’s current specs.
- The trash button removes the profile after confirmation. Linked presets lose their machine selection. Past runs retain the name and hardware snapshot. **Runs from deleted machines** opens this history and lets you re-add the same name. Re-enter any current hardware details when you re-add a profile.

### Speed records

Machines ranks successful runs by the model’s total parameter count. A machine card shows the best generation and prompt speeds independently, with the engine, context and quantization where known. Click either speed to inspect the winning run. If the largest model has no recorded speed, its entry stays blank. Tied models have a selector. **Compare engines** opens the chart for that model and machine when multiple engines have a recorded speed and context limit for the same metric.

An **≈** badge means the size came from a name such as `Qwen3-8B` or `SmolLM2-135M`. Select the badge or **Set size** to edit **Model size (B)**. Enter total billions, for example `0.135` for 135M. Ambiguous names such as expert-count labels may need this field. One explicit size also identifies other untagged runs with that exact model name on that machine. Conflicting explicit sizes are kept separate. Unresolved sizes are counted for review.

## Engines and launch arguments

**Engines** includes offline, versioned references for llama.cpp (467 flags across 46 commands) and Basalt 0.8.0 (264 across 10). Installed builds can differ. Use the command selector for your executable because aliases and value syntax can vary.

### Look up a flag

Search by flag, alias, value hint, description or note. Pin favorites. Select a flag to see what to enter, check alternate names or add a personal note. For example, `--threads 8` means eight CPU threads. Examples leave your form blank until you enter a value. When a flag works differently across programs, **Show usage for** previews each version without changing your run. For `--flash-attn`, `llama-cli` allows the flag alone. In `llama-bench` a value such as `on` is required. The copy button copies just the flag name.

### Add an engine or import help

Use **Add engine** for another backend. **Add argument** works on any engine. Enter a flag and a short explanation. Add a value hint for an option that takes input, or leave it blank for a switch. You can list aliases and restrict the flag to named commands. Choose **Private value** for options that should only record the flag. This does not redact older runs or backups.

**Import help** reads pasted `--help` text locally. Review the proposed definitions, edit incomplete entries and select what to keep. Existing spellings and recognized credential fields are skipped. Import up to 1,000 definitions at once. The paste and the expanded preview each have a 1,000,000-character limit. Split long entries at 8,192 characters or 64 flag names including aliases. Keep the command list within 4,096 characters.

Flags and aliases must start with one or two dashes and a letter or digit. The rest can contain ASCII letters, digits, underscores, dots and dashes. Under **Engines → Review inactive custom arguments**, edit or delete older definitions with invalid or conflicting names. Existing runs keep their original settings. Context Rex blocks copying unsafe flags and terminal control characters.

### Record launch arguments

1. In **Log run**, select an engine and open **Launch arguments**. Check any number of flags, type values and use **+** to repeat an option. Select the count to review the whole selection. Switching engines keeps a separate draft for each one while the form is open. Saving records only the current engine.
2. **Paste command** accepts one literal command line or a list of flags. Review the recognized options before replacing the current selection. Shell pipelines, expansions and redirections are unsupported. Context Rex never executes this text. Remove private paths, prompts and credentials before pasting. Known credential flags are skipped by the parser.
3. For a single explicit context limit such as `--ctx-size 8192` or `--max-context 8192`, the form offers a shortcut to fill **Context**. If the two limits differ, choose which one to update. Both stay unchanged until you choose.
4. Save a preset for repeated tests. Each run and preset keeps its own command and ordered argument values. Editing a definition or removing a custom engine leaves those snapshots intact. When you [group results by flag](#find-a-saved-flag), runs without that flag form a separate group.

The **Command guide** sits beside **Quick guide** in the sidebar. Find version checks for engines, drivers, CUDA, Linux and hardware. Copy the command and run it yourself on the test machine. The project-folder option switches supported commands to relative build paths. **Find version** in Log run and shortcuts in the machine editor open the same guide.

### Find a saved flag

This separate example uses two fictional llama.cpp runs with a flag recorded in **Launch arguments**. Entering a number in **Context** alone, as in the [practice exercise](#practice-with-fictional-runs), won’t record a flag.

1. Open **All runs → Columns**. Search for a flag you recorded, such as `--ctx-size` for llama.cpp. Select it and choose **Apply** to see each value beside the run’s status.
2. Open **Compare → Group by** and choose **Launch · --ctx-size**. Set **Measurement** to **Generation speed**. Use **Filters** to narrow the comparison to your experiment.
3. Select a flag value to see the runs in that group. A dash means there’s no speed to report. Check the individual attempts to find out why.

<details>
<summary>See the generation speeds grouped by launch flag</summary>

![A fictional flag comparison shows 42 tokens per second at 16384 and no speed at 32768. The second group has zero successful runs out of one.](media/compare-context.png)

</details>

The 16K attempt succeeded. Select the **32768** group to see why its speed is blank. In this example, the run ended with **Out of memory**.

## Compare llama.cpp and Basalt

If you have only one engine logged, open a run and choose **Repeat on another engine**. Context Rex copies the machine, model, quantization, prompt, context, cache state, experiment and tags. It leaves engine-specific settings and results blank. Enter the second engine and measurements. With the same named machine and model and a different engine, **Save & compare** opens the two-engine chart. This works with any pair of engine names.

If both engines have comparable successful runs, open one and choose **Compare 2 engines**. The number in the button reflects how many engines qualify. The shortcut uses that engine as the baseline and includes all engines with comparable measurements for the same model and machine. **Compare 2 machines** works the same way with the engine fixed. Both shortcuts favor measurements at the selected run’s context limit. Check quantization, prompt, cache, and other settings on the chart.

To select specific engines on the dashboard, follow these steps.

1. On **Overview**, open **All machines**, check one machine and choose **Apply**.
2. Open **All engines**, check **llama.cpp** and **Basalt**, then choose **Apply**.
3. Above **Performance by context**, choose the same model and the metric you want to compare. The model list prioritizes coverage of that metric. A model with results from only one engine stays available.
4. Match the prompt, quantization and cache state with **Filters**. When a single model is plotted, **Check conditions** highlights variation or incomplete labels in the actual chart samples. Select a flagged field to open its filter. Check settings and output length manually as well.
5. Hover over a context to read the medians and sample sizes. With the plot focused, use **Left**, **Right**, **Home** or **End**. Click the plot or press **Enter** to open the table at that context. **Esc** hides the readout.

Use the same steps with one engine and multiple machines to compare hardware. With both menus set to multiple items, color identifies the engine and line patterns distinguish machines and models. An unfiltered menu pools all its values, including blank names. Long lists have a search field. **Select matches** adds matching choices without clearing previously checked names. **Select all** compares the named choices individually. **Reset → Apply** pools them again. Names are matched exactly.

### Reading the chart

- Each point is the median of successful runs with that metric and a known context limit. Context ticks are ordered categories, equally spaced even when token counts differ. Lines break at a context measured by another series but missing from this one. With just one context, labeled bars show the medians and sample counts.
- **View values** shows a table by context. Your first selection is the initial baseline for a single-model, two-engine comparison. Choose a different baseline in the table to recalculate the signed percentage changes at each context. An increase is positive even for a time or memory metric where lower is better. The percentage is omitted when the baseline is missing or zero. The sample count is shown as **n**. When coverage overlaps partially, **Shared contexts only** shows the rows with a measurement in every series.
- Choose an underlined median to open exactly its contributing runs. The selected measurement is visible in that history view. You can export those runs as CSV. A **Log run** shortcut on a missing cell preselects the model, machine, engine, context and relevant setup filters when that combination is unambiguous. Review the setup before saving.
- **Copy table** puts the visible comparison on your clipboard as a Markdown table, ready to paste into a chat or notes. It includes the series labels, medians, sample counts and changes from your chosen baseline. For a long comparison, **Copy page** copies only the current page. Review the series labels for machine names and other private details before sharing. Sample data stays out of this action.
- Up to four models are shown. During a comparison the chart prioritizes models with measurements from more selected engines, then more selected machines, then more samples. The model selector filters the entire dashboard. Filtering to one model also makes comparisons with many machines easier to read.

### Save a comparison

Open a comparison on **Overview**, or change the machine, engine, model, date range or metric. Choose **Saved views** below the heading, name the selection and choose **Save**. Reopening it uses your latest runs and keeps relative periods such as **Last 7 days** current. **Reset view** returns to the default Overview. Saved views live in the local display preferences, separate from the JSON backup. If these preferences are unavailable the app warns you that a view is saved only for the current session.

A saved launch command filter follows the exact command. Links from **Compare** also follow the selected setting or argument value, even after runs are edited, deleted or restored. If an older comparison link shows **Unavailable**, select the group in **Compare** again and replace your bookmark. For a launch command, choose the command in **Filters** and save the view again. You may also need to reselect values after importing JSON into a different database.

## Parallel workloads

Run your models in your own inference software. Context Rex records the results you enter. To see what changed when two requests ran at once, compare the same model alone and under load.

1. Give the runs a common experiment name. Record one result per request when your engine reports separate timings.
2. In **Log run → Settings & prompt text → Add setting**, enter **Concurrency** for the name. Use **1** for a request that ran alone and **2** for two simultaneous requests. Keep the spelling consistent.
3. Open **Compare** and choose **Group by → Setting · Concurrency**. Limit the comparison to one model, machine, engine and context. Select a group to inspect its runs.

Keep an aggregate rate for the whole workload separate from each request’s generation speed. You can use **Add measurement** with a name such as **Combined throughput (tok/s)** to record an aggregate rate.

## Overview filters

Use the machine, engine and date menus for a quick selection. **Filters** combines model, engine version, quantization, context limit, cache state, experiment, prompt, preset, tag, status and quality. Launch command and launch argument filters appear as you log them. For example, choose one model and one prompt to compare context lengths, or pick **Out of memory** to see failed attempts by engine.

Choose **Apply filters** to update totals, activity, charts and recent runs. Within a machine or engine selection, any checked name matches. Each run must also match every other filter. **View all runs** carries the selection into history, where you can compare or export those runs. Remove a filter with its **×** or choose **Clear filters** to keep the machine, engines, date and chart metric.

## Measurements

- Rates use tokens per second. Times use seconds. Enter memory in GB. Context limit and actual input length are separate. Missing values remain blank.
- Prompt speed can be calculated from processed tokens and prompt time. Generation speed can be calculated from output tokens and generation time. Explicitly entered rates take precedence. On edits, if changing a count or duration would leave a conflicting speed, Context Rex offers **Keep speed** or **Recalculate**. When the inputs no longer support calculation, **Clear speed** removes it. Cancel returns to the draft.
- **Paste log** previews one llama.cpp timing block, compact CLI result, server response, Basalt summary or request JSON. Basalt 0.8.0 compact server lines, native summaries and `--request-lines` output are supported. JSON timing fields shared by multiple engines use your selected engine. Check the preview before applying. Verify the engine and **Status** before saving, especially after an interrupted request. Formats vary between builds. Raw pasted logs are discarded. Unknown engines and formats still work through manual entry.
- Changing engines clears the previous preset label and engine version. Review existing settings before carrying them over. Applying a new log replaces the previous standard measurements, retaining context and manual custom entries. Editing an imported custom value makes it a manual entry. Review inherited prompt text if you change the prompt label.
- Engine duration, time to first token, time to first visible answer and total client wait have separate fields. Context Rex does not time requests or run models itself.
- Grouped charts summarize successful attempts with the chosen metric. Failures and warmups remain in history. Use the quality filter to restrict to passing answers. Match prompts, versions, cache state, settings and output length before drawing conclusions. Missing measurements can give each metric a different sample count.
- Chart metrics include generation and prompt speed, first token and first visible text, prompt, generation, engine, load and total times, and peak RAM and VRAM. Counts and date filters use UTC days. Timestamps display in local time.

[Back to guide topics](#context-rex-user-guide) · [Read the chart](#reading-the-chart) · [Find a saved flag](#find-a-saved-flag)

## Troubleshooting

**I can’t find the sample menu.** The [sample comparison](#try-the-built-in-comparison) appears on an unfiltered Overview with no saved runs. If your journal already has results, try the [comparison steps for saved runs](#compare-llamacpp-and-basalt).

**I see Save run instead of Save & compare.** Open a saved run with a named machine, model and engine. Use **Repeat on another engine**, keep the machine and model, then select a different engine. To see two bars side by side, both runs need **Success**, the same context limit and a measurement for the same metric.

**A run is missing from the chart.** Find it in **All runs** and check the status, context limit and selected measurement. A warmup or failed attempt stays in history. Check the date range, machine and engine selections as well as [Overview filters](#overview-filters).

**Paste log missed a value.** Choose the engine first. Paste one llama.cpp or Basalt timing summary at a time. If a server log contains several requests, select the lines for just one. Context Rex doesn’t import `llama-bench` results tables in v0.1.0. Enter those measurements by hand and leave unknown values blank. [See how imported measurements work](#measurements).

**Recording a series of runs?** In a measurement field, press **Enter** to save the run and keep your setup. Change the context limit or another setting, enter the next result and repeat. Use **Ctrl+Enter** for the final run to save and close.

**Choose backup won’t open my SQLite copy.** This picker accepts JSON. Follow the [SQLite recovery steps](#recovering-a-sqlite-copy) for a full database copy.

## Data and recovery

Open **Settings → Export data** to back up all runs, machine profiles, library entries, personal engine definitions, pins and notes. Save backups in a private location separate from the app. Both options are unencrypted. The built-in engine catalogs ship with Context Rex.

- **Save JSON backup** produces a portable history without Rex. Restoring it keeps the destination database’s existing companion, including name, appearance and earned growth. If the restored history has more runs, growth increases to match, up to 20. Context Rex tests the file by restoring it in a private temporary database before offering the download or replacing a previous backup. Leave free disk space for the temporary copy. If verification fails, your previous backup stays in place.
- **Save SQLite copy** preserves Rex with the complete database, including older records and large histories that cannot be exported as JSON. It includes committed changes even while the app is open. Context Rex checks the copy’s database structure, integrity and references between records. Choose a new filename ending in `.sqlite3`. Keep this file private, as it may also contain remnants of deleted data. See [Recovering a SQLite copy](#recovering-a-sqlite-copy).

Always choose an unused SQLite filename. Files ending in `-wal`, `-shm` or `-journal` can belong to an earlier database with that name. Keep them with the original database.

If you move or replace the active database while Context Rex is open, the app stops reading and writing data. Close the app. Check that the intended database and its matching files are in place, then reopen Context Rex.

### Recovering a JSON backup

**Settings → Choose backup** accepts trusted Context Rex and Benchlog JSON backups (versions 1–3) up to 512 MiB. The 16,777,216-character limit applies to a single record, such as a run, machine, engine with its custom definitions, prompt or preset. A library can span many records. Context Rex stages the records in private temporary storage and replaces your data in one transaction after confirmation. Unsafe flags, conflicting definitions or invalid IDs cause a rollback. If these affect an older history you still have open, use **Save SQLite copy** to preserve it.

If replacing records would also change unrelated local data through a database relationship, the restore stops and leaves your history intact.

After a successful restore the window reloads. Reopen any other windows before editing. This prevents an old edit or **Undo** from affecting a restored run with the same ID.

### Recovering a SQLite copy

**Recovery replaces your current history and Rex with the ones in the backup.** Newer runs stay in the files you set aside. **Settings → Choose backup** accepts JSON only. To recover a SQLite copy on Linux Mint, use the file manager.

1. **Close Context Rex.** Close all its windows and any other program using the database. On a new installation, complete first launch once, then close the app.
2. **Find your data folder.** In the file manager, press **Ctrl+L**, enter `~/.local/share/benchlog/data/` and press **Enter**. If you use a custom `XDG_DATA_HOME`, open `benchlog/data/` inside it. If `benchlog.sqlite3` is missing, stop and check your Linux account and data folder.
3. **Prepare a working copy.** Use a trusted file you made with **Save SQLite copy** or an automatic safety copy named `before-restore-*.sqlite3` or `before-upgrade-*.sqlite3` in the data folder. Copy it into a new, empty private folder outside the data folder. Name the duplicate exactly `benchlog.sqlite3`. Keep the original backup untouched.
4. **Set aside your current history.** Select the current `benchlog.sqlite3` in the data folder along with any files below that exist. Move them together into a second empty private folder called **Previous history**. Keep their names unchanged.
   - `benchlog.sqlite3-wal`
   - `benchlog.sqlite3-shm`
   - `benchlog.sqlite3-journal`
5. **Put the working copy in place.** Move the duplicate from step 3 into the data folder. If asked to overwrite anything, cancel and check step 4. Never mix files from different histories.
6. **Reopen Context Rex.** Check **All runs**, **Library** and **Rex** before adding or editing anything. Keep **Previous history** until you’re sure you have the right data.

**To undo recovery**, close Context Rex and any other program using the database. Move the replacement database and any matching files listed in step 4 together into a different empty folder. Move the entire **Previous history** set back into the data folder, then reopen Context Rex and check your history.

### Exporting results

- **Export share-safe CSV** includes standard measurements, run IDs, timestamps, model and engine labels, version, quantization, status, quality and cache state. Machine names become numbered aliases within each file. Review labels and timestamps before sharing.
- **Review private export → Export complete CSV** includes machine names, hardware, custom fields, notes, settings, commands and argument values. Only the dedicated prompt text field is omitted. Other fields can still contain prompts, credentials or private paths. Use JSON backups for recovery.

[Back to guide topics](#context-rex-user-guide) · [Meet Rex](README.md#meet-rex) · [Beta feedback](README.md#help-test-the-beta)
