# Reviewed Image

Reviewed Image can be run from source on Apple Silicon with mere.run 0.79.0 or later.
The signed catalog release is pending publication of the workflow-tools bundle.
Review NVIDIA’s non-commercial research and evaluation terms before accepting the Q6 download.

From a checkout of this repository, install the source package in a virtual environment.

```bash
python3 -m venv .venv-reviewed-image
source .venv-reviewed-image/bin/activate
python -m pip install ./packages/mere-workflow-tools
mere.run model pull image-nemotron-labs-30b-a3b-q6 --accept-model-license
mere.run model pull vision-chat-inkling-2-mini
mere-image "A red enamel kettle on a blue camping stove"
```

The default Nemotron checkpoint uses 6-bit routed experts and 8-bit dense projections. To use Q8, pull `image-nemotron-labs-30b-a3b-q8` with the same license flag and set `model` to that ID in the configuration below.

The plugin uses the installed native runtime and managed model IDs.
For a custom installation, save overrides in `~/.config/mere-image-compose/defaults.json`
(or under `$XDG_CONFIG_HOME`).
Each field is optional. The runtime field takes an executable path.

```json
{
  "runtime": "/path/to/mere.run",
  "model": "/path/to/nemotron-q6",
  "reviewer": "vision-chat-inkling-2-mini"
}
```

Use `mere-image-compose generate-reviewed --help` to see all options.
Explicit flags and the existing environment overrides take precedence over the saved settings.

Inkling sees the creative brief and the first render. If it accepts the image, generation ends.
If it requests a repair, Nemotron draws one new image from Inkling's standalone prompt.
Two fresh Inkling sessions compare the images in opposite orders. Each sees the original
brief and labeled images. Both must prefer the redraw with self-reported confidence of
at least 0.75 to replace the original. Ties, split votes, and lower confidence keep the original.

The command prints JSON with the path to `selected.png` and the run directory under `runs/`.
The directory contains the renders, prompts, replies, comparison sheets, and `result.json`.
Set `--output-dir` to choose a new directory, `--seed` for the first render, or
`--model` and `--reviewer` to override model IDs or paths. Use `MERE_RUN_EXECUTABLE`
to select a native binary outside your PATH. An incomplete image block gets up to two more
attempts with successive seeds. Other inference errors and invalid reviews exit with a
failed record. A successfully rendered original remains available.
