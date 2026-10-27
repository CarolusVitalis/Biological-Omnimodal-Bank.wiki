## SBOL

`GET /api/studies/{id}/sbol` returns SBOL 2.3: one Experiment per Study, one ExperimentalData per Assay with the raw file as an Attachment (URL, size, SHA-256), and one Collection per sample holding one Implementation per strain whose `built` is the strain's IRI. SBOL 2.3 is used because the designs BOB references live in SBOL 2 stores such as synbiohub.org. A published study's version number is the SBOL `version` of every object, so each version has its own IRIs. Authors and license travel as `dcterms:creator` and `dcterms:license` on the Experiment, which SynBioHub displays.

## ISA-JSON and RO-Crate

`GET /api/studies/{id}/isa` returns the study alone as ISA-JSON, and `GET /api/investigations/{id}/isa` the whole investigation for its members. Each assay is a process that executes a plate-reader protocol on the study's samples and produces the raw file, with ontology terms from OBI and EDAM; the study's authors are its people.

`GET /api/studies/{id}/ro-crate` returns the study as one zip: an RO-Crate 1.2 following the ISA RO-Crate profile, holding the raw files, the ISA-JSON and SBOL documents, and `ro-crate-metadata.json`. Like every export, it takes `?version=n`.

## SynBioHub

Sign in to a SynBioHub under Account settings. BOB keeps the token SynBioHub returns, encrypted with a key derived from its secret key, and never stores the SynBioHub password; changing `BOB_SECRET_KEY` signs everyone out of SynBioHub. synbiohub.org asks for a sign-in even to read public designs.

- **Designs:** the search button on each sample component finds designs by name or ID, or looks up a pasted IRI, and fills in the IRI and name.
- **Studies:** "SynBioHub…" on a study sends its SBOL to your account, into a collection of its own (a published study as its current version, a private one as draft version 0) or into one of your existing collections. SynBioHub refuses to overwrite an earlier upload unless you choose to replace it.

## Workbooks and other apps

A study can import an Excel-to-SBOL Assay workbook with one plate-reader file per assay (`POST /api/studies/{id}/workbook`, or "Import" on the study page). Each plate becomes an assay read by the chosen mapping, and its wells are laid out as the workbook's `sample` sheet says.

- **Designs into parts.** Each sample design becomes a sample. BOB reads the design from SynBioHub and records what it is made of: the design link, its medium, its host strain, its plasmids, and its supplements with their concentrations as amounts. The parts are kept with the design's versioned IRI, so a later edit on SynBioHub does not change the study. Private designs are read with a SynBioHub token: one sent with the request (`synbiohub_token`, with `synbiohub_instance` or `synbiohub_collection` naming its SynBioHub), used for that request and never stored, or else the user's own SynBioHub sign-in. BOB reads only from the SynBioHubs in `BOB_SYNBIOHUB_INSTANCES`. A design it cannot read keeps only its link, and the import says why.
- **Signals.** The rows of the workbook's `signal` sheet name the plate's channels in the order the reader recorded them, with their descriptions and colors. When the counts differ, the import is refused. Without signal rows, the names in the plate file stay.
- **Plates and assays.** One plate file with one assay that has wells pairs by itself. Otherwise `plate_assays`, a JSON map from file name to assay ID, says which file holds which assay; BOB never pairs by order. Assays without a file are named in the warnings and can be imported once their files are ready.
- **Imports again.** An assay already imported from a workbook is replaced when its workbook assay ID comes again; in a published study that makes a new version and the earlier one stays readable. The same workbook with the same plate changes nothing.
- **Check first.** `POST /api/studies/{id}/workbook/check` takes the same fields and returns everything the import would do (the pairing, which plate channel gets which signal name, each sample's parts, new or replaced assays, problems, and warnings) without saving anything. The study page shows it before the import.

After the import, mark the medium-only and untransformed host control wells in BOB.

SynBioSuite can send its measurements to BOB through this path. Apps sign in with `POST /api/auth/token` (`email`, `password`, `app`), which returns an API token listed and revocable under Account settings; `GET /api/studies` lists the studies the user can add data to, and `GET /api/investigations` the investigations they can create studies in. The home page uses `GET /api/workspaces/{id}/overview` (counts and the most recently active studies) and `GET /api/published` (studies published on the server, readable by any signed-in user). Browser apps must be listed in `BOB_CORS_ORIGINS`, and a server that calls BOB by a container name must have that name in `BOB_ALLOWED_HOSTS`.
