# IEE LaTeX Report Template

This repository contains a **LaTeX report template** developed by the Institute of Electricity Economics and Energy Innovation (IEE) at Graz University of Technology. It provides a consistent and professional design style for reports, studies, project documents, and technical write-ups related to the institute's courses, research activities, and collaborations.

<p align="center">
  <img src="reportthemeiee/Report.png" alt="Example Report Pages" width="80%" /></br>
  <b>Figure 1.</b> Example pages of the IEE report template.
</p>

## How to use?

1. Download the ZIP file by clicking the green **"Code"** button and selecting **"Download ZIP"**.
2. Depending on your LaTeX editor:
   - **Overleaf**: Click **New Project** > **Upload Project**, then select the downloaded ZIP file. Overleaf automatically handles the required compilation passes.
   - **Other LaTeX editors**: Extract the ZIP file and open the files in your preferred editor. For local compilation, it is strongly recommended to use `latexmk`:
     ```bash
     latexmk -pdf main.tex
     ```
     The template requires multiple compilation passes to correctly resolve the positioning of graphical elements, sidebar content, cross-references, page numbering, and bibliography entries. Using `latexmk` ensures that all necessary compilation passes are performed automatically.
     If you encounter layout or positioning issues, try a clean recompilation:
     ```bash
     latexmk -C main.tex
     latexmk -pdf main.tex
     ```
3. Read the content of the template carefully. It explains the intended structure of an IEE report and demonstrates how to use the most important commands, environments, and layout elements.

## Overview

The template includes:

- A custom report style tailored to IEE's branding and layout philosophy.
- A sidebar-based page design with a dedicated left column for compact supporting information.
- Example chapters that explain how to use the template and illustrate typical report elements such as figures, tables, icons, highlighted boxes, references, and units.

## Features

- Create highlighted content in the main text using `\begin{coloredBlock}` with or without a title.
- Use the `sideBlock` environment to place framed highlighted content in the left sidebar.
- Use the `sideNote` environment for concise sidebar notes without a frame.
- Insert icons into the sidebar using `\sideIcon` or directly into titles of `coloredBlock` environments.
- Use `\ieesidefigure` for compact figures in the sidebar and `\ieesidetable` for small sidebar tables.
- Include full-width figures that extend beyond the main text column while preserving the overall page design.
- Format numbers and units consistently with `siunitx`.
- Generate a consistent cover page and imprint page with `\makeieecover` and `\makeieeimprint`.

## Sidebar concept

The page layout is intentionally asymmetric:

- about **2/3 of the page** is used for the main text block on the right
- about **1/3 of the page** is reserved on the left for a sidebar / margin column

The left sidebar is intended for:

- assumptions
- recommendations
- definitions
- contextual notes
- icons
- small figures
- small tables

The main text area should contain the central narrative of the report.


## Release Notes
- **2026-12-14:**
   - Update front page
- **2026-04-02:**
   - Add authors page
   - Automatic sizing of the cover page layout
   - Add actual figures
   - Add horizontal separators to sideNote
   - Add spacing between references for improved readability.
   - Align sidebar elements with the main text baseline.
- **2026-04-01:**
   - First upload.
   - Use squares for itemize.
   - Add backpage.