# AGENTS.md

Flatpak packaging for [mpvQC](https://github.com/mpvqc/mpvQC). The `Justfile` drives everything; `just` lists recipes.

- `io.github.mpvqc.mpvQC.pypi.yml` is generated. Change pins in the `generate-flatpak-dependencies` recipe, then run
  it. Pins follow mpvQC's `pyproject.toml` at the tag the manifest pins.
- The `--target-platforms` Python version in that recipe follows the runtime's Python; bump both together.
- Library modules track flathub's `io.mpv.Mpv`. Diverge only for mpvQC needs, with the reason as a manifest comment.
- Before done: `just format`, `just lint-flatpak-manifest`; `just build-flatpak` when the manifest changes.
