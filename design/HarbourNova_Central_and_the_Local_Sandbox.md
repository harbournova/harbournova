<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# HN Central and the Local Sandbox

*Finding a working example, changing it safely and checking exactly what the program produced in VS Code and VSCodium.*

**Developer overview — December 19, 2026**

The shortest route from an installed HarbourNova extension to a checked result starts with **A console greeting**. The example has a complete build definition, a source file, a short README and an expected output file. It can tell you three things independently. Did the program build? Did it finish normally? Did it print the expected text?

HN Central provides the starting point. The Local Sandbox manages the example, builds it with the HarbourNova toolset and records the outcome. The two tools share navigation but leave the decision to build and run with the developer.

This walkthrough uses the examples and controls in the HarbourNova development extension. It assumes an installed matching toolset. The public design repository contains the articles and does not install the extension or SDK.

## Opening the tools

Open a local folder you trust or a saved, trusted `.code-workspace`. For ordinary integrated application development use the saved workspace with its HN workspace configuration. The Sandbox can use its own examples without an ordinary application project.

| In the editor | What it does |
| --- | --- |
| `<HN Central>` in the status bar | Opens or reveals Central. Click it again while Central has focus to close that tab. |
| **HarbourNova: Open HN Central** | Reveals Central through the Command Palette even when the shortcut is hidden. |
| **HarbourNova: Open Local Sandbox** | Opens the example panel directly. |
| **HarbourNova: Stop Sandbox** | Requests cancellation of the active Sandbox operation. |

In a trusted folder Central checks the selected native `hnmake` and its capabilities. The matching installation manifest identifies the SDK. A Windows MSVC configuration also needs its native tools directory. Passing the check establishes that the selected tool can answer. The first real build still has to find the compiler, headers, runtime, dependencies and linker.

The Sandbox uses a separate working folder for execution. The program and native tools run with the permissions of the account that launches them. **Review unfamiliar source and build definitions before compiling or running an imported example.**

## First run, with a known answer

1. Open **Home** in Central. Choose **Open in Sandbox** for **A console greeting**. This selects the installed example. It does not start a build.
2. In **HarbourNova Examples**, open **README** and then **Open Main.hnp**. The distributed source is read-only.
3. Select a compatible **Build target** and **Profile**. Choose **Captured** as the run mode.
4. Choose **View Expected Output**. For this example the ordinary file is `expected.txt`.
5. Choose **Run**. Inspect the terminal and **Results**, including the exit code and the comparison.

The essential program in `Main.hnp` is short.

```harbour
function Main()
hn_OutputLine("Hello from HarbourNova")

return NULL
```

The expected standard output is one line containing `Hello from HarbourNova`, followed by its line ending. A complete successful run reports exit code 0 and a passed comparison. An empty **Latest run files** folder is normal here. This program writes to the console.

### A deliberate comparison failure

Choose **Copy to Personal Examples** and open the copy's `Main.hnp`. Change just the output line.

```harbour
hn_OutputLine("Hello from the Local Sandbox")
```

Run again in Captured mode. The compiler has valid source. The program can exit with code 0. **Output mismatch** is the correct comparison because the saved expectation still contains the old greeting.

Choose **Edit Expected Output**. If the new text is intentional, replace the saved line, retaining its final newline. Save and run again. The expected sequence is as follows.

| Check | Build and process | Comparison |
| --- | --- | --- |
| Original greeting | Successful build or verified reuse, exit 0 | Passed |
| Personal copy after changing the program | Successful build, exit 0 | Failed |
| Same copy after updating the expected text | Successful execution, exit 0 | Passed |

Changing the expected file acknowledges a new requirement. It should never be an automatic consequence of observing different output. **Clear history** removes recorded sessions without changing the expectation.

## A second example with a real dependency

Select **Array totals across projects** under **Getting started**, subcategory **Arrays**. This example uses an application target called `Example:app` and a static library target called `Prices:library`. The workspace records the dependency. The application passes three Integers to the library function `TotalPrices()`.

```harbour
function Main()
local l_aiPrices Array := {10,20,30}
local l_iTotal   Integer

l_iTotal := TotalPrices(l_aiPrices)
hn_OutputLine("Total: "+hn_ValueToText(l_iTotal))

return NULL
```

The expected line is `Total: 60`. Open the library source and follow the addition in its `for each` loop. This is a useful way to check the boundary between a calling project and a separately compiled implementation.

Make a personal copy. Change 30 to 35 in the Array and run again. The new line should be `Total: 65`. Restore 30 and check the original result before trying the next experiment.

The example includes a CSV file showing the same prices and an embedded `Units.txt` resource. The code above reads the literal Array. Editing a staged copy of the CSV cannot change the sum. A subsequent run stages fresh inputs. This is an easy way to distinguish a file available to a program from one the program actually reads.

For a debugger exercise, place a breakpoint in the library's accumulation loop. Choose a debug-capable profile and **Debug**. Follow the running total through 10, 30 and 60 with the original input, then return to the application. Debugger inspection and captured-output comparison serve different purposes. Run in Captured mode afterwards for the comparison.

## How an example is stored

An example is a small HN project or group of projects. Its catalog information and build instructions have different owners.

| File or location | Purpose |
| --- | --- |
| `example.json` | Permanent identity, title, category, description, revision, compatibility and presentation information |
| `*.hnworkspace.json` | HN projects participating in the example |
| `*.hnproject.json` | Sources, targets, dependencies, profiles, resources and run expectations |
| `Main.hnp`, additional `.hnp` and `.hnh` files | Executable HN source and included declarations |
| `README.md` | Purpose, prerequisites and suggested changes |
| `data/` and `resources/` when present | Maintained inputs and resources |
| Build and run folders | Generated products or staged working files, kept apart from the maintained source |

A single-file example still has an HN build context. A saved editor workspace tells the editor which folders and settings to use. An HN workspace tells the build system which projects belong together. Opening an example does not silently replace the ordinary application's active project or profile.

Choose **New Personal Example** to create a starter. Use **Properties** for the title, category, subcategory, description and location. **New File** can add a helper source or a path such as `data/sample.txt`. Verify that the project's fileset selects the new source. A file appearing in the directory alone does not make it a compiler input. **Configure** opens the project or workspace editor. Use **Reload** after editing the library outside the panel.

## What Compile, Run and Debug actually do

| Action | Effect |
| --- | --- |
| **Compile** | Performs an incremental build through linking without starting the program. |
| **Run** | Saves relevant edits and checks whether a current successful build can be used. Builds when necessary and then executes. |
| **Debug** | Uses a suitable debug profile and the installed debugger. A custom profile needs the appropriate symbols and matching debugger support. |
| **Rebuild** | Forces a fresh build of managed products for the selection. |
| **Clean** | Removes managed products for the selection. Keeps example source and expected results. |
| **Stop Sandbox** | Requests cancellation. Wait for the active session to finish before starting another. |

The automatic profile choice prefers a release profile for ordinary runs and a debug profile for debugging. One Sandbox session is active at a time in an editor instance. A running example can still use multiple Tasks when its target supports them.

A personal example's dirty files are saved for the operation. Unrelated open applications are outside this save. A cancelled or failed save prevents execution. A previous executable must not run as though it represented a failed edit.

An unchanged Run can reuse a verified successful build when the selected inputs, project graph, tools and retained products still agree. An output mismatch does not mean compilation failed. In contrast, cleaning the products or changing the selected toolchain can require another build.

## Captured, Interactive and expected output

Captured mode records standard output, standard error, runtime diagnostics, duration and exit status, subject to the available capture limits. Choose **Interactive** for keyboard input in the integrated terminal. Interactive and debug sessions do not claim a captured-text comparison.

To add a comparison to a personal target, create `expected.txt` beside the relevant project file. Merge these properties into the target's existing `run` object. Retain its other settings, especially arguments and working directory.

```json
{
  "expected_exit": 0,
  "expected_stdout": "expected.txt",
  "stdout_mode": "utf8_lf"
}
```

The path is relative to the project. `utf8_lf` treats CRLF and CR line endings as LF. It does not make a missing final newline, an extra blank line or a changed space disappear. A platform-specific sibling such as `expected.linux-x64-gcc.txt` or `expected.win32-x64-msvc64.txt` takes precedence on its matching platform. Use the panel's expected-output action to see which file it selected.

An example can check only its exit code. An example with no saved expectation can run successfully without verifying its text. Keep that distinction when publishing a comparison.

## Finding an example again

The five filters are **Source**, **Title**, **Category**, **Tags** and **Description**. The source selector offers All, HarbourNova and Personal. Text fields match case-insensitive substrings. All terms in a field and all populated fields must match. Category includes subcategory.

Try these against the two distributed examples with **Source** set to HarbourNova.

| Title | Category | Description | Selection |
| --- | --- | --- | --- |
| `greet con` | `started` | `print` | A console greeting |
| `projects array` | `arrays` | `static` | Array totals across projects |
| `greeting` | `arrays` | Empty | Neither example |

Empty fields impose no condition. Use **Clear filters** before investigating a missing entry. The catalog searches descriptive information. For a search through statements in source files, use the editor's source search.

All tags belong to the user. Choose **Edit Tags** to add `For Demo` to an official example without changing its source. **Manage Tags** lets you rename the label or remove an unused one. Tag assignments follow the permanent example identifier. A personal copy has its own identifier, so the original and the experiment remain distinguishable even if their titles are identical. Tags stay outside shared example archives.

**Reload** rescans local files. **Refresh Official Library** requests an update to the distributed examples. If it fails, the existing local library remains available. This action is separate from Central's news check.

## Reviewing a result or sharing a failure

Use **Stages and diagnostics** to find the first unsuccessful stage. Preprocessing, HN compilation, semantic checks, native build, launch, execution and comparison can have different outcomes. A later stage may never have run. Check the selected target and profile, elapsed time, tool identity and actual output in the session record.

**Latest run files** opens the most recent execution folder. **Latest build folder** opens the most recent retained successful build. Both shortcuts still point to the latest folders when an older result is selected. Preserve a generated file you need before starting the next run.

Choose **Share Example** to package the sources and their build context. Choose **Report Issue** to add a selected result and expected versus actual behavior. If the input has changed, rerun to obtain a matching record or explicitly identify the older evidence. **Preview ZIP** shows the proposed contents. Review paths, diagnostic text and redistribution rights for any optional local packages. Saving the archive leaves it on the local computer.

**Import ZIP** previews the contents and, after confirmation, creates a new Personal Example. It never replaces the original or starts a program automatically. Reimporting the same archive gives another distinct copy.

## Central, settings and news

**Home** offers the first runnable step and access to the other panels. **Learn** and **Documentation** include installed reading. **Find hn_OutputLine in API Explorer** queries the configured local catalog. A missing entry can indicate a catalog mismatch even if the compiler accepts the function. Check the installed versions before changing working HN code.

The shortcut settings in Central have User and Workspace scopes. A workspace override wins. Choose **Reset override** to inherit the user setting again. **Central only** clears the other three shortcut choices at the selected scope. It leaves the commands available. The editor's own status bar visibility settings can also hide a shortcut.

| Setting under `harbournova.` | Practical use |
| --- | --- |
| `hnmakeExecutable`, `hnmakeManifest`, `hnmakeMsvcDirectory` | Identify the native build tool, matching manifest and applicable Windows tool directory. |
| `sandboxOnly` | Reserve a saved editor workspace for examples without ordinary application commands. |
| `sandboxHome`, `sandboxPersonal` | Select absolute storage paths. Default Sandbox storage is under `HarbourNova/Sandbox` in the user's home directory. |
| `sandboxWorkspaceTags` | Use separate tags for the open folder or saved workspace. |
| `sandboxHistoryCount`, `sandboxHistoryBytes` | Limit per-example history. Defaults are ten entries and 4 MiB. |

Under **Advanced**, **Choose temporary toolchain** lets the Sandbox use another matching local installation with a separate build cache. **Restore workspace toolchain** or close the Sandbox to end the override. The workspace settings remain intact.

**News & releases** separates installed notes from the public feed. **Get Latest News from HarbourNova.org** is the explicit network action for news. Opening Central and building an example do not poll the feed. The extension checks the response before replacing its cached articles. A failed check leaves the previous list available. Read markers follow article IDs. Opening a story uses the external browser.

Checking news does not install an extension, change an SDK, refresh the example collection or edit an application. When reproducing a result, use the tool and profile recorded for that session.

## Related reading

[HN Web Foundation](HarbourNova_Web_Foundation.md) · [Build toolset and editor integration](HarbourNova_Build_Toolset_Developer_Overview.md) · [HNTest](HarbourNova_HNTest_Developer_Overview.md) · [Application Coding Standard](HarbourNova_Application_Coding_Standard.md)
