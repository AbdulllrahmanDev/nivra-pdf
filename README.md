<p align="center"><img src="images/icon.svg" width="120" alt="The icon of Nivra PDF"></p>
<h1 align="center">Nivra PDF</h1>
<p align="center"><a href="README.ar.md"><img src="images/read-arabic.svg" height="34" alt="اقرأ بالعربية"></a></p>

Nivra PDF is an AutoCAD add-in that prints **many sheets to PDF in one step**. Choose the sheets, press Export, and get one PDF with all of them in order, or one PDF for each.

**[Download the latest version](https://github.com/AbdulllrahmanDev/nivra-pdf/releases/latest/download/NivraPdf-Setup.exe)** | [All versions](https://github.com/AbdulllrahmanDev/nivra-pdf/releases)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/panel-dark.png">
  <img src="images/panel-light.png" alt="The Nivra PDF tab in AutoCAD, above a drawing with twelve numbered sheets">
</picture>

## What it does

**Finds the sheets in three ways**
- **Layouts**: every layout is a sheet, and you can leave some out
- **Grid**: sheets in rows and columns in the model; pick the first one and say how many there are
- **Pick**: sheets of any size, one after the other

**Prints them**
- Puts landscape and portrait sheets, and sheets of different paper sizes, into one PDF
- Prints to A0 to A4, or to the paper each layout has, to fit or to scale, with the plot style you choose
- Shows a numbered frame around every sheet in the drawing before you print

**Numbers them**
- Pick the number on one sheet, write how the first is numbered, and all the others count on from it: `MP-01`, `MP-02` or `Sheet 1 of 5`
- Works with texts and with title block attributes, and one Undo takes it all back

**Leaves your work alone**
- Does not save your drawing or change its page setups
- Leaves a PDF that is open in another program as it is, and writes the new one beside it

## Install

1. Save your work and close AutoCAD.
2. Download and run `NivraPdf-Setup.exe`. The installer is not signed yet, so Windows may say that its publisher is unknown. The SHA-256 of each file is shown on its [release](https://github.com/AbdulllrahmanDev/nivra-pdf/releases).
3. Open AutoCAD and a drawing. The **Nivra PDF** tab is on the ribbon; the command `NIVRAPDF` opens it too.

A newer version replaces the one you have.

**Works in:** AutoCAD and Civil 3D 2021 to 2027 on 64-bit Windows. It has been tested on AutoCAD 2026; the other releases have not been tried yet.

## Print your first set

1. Open the **Nivra PDF** tab and choose **Layouts**, **Grid** or **Pick**
2. Set the paper, the scale and the plot style
3. Number the sheets if you want to, and press **Write**
4. Choose one PDF for all or one for each sheet, and the folder
5. Press **Export**

The small arrow beside the export button moves the settings from the ribbon to a panel: floating, on the left, on the right or at the bottom.

## Commands

| Command | What it does |
|---|---|
| `NIVRAPDF` or `PDFAUTO` | Opens the settings |
| `WINPDF`, `WPLOT` or `LOOPPLOT` | Picks sheets one by one |

## Problems and ideas

Open an [issue](https://github.com/AbdulllrahmanDev/nivra-pdf/issues) or write to [hello@abdulllrahman.dev](mailto:hello@abdulllrahman.dev). Say which AutoCAD you have and how you chose the sheets. Issues are public, so send drawings by email.

---

Nivra PDF belongs to the [Nivra](https://nivra.abdulllrahman.dev) family and works without the other programs. This repository holds the installers, not the source code.

By [Abdulrahman Hussein](https://abdulllrahman.dev). AutoCAD and Civil 3D are trademarks of Autodesk. Nivra PDF is independent of Autodesk.
