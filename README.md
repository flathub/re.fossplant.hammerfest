# `re.fossplant.hammerfest`

This repository tree contains a Flatpak manifest for the https://codeberg.org/marin-m/hammerfest-loader GUI

## Building locally

```bash
#!/bin/bash

# Make errors fatal, print commands
set -ex

# Install the required Flatpak runtime and SDK
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub --user org.gnome.Sdk//51 -y
flatpak install flathub --user org.gnome.Platform//51 -y

# Install Ruffle dependencies
flatpak install flathub --user org.freedesktop.Sdk.Extension.rust-stable//26.08 -y
flatpak install flathub --user org.freedesktop.Sdk.Extension.openjdk25//26.08 -y
flatpak install flathub --user org.freedesktop.Sdk.Extension.llvm23//26.08 -y

# Install flatpak-builder-lint
flatpak install flathub --user org.flatpak.Builder -y

# Build and install the Flathub package
rm -rf repo/ build/
flatpak-builder --install --repo=repo build re.fossplant.hammerfest.yaml --user -y \
    --compose-url-policy=full --mirror-screenshots-url=https://dl.flathub.org/media

# Run the Flathub linter
flatpak run --command=flatpak-builder-lint org.flatpak.Builder manifest re.fossplant.hammerfest.yaml
flatpak run --command=flatpak-builder-lint org.flatpak.Builder builddir build
flatpak run --command=flatpak-builder-lint org.flatpak.Builder repo repo

# Run the application
flatpak run --user re.fossplant.hammerfest || flatpak run --command=/bin/bash re.fossplant.hammerfest
```

## Utilities

These command will generate a `python3-modules.yaml` file that can serve as a template for specifying the dependencies into `re.fossplant.hammerfest.yaml`:

```bash
cd
git clone git@github.com:flatpak/flatpak-builder-tools.git
git clone ssh://git@codeberg.org/marin-m/hammerfest-loader.git

cd ~/flatpak-builder-tools/pip
uv sync --all-groups --frozen
source .venv/bin/activate

cd ~/hammerfest-loader/packaging/flatpak
~/flatpak-builder-tools/pip/flatpak-pip-generator --yaml --pyproject-file ~/hammerfest-loader/pyproject.toml --ignore-pkg pygobject
```
