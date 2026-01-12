# LaTeX Resume

A professional resume created using LaTeX, with automatic build configuration in VS Code mimicking Overleaf.

## Resume Preview

![Resume](assets/resume.png)

## Overview

A repository for editing LaTeX resumes with automatic build configuration in VS Code mimicking Overleaf.

## Features

- Clean, professional LaTeX template
- ATS (Applicant Tracking System) friendly
- Automatic PDF generation on save
- Proper UTF-8 character support
- Hyperlinked contact information
- Organized sections for experience, education, skills, and certifications

## Setup

### Prerequisites

- Have a Github account

### Installation (in Codespace)

1. Fork this code into a private repository
2. Start a Codespace and wait a little bit for the Codespace to download utilities needed for it to work
3. Remember to backup your .tex file regularly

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
- `.vscode/extensions.json` - VS Code extensions you need to install to make it better
- `.vscode/settings.json` - LaTeX workshop settings
- `.gitignore` - Git ignore rules for LaTeX temporary files

## Building Manually

If you need to build the PDF manually:

```bash
pdflatex resume.tex
```

## Resources

- [Jake's Resume](https://github.com/jakegut/resume)
