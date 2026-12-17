---
name: epc-handler
description: >-
  Read, check, analyse, export and write EnergyML data (RESQML, WITSML, PRODML) in EPC packages
  and their HDF5 files with the energyml-rust command line (`energyml`) and Python package
  (`energyml.rust`). Use it when the user says "what is in this EPC", "list the objects", "show
  me this object", "check this package", "is this EPC valid", "what is wrong with it", "export
  these surfaces to OBJ", "export to GeoJSON / CSV / VTK", "read the well logs", "the time
  series", "the properties of this grid", "the h5 file was renamed", "the arrays cannot be
  found", "rename the data file", "repair this package", "make a copy with only the wells",
  "extract these objects", "create an EPC from this CSV / GeoJSON", "add a CRS", "draw this well
  as a picture", "serve this EPC over MCP", or mentions a .epc or .h5 file, RESQML, WITSML,
  PRODML, an Energistics or EML object, a uuid of such an object, or installing energyml. Not for ETP servers (a wss:// URL,
  an eml:///dataspace(...) on a server, RDDMS, OSDU: use the retp plugin), not for formats
  energyml-rust does not read (SEG-Y, LAS, DLIS, ZMAP, Petrel or Eclipse files), and not for
  writing Rust code against the energyml crates (read their docs.rs pages instead).
---

# EnergyML packages through `energyml-rust`

An **EPC** is a zip of XML objects (RESQML, WITSML, PRODML, EML) plus relationship files; the
big numeric arrays live in an **HDF5 file beside it**, named inside the package by a relative
path. [`energyml-rust`](https://github.com/geosiris-technologies/energyml-rust) reads, checks,
exports and writes them through one library with three faces: the `energyml` command line, the
`energyml.rust` Python package, and `energyml-mcp`, a read-only MCP server. It is developed by
Geosiris and is not affiliated with or endorsed by Energistics or The Open Group.

The authority on options is the binary in front of you: run `energyml <command> --help` before
using an option you have not seen work. When the help and this skill disagree, the help wins.

## 1. First: which `energyml`, which version

Run `energyml --version` before anything else. This skill was written and tested against
**0.3.0** (release archive for Linux x86_64 and the PyPI wheel) and checked again against
**0.4.0** (release archive for Windows x86_64 and the PyPI wheel). Some things need a minimum
version or a build feature:

| Feature | Needs |
|---|---|
| every command of this skill (`list`, `check`, `show`, `arrays`, `h5`, `export`, `extract`, `rename`, `create`, ...) | 0.3.0 and 0.4.0 tested (0.4.0 has the same options as 0.3.0 on every one); the commands exist from 0.1.x but were not tested here |
| `energyml view` (pictures of a package: well locator, well sheet, along-well section, ...) | 0.4.0 |
| reading arrays (geometry, export, `arrays --values`, `series`, `wells`, `extract` copying arrays) | a build **with HDF5** (the project's installation documentation says which builds have it) |
| `energyml-mcp` (MCP server over one EPC) | 0.2.0; a separate program from `energyml`; see [references/mcp.md](references/mcp.md) |
| `profile --png`, `view draw --png` | a build with the `png` feature (`--svg` works everywhere) |
| `profile --fill`, `--hide-notes` | 0.1.1 |

A build without HDF5 refuses array reads **by name** ("no support for `application/x-hdf5`
(build with the `hdf5` feature)"): the data is not missing, the means to read it is. Say so and
tell the user that a build with HDF5 is needed (see the installation documentation).

### The tool is the user's to install

Use only what the machine already has, found without installing anything: `energyml --version`
and `python -c "import energyml.rust"` in the user's environment. If neither works, say so and
point the user to the installation documentation of energyml-rust (see
[references/install.md](references/install.md)). **Never install, download, pull or run
anything to get the tool**; wait until the user says it is installed.

Commands in this skill are written `energyml <command> ...`. If the user runs the tool through
a wrapper of their own (a container, an alias), they give you the exact command prefix; use it
as given.

## 7. Command line, Python or MCP

- **Command line** for anything one command answers; it prints, and it is what the user can
  rerun.
- **Python** (the installed `energyml-rust` package, `from energyml.rust.epc import Epc`) when the user
  wants numbers in numpy, a loop, a closure (`needs`, `copy_from`), or an object built from a
  dictionary. Run scripts with `python -I` from a folder of your own, never from inside the data
  folder. See [references/python.md](references/python.md).
- **MCP** (`energyml-mcp FILE.epc`) when the user wants Claude to browse one package across a
  conversation without shell commands; read-only, bounded answers. See
  [references/mcp.md](references/mcp.md).

## 8. Reading the output

- **stdout** carries results; **stderr** carries counts (`1303 object(s) in ...`), progress and
  warnings. `--log info` adds timings on stderr.
- **Exit codes**: `2` an error or a refusal (the message says which); `check` exits `1` when it
  finds errors; `h5` exits `1` when a data file is not found. Several commands **exit 0 having
  done nothing useful**: `export` and `geometry` with every representation refused, `extract
  --dry-run` of a selection that would be refused, `check` of a package whose `.h5` is gone.
  Always read the last lines.
- Writes print `[Warning] ... PropertyKind references ..., which is not in this package; no
  relationship was written` once per property: expected (catalogue kinds are not carried). Count
  them, do not list them.
- From 0.4.0, a read that took its arrays from another file than the one the package names
  ends with `warning: N dataset(s) read from X instead of the file they point at (the package
  names Y): another file in the package's folder`, and a `--h5` path that is not on disk gives
  `warning: --h5 X does not exist and is ignored`. Report both: the first means the package's
  data-file name is wrong (section 9).

## 9. Field notes (energyml 0.3.0 on the Lutetia reference model, checked again on 0.4.0)

- **Two versions of one uuid.** Lutetia holds `TriangulatedSetRepresentation` `0c53403a...`
  twice (`version_2/`). `show UUID` and Python `uri_of(UUID)` silently answer the unversioned
  one; ask for the other with its full URI (`uuid=...,version='2'`). A directory export writes
  both to the same file name, so **one overwrites the other** (8 written, 7 files): export
  that type to one file, or name it by URI.
- **`check` does not see a missing `.h5`**: with the data file deleted it still ends `0
  error(s)` and exits 0. `geometry` and `export` then refuse each object ("is in none of the 0
  candidate file(s)") and still exit 0. Run `energyml h5` first.
- **"The h5 was renamed."** A renamed `.h5` alone in the package's folder is found by itself
  (`[another file in the package's folder]`); one in another folder is `NOT FOUND`, and `--h5
  PATH` offers it for one command. To write the new name down, put copies of the `.epc` and the
  `.h5` side by side in a new folder and run `rename COPY.epc --from OLD.h5 --to NEW.h5`, then
  `--apply --out`: it works when `OLD.h5` no longer exists ("no file was found at ...; the
  package now names ... all the same") and rewrote all 738 pointers on Lutetia. Prefer it to
  `h5 --fix`, which left the 3 WITSML channel-data pointers on the old name (0.3.0 and 0.4.0,
  and Python `repair_arrays` in 0.4.0). A package names its
  data file by a bare name: the `.h5` must sit beside the `.epc`, not in a subfolder.
- **`create --recipe ... --plan` fails** on the Lutetia recipe (step `etages` cannot read the
  arrays an earlier step only planned) although `--out` plays it in 3.75 s. For a recipe, the
  plan is the write into a scratch folder, shown before anything is kept.
- **`extract`, `graph -o`, `view draw --svg`, Python `save_as` do not create the output
  folder** (`No such file or directory`, or `os error 3` on Windows); `export -o` does. Create
  it first.
- **`profile --png`** with a 0.3.0 or 0.4.0 archive exits 2 *after* writing the SVG;
  `view draw --png` (0.4.0) is refused before writing anything.
- **`check` on the published Lutetia packages** (written by an older energyml) gives 0.4.0's
  new house rule `house/provenance/activity-follows-its-template` as warnings: 79 on the clean
  package, which then reads `0 error(s), 79 warning(s)`. The same recipe played by 0.4.0
  gives none. Report them as house-rule warnings about the provenance records, not as defects
  of the geology.
- **Standalone `.xml` or `.json` objects are not read** by the command line (`not a zip`). In
  Python, `Epc.put` takes JSON text or a dictionary (not XML): a JSON object can be put into
  `Epc.create(...)` and saved as an EPC; an XML object outside a package cannot be read by
  0.3.0 or 0.4.0.
- `wells` leaves out a property whose value count does not match the frame and says why
  (`[left out]`); `export --properties` does the same for property time series stored as one
  dataset. Say so; do not compute them by hand.

## References

- [references/install.md](references/install.md) — what to tell the user when the tool is
  missing (the skill installs nothing).
- [references/reading.md](references/reading.md) — list, show, arrays, h5, geometry, properties,
  colours, tables, wells, series, graph, types; with output shapes.
- [references/checking-and-repairing.md](references/checking-and-repairing.md) — `check`
  sections and how to summarise them; `repair`, `h5 --fix`, `relabel`, a missing data file.
- [references/exporting.md](references/exporting.md) — formats, `--as`, metadata, properties,
  reprojection and its refusals, `profile`, `view` and `select`.
- [references/writing-and-creating.md](references/writing-and-creating.md) — extract, rename,
  create, import, recipes, `--into`, the safe sequence.
- [references/python.md](references/python.md) — `energyml.rust`: open, find, get, arrays,
  geometry, properties, check, needs, copy_from, put, save_as, rename.
- [references/mcp.md](references/mcp.md) — `energyml-mcp`: registering one package in Claude
  Code, tools, limits, refusals.
- [references/troubleshooting.md](references/troubleshooting.md) — symptoms and fixes, and what
  the upstream documentation says differently from the 0.3.0 binary.
- Upstream: `docs/cli.md`, `docs/cli-reference.md`, `docs/python.md`, `docs/mcp.md`,
  `docs/troubleshooting.md` in <https://github.com/geosiris-technologies/energyml-rust>.
