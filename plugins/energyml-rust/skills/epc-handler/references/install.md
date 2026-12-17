# Installing the tool (a task for the user, never for the agent)

This skill does **not** install anything. It never downloads an archive, never runs a package
manager (`pip`, `cargo`, `npm`), never pulls or starts a container image, and never fetches a
script to run. Installing software is the user's decision and the user's action.

Check what is already there, read-only: `energyml --version`, `python -c "import energyml.rust"`
(in the environment the user works in), `energyml-mcp --help`.

If the tool is missing, tell the user so and point them to the project's own installation
documentation:

- the README and the `docs/` folder of
  [energyml-rust](https://github.com/geosiris-technologies/energyml-rust) (command line, Python
  package, MCP server, container image), and its
  [releases](https://github.com/geosiris-technologies/energyml-rust/releases) page;
- the project's `docs/getting-started.md` for the choice between the ways to install it.

Then wait. Once the user says it is installed, run `energyml --version` and continue. This
skill follows energyml-rust 0.4.0; an older install lacks some commands (see the table in
`SKILL.md`).

Facts worth telling the user, because they decide which build to install:

- Array reads (geometry, exports, `arrays --values`, `series`, `wells`) need a build with HDF5.
  A build without it refuses array reads by name ("no support for `application/x-hdf5`"): the
  data is not missing, the means to read it is.
- `profile --png` and `view draw --png` need a build with the `png` feature (`--svg` works
  everywhere).
- The MCP server `energyml-mcp` is a separate program from the `energyml` command.

If the user wants a second opinion on which way fits, the project documentation above is the
authority, not this skill.
