# Installing the tool (a task for the user, never for the agent)

This skill does **not** install anything. It never downloads an archive, never runs a package
manager (`pip`, `cargo`, `npm`), never pulls or starts a container image, and never fetches a
script to run. Installing software is the user's decision and the user's action.

Check what is already there, read-only: `retp --version` (and `retp-conformance --version`). A
version below 0.3.0 has no server catalogue, one below 0.4.0 sends no extra header and has no
`push --plan`; see the table in `SKILL.md`.

If the tool is missing or too old, tell the user so and point them to the project's own
installation documentation:

- the README and the `docs/` folder of
  [retp](https://github.com/geosiris-technologies/retp) (command line, Python package, MCP
  server, container image), and its
  [releases](https://github.com/geosiris-technologies/retp/releases) page.

Then wait. Once the user says it is installed, run `retp --version` and continue. This skill
follows retp 0.4.0.

Facts worth telling the user, because they decide which build to install:

- `download-epc` writes arrays only in a build with HDF5; without it, it refuses and says so
  (`--no-arrays` still works).
- `retp mcp` needs a build with the `mcp` feature.
- `retp-conformance` is a separate program from `retp`.
