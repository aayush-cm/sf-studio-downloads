# SF Studio

A desktop IDE for Salesforce on Windows and Linux. Edit Apex, Lightning and Visualforce, press
Ctrl+S to save to your sandbox or developer org, use a real terminal, work with Git, and take
changes to production through a guided check first.

It also edits other projects, with suggestions, error checks, go to definition and rename for JavaScript,
TypeScript, Python, Java and C/C++. Each language is set up with one button when you first open such a file
(Java also needs JDK 21 or newer).

Run a file or project with one button, and see its tests in a panel: Jest, Vitest, pytest, unittest, JUnit and
CTest, with the tools your project already uses.

This repository holds only the installers. **[Download the latest version](https://github.com/aayush-cm/sf-studio-downloads/releases/latest)**

## You need

- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) (`sf`)
- [Node.js](https://nodejs.org) LTS
- [Git](https://git-scm.com)

SF Studio checks for these when it starts and tells you what is missing.

## Install on Windows

1. Download `SF-Studio-Setup-<version>.exe` from the latest release.
2. Run it. The installer is not signed yet, so Windows may show **"Windows protected your PC"**:
   click **More info**, then **Run anyway**.
3. It installs for your user only; no administrator rights are needed.

## Install on Linux (x86_64)

Ubuntu 22.04 or 24.04 are the targets. The Linux build is new and has had less testing than Windows.

**.deb (recommended)**

```bash
sudo apt install ./SF-Studio-<version>-amd64.deb
```

**AppImage**

```bash
chmod +x SF-Studio-<version>-x86_64.AppImage
./SF-Studio-<version>-x86_64.AppImage
```

- If it says `libfuse.so.2` is missing: `sudo apt install libfuse2` (Ubuntu 24.04: `libfuse2t64`).
- If it stops with a message about the sandbox (Ubuntu 24.04), use the .deb. Do not start it with
  `--no-sandbox`.

## Debugging

Set a breakpoint beside a line number and press **F5**. It works for JavaScript and TypeScript (Node.js), Python,
Java (JDK 21 or newer) and C/C++ (with `lldb-dap` or gdb 14 or newer). SF Studio asks before it downloads or installs
anything.

## Your Salesforce logins

SF Studio uses the logins of the Salesforce CLI, the same ones VS Code uses. It never asks for your
Salesforce password and copies no password or token.

- On first start it shows the orgs you are already logged into and asks before using any of them.
- To add one: **Orgs > Connect org** (you log in in your browser).
- Settings > Orgs chooses which logins SF Studio uses. Logging out (**Orgs > Log out**, or
  `sf org logout`) removes the login from VS Code and your terminals too.

## Updates

**Help > Check for updates** tells you when there is a newer version and opens this page.
Install it over the old one; your settings stay.

## Report a problem

Open an [issue](https://github.com/aayush-cm/sf-studio-downloads/issues) here. Say what you did,
what you expected, what happened, your system and the version. **Help > Show logs** opens the folder
with the log files.

Issues are public: never post passwords, tokens, org addresses, usernames or customer data, and
look through a log before you attach any of it.
