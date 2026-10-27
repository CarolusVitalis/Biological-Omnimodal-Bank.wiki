## How the data is organized

- **Workspace** owns members (owner, editor, viewer), investigations, and private instrument mappings. Owners invite people by email; an invitation takes effect only when that person accepts it after signing in.
- **Investigation → Study → Assay** follow ISA. A Study is private to its Workspace until an owner publishes it (see Publishing).
- **Samples** belong to a Study. A sample links to strains, plasmids, inducers, supplements, or media by IRI, stored exactly as given, each with an optional amount and unit; a sample with several strains is a consortium. Amounts are written to ISA-JSON as sample characteristics and to SBOL as schema.org `PropertyValue` annotations on the sample, because SBOL's own measure needs a unit IRI and design concentrations come without one.
- **Assays** keep the raw file, the mapping version that read it, and the plate layout that places samples in wells.
- **Mappings** follow `bob-mapping/1` (see `bob/mappings/builtin/`). They are pure JSON, never code, and a saved version never changes. A mapping reads either an Excel workbook (`"format": "xlsx"`) or a delimited text export (`"format": "delimited"`, tab-separated when the file holds tabs, comma-separated otherwise). Gen5 lists every planned read, so a run stopped early ends in time points without readings; BOB leaves those out and says how many.

## Publishing

A workspace owner publishes a study with a license (CC BY 4.0 or CC0 1.0) and its authors in citation order (given and family name, optional ORCID iD and affiliation; authors need not have a BOB account). A published study can be read and downloaded by anyone with an account on the server; accounts are free, and requiring one keeps automated traffic off the server.

From then on, every saved change to the study creates a new version. The latest version is shown by default, and every earlier one stays readable at its own link (`#/study/<id>/v/<n>`), with its own SBOL and ISA-JSON downloads, so a result can always be checked against the data it came from. The API serves any version with `?version=n` on the study, sample, assay, layout, analysis, raw-file, and export routes.

A published study cannot be deleted, because readers may have cited it. An owner can withdraw it with a reason; readers who follow its link then see when and why it was withdrawn, and members keep full access. Its investigation and workspace cannot be deleted either.

## Analysis

Each workflow uses the control wells you mark. BOB never infers them from a name.

- **Growth curve:** the biomass channel, corrected against wells containing only medium.
- **Reporter trajectory:** the reporter uncorrected and corrected, shown separately.
- **Reporter per biomass:** the corrected reporter divided by the selected biomass proxy, with each reading paired by its own measurement time. It is a ratio, not a production rate or molecules per cell.
- **Mean over run:** the arithmetic mean of the retained readings, one number per sample.
- **Growth and production profiles:** a growth rate and a reporter production proxy, derived from an inverse model with Gaussian basis functions. These are population-level estimates from averaged wells.

Each result downloads as JSON along with its original file hash, its controls, and its method. Each figure downloads as a single SVG containing all its panels, and Mean over run as CSV. A figure recipe saves the selection for later reopening.

On the plot page:

- **Background correction** subtracts, at each time point, the mean of the control wells: medium-only wells for absorbance, untransformed host wells for fluorescence (medium if none are marked). Points at or below a chosen number of control standard deviations count as background and can be hidden.
- **Mean signal over run** averages the selected signal across the run for each well group, optionally per unit OD, and omits points whose OD is below a minimum. It summarizes a signal; it does not measure gene expression by itself.
