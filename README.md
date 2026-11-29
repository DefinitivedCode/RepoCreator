<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/branding/builder/exports/readme-banner-dark.png">
  <img src="docs/branding/builder/exports/readme-banner-light.png" alt="Repo Creator: A good place to start building." width="100%">
</picture>

<br>
<br>

![Status](https://img.shields.io/badge/status-pre--release-0F6E56?style=flat-square&labelColor=2C2C2A)
[![License](https://img.shields.io/badge/license-MIT-0F6E56?style=flat-square&labelColor=2C2C2A)](LICENSE)
![Stack](https://img.shields.io/badge/stack-Tauri%20%C2%B7%20React-0F6E56?style=flat-square&labelColor=2C2C2A)
![Platform](https://img.shields.io/badge/platform-Windows%20%C2%B7%20macOS-0F6E56?style=flat-square&labelColor=2C2C2A)

A desktop workspace for starting Git repositories and returning to the projects you already have. Choose a stack, review the files, and create locally. Publish to GitHub when you're ready.

[Download](https://github.com/DefinitivedCode/RepoCreator/releases) · [Getting started](#getting-started) · [Documentation](#documentation)

</div>

## Getting started

Requires Windows 11 (x64) or macOS 11+ (Apple Silicon or Intel), and Git.

[**Browse releases and download your build →**](https://github.com/DefinitivedCode/RepoCreator/releases)

Choose the package for your computer, read its release notes and compare its checksum with the included `SHA256SUMS.txt`.

| Your computer             | Package to choose                                |
| ------------------------- | ------------------------------------------------ |
| Windows 11 · x64          | **Setup EXE** for a per-user install, or **MSI** |
| macOS 11+ · Apple Silicon | **ARM64 DMG**, then drag the app to Applications |
| macOS 11+ · Intel         | **x64 DMG**, then drag the app to Applications   |

<details>
<summary>Which release asset? Installers, portable copies and source code</summary>

Full asset names start with `Repo-Creator-<version>-`. Match the ending:

- Windows setup: `windows-x64-unsigned-setup.exe`; MSI: `windows-x64-unsigned.msi`.
- Windows portable copy: `windows-x64-unsigned-portable.zip`. Extract the whole archive together.
- Apple Silicon: `macos-arm64-adhoc.dmg`; Intel: `macos-x64-adhoc.dmg`.
- Mac `.app.tar.gz` files are alternative application bundles. `.sig` files and `updater.json` support the updater; they aren't installers.
- GitHub's source-code archives are for development. Packaged apps need no Node.js, Rust or source checkout.

</details>

Windows packages are unsigned at the operating-system level. Mac builds are ad-hoc signed and **not notarized**. Both Mac architectures are built and checked in CI; physical Mac installation and launch testing remain outstanding. Read the [installation guide](docs/getting-started.md), [Mac guide](docs/macOS-testing.md) or [troubleshooting](docs/troubleshooting.md) for platform details.

**Updates on your terms.** Supported installed builds offer **Stable** and **Beta** in **Settings → Updates**. Beta includes prereleases; Stable waits for eligible stable releases. You choose when to download and restart. Windows in-app installation requires an NSIS/MSI installation; portable ZIP copies are replaced manually. Move Mac apps out of the DMG into a writable installed location before updating. [How updates work →](docs/updates.md)

### Your first project

1. Complete the first-run checklist for Git and your commit identity. You can revisit it from **Settings → Setup**.
2. Enter a project name and select a starting point such as **Experiment**.
3. Pick a save location and **On this computer**.
4. Inspect **Generated files** or open **Preview files**, then select **Create project**.

You get a new child folder and an initial Git commit. Existing destinations are protected. Git and a commit identity are required; GitHub CLI and sign-in are needed only for optional publishing. Windows also needs Microsoft Edge WebView2, which the installer can provide. [Full getting-started guide →](docs/getting-started.md)

### Build from source

Requires Node.js 22.18+ (in the supported Node 22 line), npm, stable Rust and the [development prerequisites](docs/development.md#prerequisites) for your platform.

```bash
git clone https://github.com/DefinitivedCode/RepoCreator.git
cd RepoCreator
npm ci
npm run desktop:dev
```

This opens the app in a development window. Checks and tests are in [Development](docs/development.md).

## Usage

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/overview-dark.png">
  <img src="docs/assets/overview-light.png" alt="New Project for Field Notes, with the Website starting point, three selected technologies and a local destination." width="1100">
</picture>

The screenshots show the redesigned interface of the **2.0.0** Windows build with a fictional Field Notes project and a fictional Git identity. A private folder path was replaced in the images; [how they were captured and edited](docs/assets/README.md). The [release notes](https://github.com/DefinitivedCode/RepoCreator/releases) list what is included in each download.

### From idea to first commit

| Create & configure                                                                                                                                     | Continue & check                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Get set up.** The first-run checklist shows what Git and your commit identity need. GitHub publishing is optional.                                   | **Return to a project.** The sidebar opens the Projects library, Presets and Settings. Import an existing Git repository to keep it in the library.    |
| **Create from one page.** Set the name, location and destination, then customize Project Files and AI Agents. GitHub publishing asks for confirmation. | **Inspect the workspace.** Check Git status, branch and technology evidence. Open a detected editor, terminal or other tool from the workspace header. |
| **Preview the result.** Search the generated-file tree and read the exact file contents and first-commit details.                                      | **Run when ready.** Review suggested commands, watch live output and revisit run history. Readiness shows findings and asks before a full check.       |
| **Reuse your choices.** Browse Built-in and Yours in Presets, or save your current starting point as a custom preset.                                  | **Prepare an AI handoff.** Edit and copy a prompt from Handoff without starting a model request.                                                       |

Selecting a technology describes your intended stack; it doesn't install a framework. AI configuration supports **Codex, Claude Code, GitHub Copilot, Cursor, Gemini CLI and OpenCode**. The tools themselves are optional.

<details>
<summary>Look inside New Project</summary>

Use the section index to move between Overview, Project Files and AI Agents on the same page. **Customize** opens the file or agent editor. In a narrower window, use **Back** to return to the recipe with your edits intact. Open **Preview files** if the result pane is tucked below the form. **Settings → General → Show advanced options by default** sets how much detail is expanded when space allows.

The retained screenshot below illustrates the earlier file editor.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/configuration-dark.png">
  <img src="docs/assets/configuration-light.png" alt="Advanced Project Files configuration for Field Notes, with README section choices beside the exact Markdown preview." width="1100">
</picture>

</details>

### Pick up where you left off

Your project library brings existing and newly created repositories into one place. Inspect Git status, open an editor or terminal, and keep the commands you use close to the project. Commands run when you choose **Run**, and **Run history** lets you revisit their output. **Plan with AI** opens the workspace's Handoff tab.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/workspace-dark.png">
  <img src="docs/assets/workspace-light.png" alt="Repo Creator 2.0.0: the Field Notes project workspace with a clean Git tree, the Readiness count and the Open in menu." width="1100">
</picture>

ANSI colours render as text styles, web addresses open only when chosen, and suggestions remain subject to review. [Console details and safety →](docs/project-workspace.md#run-and-stop) · [v2.0.0 release notes](docs/release-notes/2.0.0.md).

**Review the stack already in a project.** In Project Settings, **Detect technologies** reads bounded local files and shows evidence for each suggestion. Choose what to add, then save your project settings. Detection does not run scripts, install software or change project files.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/technology-detection-review-dark.png">
  <img src="docs/assets/technology-detection-review-light.png" alt="Repo Creator 2.0.0 reviewing technology suggestions from the fictional Field Notes project's manifests before adding them." width="1100">
</picture>

[Detection details and inspection limits →](docs/project-workspace.md#detect-technologies-from-project-files)

<details>
<summary>Project Readiness: useful findings before you run</summary>

Automatic inspection reads a bounded set of project files and locates tools. It reports **Ready**, **Needs attention**, **Not checked** or **Could not check**, with suggested fixes where possible. It doesn't install packages or apply fixes.

**Run full check** lists the programs and network checks before you approve them. Saved project commands are optional, reviewed separately and never selected automatically; running checks can be cancelled.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readiness-dark.png">
  <img src="docs/assets/readiness-light.png" alt="Real Readiness findings for the demo project: missing lockfile, missing .gitignore and uninstalled dependencies, each with a copyable suggested fix." width="1100">
</picture>

[Readiness details and safeguards →](docs/project-workspace.md#check-readiness)

</details>

[Explore the project workspace →](docs/project-workspace.md)

## Documentation

- **[Getting started](docs/getting-started.md)**: downloading and installing, first launch, checking Git and your commit identity, and creating a repository.
- **[macOS installation and testing](docs/macOS-testing.md)**: installing an ad-hoc signed Mac build and what has been tested on Macs.
- **[Project workspace](docs/project-workspace.md)**: the project library, commands and run history, technology detection and Readiness.
- **[Agent formats](docs/agent-formats.md)**: the coding-agent configuration files Repo Creator generates.
- **[Built-in updates](docs/updates.md)**: the Stable and Beta channels and how updates are installed.
- **[Troubleshooting](docs/troubleshooting.md)**: fixes for common install, Git and publishing problems.
- **[Development](docs/development.md)**: prerequisites, scripts, tests and CI coverage.
- **[Releases](docs/releases.md)**: how a release is prepared, checked and built.
- **[Release notes](docs/release-notes)**: notes for each version and the redesign draft; published notes are on [GitHub Releases](https://github.com/DefinitivedCode/RepoCreator/releases).
- **[Screenshots](docs/assets/README.md)**: how the screenshots were captured and exactly what was edited in them.
- **[All documentation](docs/README.md)**: the full index, including preparation reviews and design records.
- **[Contributing](CONTRIBUTING.md)**: how to propose changes. Report bugs and feature ideas through [GitHub Issues](https://github.com/DefinitivedCode/RepoCreator/issues).
- **[Security](SECURITY.md)**: how to report a vulnerability.

## Credits

- Made by [DefinitivedCode](https://github.com/DefinitivedCode) · [masonmau.com](https://masonmau.com)
- [Tauri](https://tauri.app): the desktop framework, by the Tauri Programme and contributors, under MIT or Apache-2.0.
- [React](https://react.dev): the interface, by Meta Platforms and contributors, under MIT.
- [highlight.js](https://highlightjs.org): syntax highlighting in file previews, by Ivan Sagalaev and contributors, under BSD-3-Clause.
- [react-markdown](https://github.com/remarkjs/react-markdown): Markdown rendering for release notes, by the remark contributors, under MIT.
- [Manrope](https://github.com/sharanda/manrope): the typeface in the Keystone logo and banner, by the Manrope Project Authors, under the SIL Open Font License 1.1.
- Every bundled package and its licence is listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## License

MIT. See [LICENSE](LICENSE).
