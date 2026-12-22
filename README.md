# MitoConcord — Windows downloads

## Version 0.15.9

Die Projektübersicht zeigt den tatsächlichen Dateinamen der geöffneten Projektdatei.

[Download und Änderungen 0.15.9](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/tag/v0.15.9)


## Version 0.15.8

Die große Demo enthält 100 synthetische Einzelprofile mit acht räumlich getrennten Teilnetzen und elf maximalen Cliquen.

[Download und Änderungen 0.15.8](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/tag/v0.15.8)


## Version 0.15.7

Demoprojekt mit 500 synthetischen Einzelprofilen und bis zu 18 sichtbare Profile je Seite in der Sequenzansicht. Das Handbuch wurde aktualisiert.

[Download und Änderungen 0.15.7](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/tag/v0.15.7)


## Version 0.15.6

Vollständige Probenliste ohne Seitenaufteilung und Kreisprofile ohne rechteckigen Fokusrahmen beim Anklicken und Ziehen.

[Download und Änderungen 0.15.6](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/tag/v0.15.6)


## Version 0.15.5

Gemeinsamer Mischungsvergleich: eine Mischung und ein oder mehrere Einzelprofile auswählen; Ergebnis, Sequenzansicht, Einzelbewertungen und Exporte direkt unter dem Formular.

[Download und Änderungen 0.15.5](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/tag/v0.15.5)


## Version 0.15.4

Profile direkt in der Ansicht anordnen: verbesserte konzentrische Kreisvorschau ohne rechteckige Fokusumrandung. Die redundante Profilreihenfolge entfällt.

[Download und Änderungen 0.15.4](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/tag/v0.15.4)


**Version 0.15.3:** Drag complete sequence rows or circular profile arcs, including coverage and calls. A full preview follows the pointer, other profiles move aside, and distant insertions support automatic scrolling; profiles are moved rather than swapped. Calls and position labels are again directly aligned, without detached position marks or long diagonal leaders. The current regional circle angle is retained. Project data, comparison direction and analytical results remain unchanged. Includes an updated German handbook.

**Version 0.15.2:** The circular sequence view shows only the chosen analysis region or view window, without the outer mitogenome scaffold. Drag profile names with a mouse or touch, or use Alt + arrow keys. Display order is shared across sequence, pair, alignment, reconstructed-sequence and mixture views; colours, pagination and SVG exports follow it. Project data, selection, comparison direction and analytical results remain unchanged. Includes an updated German handbook.

**Version 0.15.1:** Choose a saved analysis region: control region 16024–576, whole mitogenome 1–16569 or custom circular intervals. Complete imported profiles and coverage remain intact. Pair comparisons, tables, graphs, mixture assessments and position order follow that region; view windows do not change calculations. The circular view uses a fixed mitogenome scaffold and true reference-coordinate coverage, so CR coverage does not expand with call density or whole-genome selection. Sequencher coverage is imported without CR clipping. Multiple reports are reviewed and imported one at a time; each confirmation applies only to the displayed report, with an explicit skip option. Includes a fourth curated synthetic demo and an updated German handbook. Region-aware projects use schema 4 and require version 0.15.0 or later. Older projects retain their previous scope; coverage clipped by an older importer requires re-importing the original report.

**Version 0.14.1:** Consistent circular control-region ordering in detail tables, comparison exports and sequence views. Unlicensed demos start with sequence-string comparison and allow changes to their comparison settings. The historical rule is no longer selectable. Older projects using that rule open with a method explanation and preselected sequence-string comparison; reference confirmation is required before calculation. Original variants and scientific calculation rules are retained.

**Version 0.14.0:** Adds reference-aware positional comparison (variant-v1): actual rCRS bases, consistent IUPAC/reference handling, equivalent deletion notation, explicit unknown positions and insertion absence. Existing projects retain their saved method; select **Variant-based (positional)** in Settings and confirm the reference assumption to use the corrected comparison. Newly saved positional projects use schema 3 and require version 0.14.0 or later. String comparison retains its distance/reconstruction rules, with stricter unsupported-waiver checks and corrected reference/method metadata. No extra information panels. Technical regression, browser and native Windows checks passed; independent forensic laboratory validation remains pending.

**Version 0.13.3:** Definite effective conflicts from segments without open indel boundaries can establish incompatibility even when another segment has an unresolved boundary. The interface reports the guaranteed lower bound and marks unresolved indel alignments explicitly. Original variant notation remains accessible, and evaluable regions follow circular control-region order. CSV and Excel distinguish diagnostic totals from the guaranteed lower bound. Reconstruction and edit distance remain string-v1; the revised assessment rule is string-boundary-decision-v2. Confirmed string projects saved by this version require reader 0.13.3. Technical regression and native Windows checks passed; independent scientific validation remains pending.

**Version 0.13.1:** New projects select string-based single-profile comparison. Confirm complete rCRS difference lists within coverage once in project settings; the saved confirmation is reused for mixture checks and directed graph relationships. Existing projects retain their saved method. Includes compact sequence alignment, reconstructed-sequence/FASTA export, mixtures shown by default with a single option to exclude them, and high-contrast graph cursors. String projects require a current MitoConcord version. Technical regression has passed; independent scientific validation of the new string method remains pending.

Previously named **mtDNA Analyzer**.

[Download MitoConcord for Windows](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/latest/download/MitoConcord.exe)

German user handbook: [PDF](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/latest/download/MitoConcord_Handbuch_DE.pdf) · [editable Word file](https://github.com/Ferdi1706/mtDNA-Analyzer-Downloads/releases/latest/download/MitoConcord_Handbuch_DE.docx)

MitoConcord provides local mtDNA profile comparison, compatibility networks, configurable sequence-region views and qualitative mixture screening.

All views remain visible without a license. Four bundled synthetic demo projects can be analysed to explore the application. Demos start with sequence-string comparison, and their comparison settings can be changed without a license; reopening a demo restores its defaults. You can also select your own Sequencher reports or GeneMarkerHTS result files and inspect recognition metadata: the original PDF, detected sample names, variant counts and coverage. Extracted variant lists, diagnostic call details and source-text access for your own reports require a license and are withheld by the API when unlicensed. Adding profiles to a project, analysing your own data, editing your own project settings and exporting results require a valid device-bound license. Project and sequence data are processed locally.

The application checks for new versions in the background at startup and on request in **License & updates**. Available updates include release notes loaded from the signed GitHub manifest. Installation requires confirmation. The previous EXE is retained for rollback; the application restarts automatically and confirms successful installation. Latest-version status is shown only after a verified release check.

Updating an existing installation changes the visible name and application icon to MitoConcord. Existing projects, saved activations, preferences and recent-project lists remain available. The updater keeps the executable at its existing path, so its filename may remain `mtDNA_Analyzer_Desktop.exe`. New downloads use `MitoConcord.exe`.

This repository distributes application binaries and signed update metadata. It contains no laboratory projects, genetic data, application source repository, license keys or private signing keys. GitHub's automatically generated source archives contain this download repository's documentation, not the application source.

Release assets: `MitoConcord.exe`, the identical compatibility asset `mtDNA_Analyzer_Desktop.exe`, `update.json`, `update.json.sig` and the German handbook in PDF/DOCX format. The signed manifest continues to reference the compatibility asset so previous versions can update. The application verifies the Ed25519 signature and executable SHA-256 before installation. Save active work before updating.

Licensing is handled separately through Keygen, including periodic checks and time-limited signed offline access. This update process does not create Keygen release objects.

For automatic replacement, run the portable EXE from a short local folder that you can write to. Very long Windows paths can prevent creation of the rollback filename.
