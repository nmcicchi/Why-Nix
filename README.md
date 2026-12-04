# Why Nix Solves All My Problems

Presentation slides and assets introducing the Nix ecosystem, how NixOS differs from traditional Linux distributions, trade-offs to expect, and real-world configuration examples.

## Overview

The presentation covers:

1. **The Nix Ecosystem:** Breakdown of the Nix package manager, the Nix expression language, `nixpkgs` (100k+ packages), and NixOS.
2. **Nixpkgs Scale:** Visual comparison of `nixpkgs` repository size and freshness against other major open-source repositories.
3. **Nix on Non-Nix Systems:** Using Nix as a standalone package manager for ephemeral shells (`nix shell`) and isolated `/nix/store` dependencies without dependency conflicts.
4. **Traditional Distros vs. NixOS:** Contrasting imperative package management, state drift, and fragile upgrades against declarative `configuration.nix` builds and atomic rollbacks.
5. **Pros & Cons:** Modularity, cross-platform parity (Linux/macOS), and Flake lockfiles vs. the functional learning curve, non-standard FHS layout (`nix-ld` / `steam-run`), and `/nix/store` disk usage.
6. **Practical Use Cases & Examples:**
   * Ephemeral developer environments (`pkgs.mkShell` / `nix develop`)
   * Multi-machine configuration sharing and Home Manager
   * Declarative server/container deployment (`virtualisation.oci-containers` with Podman)

## Repository Contents

* `nix_nixos_presentation_deck.md` — Source slide deck written in [Marp](https://marp.app/) Markdown (`gaia` theme).
* `map_repo_size_fresh.svg` — Repository size/freshness comparison chart (baseline).
* `map_repo_size_fresh_with_nixpkgs.svg` — Repository size/freshness comparison chart highlighting `nixpkgs`.

## Viewing & Building the Slides

### View in Browser
If an exported HTML file is included in the repo, open it directly in any modern web browser. While viewing:
* **`ArrowLeft` / `ArrowRight` / `Space`** — Navigate slides and fragments
* **`F`** — Toggle fullscreen
* **`O`** — Toggle slide overview grid
* **`P`** — Open presenter view (notes, timer, next-slide preview)

### Build from Markdown with Marp CLI
To regenerate the HTML or export a PDF from `nix_nixos_presentation_deck.md`:

```sh
# Render standalone HTML
marp nix_nixos_presentation_deck.md -o index.html

# Or export to PDF
marp nix_nixos_presentation_deck.md --pdf -o slides.pdf
```

*(If you have Nix installed, you can run Marp ephemerally without installing it globally via `nix shell nixpkgs#marp-cli`.)*

## Additional Resources

* [NixOS Official Website](https://nixos.org)
* [NixOS Wiki](https://wiki.nixos.org)