# SeuratEM

<!-- SEURATEM_LATEST_RELEASE_START -->
**[Download the latest SeuratEM release](https://github.com/MJMJ666/SeuratEM/releases/latest)**

Current release: **v1.2.17**, with Practical User Manual **v66**. Named gene sets can be added to RNA inclusion/exclusion lists; run reports and Analysis Packages preserve corrected feature-policy and identity provenance. The earlier resolution-sweep summary improvements are retained.
The current User Support Handoff contains only current user documentation; superseded documentation is retained in the Development Audit.
<!-- SEURATEM_LATEST_RELEASE_END -->


SeuratEM builds on the original Seurat plug-in for SeqGeq, developed and distributed by BD/Waters.

SeuratEM is a SeqGeq plug-in for preparing, clustering, and visualizing single-cell data. Choose **RNA-only** or **protein/ADT-only** analysis, or combine RNA and ADT using **weighted nearest neighbors (WNN)**.

For paired pseudobulk differential expression between two SeqGeq populations, see the companion [DigDEGs repository](https://github.com/MJMJ666/DigDEGs).

## What you can do

- Combine compatible source files with multi-file UNION and track sample and cell identities with SampleKey and CellUID.
- Create named sample populations from a UNION without running Seurat, using verified sample identities.
- Cluster cells, visualize the results, and run marker analysis or gene-set scoring.
- Add named gene sets to RNA inclusion/exclusion lists with a match summary before applying them.
- Test clustering resolutions, compare saved results, and reopen or import supported saved runs.
- Apply shared or per-antibody background controls through manual assignments or an imported control map.
- Export an Analysis Package for downstream work.

**[Download the latest SeuratEM release](https://github.com/MJMJ666/SeuratEM/releases/latest)**

## Install

1. Install SeqGeq and R. Set the plug-ins folder and R location in SeqGeq’s Diagnostics preferences.
2. Place the SeuratEM JAR from the latest release in that folder. Keep one installed SeuratEM JAR at a time and store ZIP archives and development folders elsewhere.
3. Restart SeqGeq. Open SeuratEM and choose **Check/repair software…** to verify R and install required packages as needed.

## Start an analysis

Select a population in SeqGeq, open SeuratEM from the **Plugins** menu, and choose an analysis route. Review the settings, run the analysis, then inspect the returned populations and plots. Save the SeqGeq workspace to retain its run entry.

## Documentation and support

- [SeuratEM Practical User Manual v66 (Word)](https://github.com/MJMJ666/SeuratEM/releases/download/v1.2.17/SeuratEM_Practical_User_Manual_v66.docx) walks through installation, UNION, antibody background correction, analysis, scoring, and saved runs. Older screenshots and run records may retain earlier version labels.
- [SeuratEM Compared with Seurat Classic (Word)](https://github.com/MJMJ666/SeuratEM/releases/download/v1.2.17/SeuratEM_and_Seurat_Classic_Comparison.docx) summarizes the differences between the SeqGeq plugins.
- The [SeuratEM User Support Handoff](https://github.com/MJMJ666/SeuratEM/releases/download/v1.2.17/SeuratEM_v1.2.17_User_Support_Handoff.zip) is the starting point for troubleshooting. Include the plug-in version, the window and action, any exact error message, and the saved diagnostics ZIP when available.
- The **SeuratEM Development Audit** contains pinned implementation, build inputs, checksums and regression evidence for maintainers. Use the practical manual and User Support Handoff for ordinary operation.
- [SeuratEM and DigDEGs Analytical Methods Reference, revision 80 (Word)](https://github.com/MJMJ666/SeuratEM/releases/download/v1.2.17/SeuratEM_DigDEGs_Analytical_Methods_Reference_v1_2_17.docx) and [Markdown reference](https://github.com/MJMJ666/SeuratEM/releases/download/v1.2.17/SeuratEM_Analytical_Methods_Technical_Reference_v1_2_17.md) describe the implementation.

**Plugin source code:** The complete plugin implementation and build materials are provided in the [Development Audit](https://github.com/MJMJ666/SeuratEM/releases/download/v1.2.17/SeuratEM_v1.2.17_Development_Audit.zip). GitHub's automatically generated **Source code (zip)** and **Source code (tar.gz)** archives contain only the tagged repository's README, not the plugin implementation.
