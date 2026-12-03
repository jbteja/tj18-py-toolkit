# Python Scripts & Toolkit

| Property          | Value                          |
|-------------------|--------------------------------|
| Project ID        | tj18                           |
| Started           | 10th April 2026                |
| Domain            | Automation Scripts,  Dev Tools |
| Stack             | Python, Docker, Dev Containers |

## 🚀 Overview

A collection of reusable Python scripts designed for automation, system utilities, and everyday engineering tasks. This repo is built with a focus on modular configurations, isolated dependencies, and a portable Dev Container setup to ensure a consistent environment across any machine.

## 💡 Motivation

Useful scripts often end up scattered across different directories, making them difficult to retrieve when needed again. This leads to the "reinvention of the wheel."

**py-toolkit** solves this by providing a centralized, well-organized repository where frequently used scripts are stored, versioned, and easily accessible. Over time, this becomes a growing library of tools that can be shared across projects, saving time and effort.

## ✨ Features

- 📦 **Modular Scripts** - Each utility is self-contained and can be imported or used independently.
- 🐳 **Dev Container Ready** - Pre-configured environment for VS Code, ensuring "it works on any machine".
- 🧹 **Clean Code** - Configured with Ruff for fast linting and formatting.

## 📝 Template

Also, the idea is to design a "mature" starting point for Python projects, where it solves common headaches of initial setup by providing pre-configured standards.

**Standardized**:

- `pyproject.toml`: Centralized configuration for dependencies, linting, and formatting.
- `.editorconfig`: Ensures consistent indentation and line endings across all IDEs.
- `.gitattributes`: Hardens the repo against CRLF/LF line-ending issues.
- `devcontainer`: An instant development environment, targeted for VS Code but adaptable to other IDEs.
- `logging`: A clean, filtered logging setup that can be easily imported into any script.

## ✏️ Miscellaneous & Notes

### 1. Repository Naming Convention

Before I started naming projects in a sequence, I had worked on many projects. When I went back to reuse content or refer to specific details, I usually struggled to find them or had already lost track of them.

Over time, I decided to standardize the naming with “TJ” and continue using it consistently, grouping and organizing both old and new projects into a structured sequence.

Not all projects can be shared publicly because of client restrictions or ownership agreements. As a result, the sequence may have gaps where some projects are not listed or documented. However, I maintain a private record of all projects for my reference and learning.

### 2. Privacy‑First Assets

All images in this repository have been stripped of metadata to protect privacy and sensitive information. This ensures that no unintended data is shared when the images are viewed or downloaded.

```bash
exiftool -all= -P -overwrite_original *.png
exiftool -all= -P -overwrite_original *.jpg
exiftool -all= -P -overwrite_original *.mp4
```
