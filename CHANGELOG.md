# Changelog

## 0.3.4

- Dependencies updated.

## 0.3.3

- On Windows the plugin needs no Visual C++ Redistributable any more: the C runtime is built into it.
- On Windows the folder you return to after closing a repository is written the Windows way (`C:\Users\...`), where it came out half with forward slashes.
- Dependencies updated.

## 0.3.2

- A file or branch with a bracket in its name can be entered, staged and checked out, and Enter on the commit message no longer adds backslashes to it.
- Needs sicompass 0.2.4.
- Intel macs are not built any more.

## 0.3.1

- Maintenance release. Nothing changes in the plugin itself.

## 0.3.0

Git Client is a program of its own now, instead of a sandboxed WebAssembly component.
Sicompass starts it and talks to it, one per tab, and it runs with your rights, so
its entry in the Store says what it does before you install it, and installing it is
your approval.

- It runs your `git`, found on your `PATH` or in `~/.local/bin`. Fetch, pull and push still run in the background.
- One build for each of Linux (x86_64 and arm64, static), macOS (Apple Silicon and
  Intel) and Windows.
- Needs a Sicompass that runs plugin programs. An older Sicompass keeps the 0.2
  version it has.
