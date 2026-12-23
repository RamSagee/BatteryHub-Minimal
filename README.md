# BatteryHub Minimal

A lightweight Windows taskbar monitor for wireless peripheral battery levels.

## Usage

- Run `BatteryHub.exe` to start the background battery monitor.
- Run `Settings.bat` to open settings for an already running instance.
- The portable package does not require installation.

## Build

The GitHub Actions workflow extracts the pinned source archive, applies the maintained battery-only patches, builds with MSVC, and publishes a portable package containing only the application, settings launcher, and license files.

The build workflow is located at `.github/workflows/build.yml`.

## Scope

This repository is limited to peripheral battery monitoring. The Windows build does not package the original project's optional dashboard, battery-history viewer, or other desktop extras.

The upstream project is distributed under GPL-3.0. See [LICENSE](LICENSE).
