# LaTeX Resume

A professional resume created using LaTeX, with automatic build configuration in VS Code mimicking Overleaf.

## Resume Preview

### Page 1
![Resume Page 1](assets/resume-1.png)

### Page 2
![Resume Page 2](assets/resume-2.png)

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

- Visual Studio Code
- LaTeX distribution (e.g., TexLive)
- PDF viewer

### Installation (in Codespace)

1. Run an update:

   ```bash
   # Ubuntu/Debian Image
   sudo apt-get update
   ```

2. Install LaTeX if you haven't already:

   ```bash
   # Ubuntu/Debian Image
   sudo apt-get install texlive-latex-base texlive-fonts-recommended texlive-latex-extra poppler-utils
   ```

3. Go to "Extensions" tab on the left sidebar and find "Recommended" plugins and install:
   - LaTeX Workshop

![Step 3](./assets/readme-2.png)

4. Ctrl + Shift + P > Developer: Reload Window > Hit Enter (Return)

![Step 4](./assets/readme-1.png)

## Usage

1. Edit the `resume.tex` file in VS Code
2. Save the file (Cmd+S/Ctrl+S)
3. The PDF will automatically be generated as `resume.pdf`

## File Structure

- `resume.tex` - The main LaTeX source file
- `resume.pdf` - The compiled PDF output
- `.vscode/extensions.json` - VS Code extensions you need to install to make it better
- `.vscode/keybindings.json` - VS Code keyboard shortcuts
- `.vscode/settings.json` - VS Code settings defining how to build the PDF
- `.vscode/tasks.json` - VS Code build task configuration
- `.gitignore` - Git ignore rules for LaTeX temporary files

## Building Manually

If you need to build the PDF manually:

```bash
pdflatex resume.tex
```

## Resources

- [Jake's Resume](https://github.com/jakegut/resume)
