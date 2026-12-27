[![Release](https://img.shields.io/github/v/release/plainlab/plainmerge)](https://github.com/plainlab/plainmerge/releases)

# PlainMerge: offline PDF mail merge

![PlainMerge](./.erb/assets/plainmerge.png)

_The source code in this repo is version 1, under the AGPL. Version 2 is closed
source; its installers are published in this repo's
[releases](https://github.com/plainlab/plainmerge/releases)._

## What is this?

You have a PDF, say a certificate, an invoice or a form, and a spreadsheet with
one row per person. PlainMerge puts the two together: place the spreadsheet's
columns on the PDF, or match them to the PDF's own form fields, and it produces
one filled-in PDF per row. It can save them, or email each one to the address in
its row.

Everything happens on your computer. Your files are never uploaded.

## Features

- Drag columns onto the template, with snapping, alignment guides and zoom
- PDF templates of any number of pages, and PNG or JPG images as templates
- Native PDF forms: fields are matched to columns by name automatically
- Text in any language, with your own fonts, bold and italic, colour and alignment
- QR codes and barcodes (Code 128, EAN, UPC, Code 39, ITF, MSI and more)
- Pictures: a column names a file in a folder you choose
- Show or hide a field depending on the row's values
- Preview any row before merging
- One PDF per row or a single combined PDF, for all rows or a range
- File names built from columns, such as `[[Invoice]] - [[Name]]`
- A password per PDF, taken from a column
- Send each PDF by email through your own SMTP server
- Excel (`.xlsx`, `.xls`), OpenDocument (`.ods`) and CSV, with a sheet picker
- Templates are saved as you work and can be renamed and duplicated
- macOS, Windows and Linux
- Works offline

## Demo

![Demo](./.erb/assets/demo.png)

## Download

https://github.com/plainlab/plainmerge/releases/latest

- macOS: the `.dmg` file; on Apple Silicon take the `arm64.dmg`. Open it and
  drag the app into Applications.
- Windows: the `.exe` installer.
- Linux: the `.AppImage`; on ARM take the `arm64.AppImage`.

Upgrading from version 1 on Windows: download and run the installer yourself, the
automatic update does not work. Your license key and saved merges carry over.

Windows builds are not signed yet: if SmartScreen warns, click "More info", then
"Run anyway".

## Trial and license

Without a license, PlainMerge merges the first 5 rows of a spreadsheet, with
every feature available.

A license is a one-time purchase: no subscription and no account. Choose
**Help > License** in the app to buy one or to enter your key. Keys bought from
Gumroad for version 1 work in version 2.

Need merges in the browser, Google Sheets, a team workspace or an API?
That is [Mergram](https://mergram.com).

---

&copy; 2026 PlainLab. The version 1 source code is licensed under the
[AGPL](./LICENSE).
