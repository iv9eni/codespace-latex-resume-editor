# Overview

A LaTeX editor you can run in Github Codespace to mimick Overleaf.

## Resume Preview

![Resume](assets/resume.png)


## Features

- Automatic PDF generation on save
- Live PDF viewer

## Setup

### Prerequisites

- Have a Github account

### Installation (in Codespace)

1. Start a Codespace
2. Remember to backup your .tex file regularly

## Usage

1. Edit the `resume.tex` file in VS Code
2. Save the file (Cmd+S/Ctrl+S)
3. The PDF will automatically be generated as `resume.pdf`

### Dark Mode

- To turn off dark mode go to .vscode/settings.json and comment out line 24 ("latex-workshop.view.pdf.invert": 1.0)
- Easy way to comment and uncomment lines of code is by selecting the line and pressing `ctrl+/` on Window or `cmd+/` on Mac

## File Structure

- `resume.tex` - The main LaTeX source file
- `resume.pdf` - The compiled PDF output
- `.devcontainer/devcontainer.json` defines automated Codespace setup
- `.vscode/settings.json` - LaTeX Workshop settings and automations
- `.gitignore` - Git ignore rules for LaTeX temporary files

## Building Manually

If you need to build the PDF manually:

```bash
pdflatex resume.tex
```

## Resources

- [Jake's Resume](https://github.com/jakegut/resume)
