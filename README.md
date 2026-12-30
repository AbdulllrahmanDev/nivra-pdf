<p align="center"><img src="images/icon.svg" width="120" alt="The icon of Nivra PDF"></p>
<h1 align="center">Nivra PDF</h1>
<p align="center"><a href="README.ar.md"><img src="images/read-arabic.svg" height="34" alt="اقرأ بالعربية"></a></p>

Nivra PDF is an AutoCAD add-in that prints **many sheets to PDF in one step**, and makes the sheets too. Choose the sheets, press Export, and get one PDF with all of them in order, or one PDF for each.

**[Website](https://nivra.abdulllrahman.dev/pdf)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/panel-dark.png">
  <img src="images/panel-light.png" alt="The Nivra PDF tab in AutoCAD, above a drawing with twelve numbered sheets">
</picture>

## What it does

**Makes the sheets**
- **Plan**: mark one window over the plan, and what is drawn in it is divided into sheets of the paper and scale you choose, evenly around the drawing however roughly you mark it; Auto finds a scale at which it can be read, Smart finds the best paper as well, and In One puts all of it on one sheet. The first shows the whole plan with the numbered parts; each of the others has a small key plan with its part marked, and the diameters of its pipes
- **Profiles**: moves them into sheets in their order, two or three rows on each, without changing their size, on one line beside each other and with a line between the rows, and lists their names
- Draws a numbered frame for each sheet in the model, on a layer that is never printed, and makes a layout with a title block for each
- The title block is filled in with a simple form, and a preview shows at once what it looks like: names of the project, the owner, the consultants and the contractors, as many as you need below each other, in the order you want, each with its logo at the left or the right of the name. Save it under a name and choose it from the list. **Change the shape** makes a drawing of it, where lines and fields can be moved in AutoCAD
- On the sheets it is one block: **Edit in this drawing** opens it in the block editor, and a change is seen on all sheets of that drawing at once, while the title block in the program stays as it is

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
2. Download the installer from the [website](https://nivra.abdulllrahman.dev/pdf) and run it. The installer is not signed yet, so Windows may say that its publisher is unknown.
3. Open AutoCAD and a drawing. The **Nivra PDF** tab is on the ribbon; the command `NIVRAPDF` opens it too.

A newer version replaces the one you have.

Exporting, making sheets and numbering them need an activation: one password for each computer, once a year, the same one as for Nivra. Write to [nivra@abdulllrahman.dev](mailto:nivra@abdulllrahman.dev) for it.

**Works in:** AutoCAD and Civil 3D 2021 to 2027 on 64-bit Windows. It has been tested on AutoCAD 2026; the other releases have not been tried yet.

## Print your first set

1. Open the **Nivra PDF** tab and choose **Layouts**, **Grid** or **Pick**
2. Set the paper, the scale and the plot style
3. Number the sheets if you want to, and press **Write**
4. Choose one PDF for all or one for each sheet, and the folder
5. Press **Export**

The small settings button beside the export button opens a window. There you choose whether Nivra PDF is in the ribbon or in a panel: floating, on the left, on the right or at the bottom. The activation is there too.

## Commands

| Command | What it does |
|---|---|
| `NIVRAPDFDIVIDE` | Divides a plan into sheets |
| `NIVRAPDFPROFILES` | Puts profiles into sheets |
| `NIVRAPDF` or `PDFAUTO` | Opens the settings |
| `WINPDF`, `WPLOT` or `LOOPPLOT` | Picks sheets one by one |
| `NIVRAPDFACTIVATE` | Shows until when it is activated, and takes the password |

## Problems and ideas

Open an [issue](https://github.com/AbdulllrahmanDev/nivra-pdf/issues) or write to [hello@abdulllrahman.dev](mailto:hello@abdulllrahman.dev). Say which AutoCAD you have and how you chose the sheets. Issues are public, so send drawings by email.

---

Nivra PDF belongs to the [Nivra](https://nivra.abdulllrahman.dev) family and works without the other programs. This repository holds this page, not the source code.

By [Abdulrahman Hussein](https://abdulllrahman.dev). AutoCAD and Civil 3D are trademarks of Autodesk. Nivra PDF is independent of Autodesk.
