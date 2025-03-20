==========================
Welcome to the `ditadocs` Wiki
==========================

`ditadocs` is a **DITA-based documentation automation framework** that integrates with **GitHub Actions, CI/CD, and GitHub Pages**. It provides a modular and scalable approach to managing technical documentation.

Table of Contents
=================

- `Introduction`_
- `Getting Started`_
    - `Installation`_
    - `Building Documentation`_
- `Repository Structure`_
- `Features`_
- `Usage`_
    - `Generating Documentation`_
    - `Deploying to GitHub Pages`_
- `Contributing`_
- `FAQs`_
- `License`_

Introduction
============
**Why use `ditadocs`?**

- Automates **DITA documentation builds** using GitHub Actions.
- Supports **multi-format output** (HTML, PDF, and more).
- Uses **Jekyll for static site deployment**.
- **npm package integration** for reusable documentation tooling.

Getting Started
===============

Installation
------------
Clone the repository::

    git clone https://github.com/timedilationv2/ditadocs.git
    cd ditadocs
    npm install

Building Documentation
----------------------
Run the build script::

    ./build.sh

Generated files will be available in the ``output/`` folder.

Repository Structure
====================

+----------------------+---------------------------------------------+
| Path                 | Description                                 |
+======================+=============================================+
| ``docs/``            | DITA documentation files (`.dita`, `.ditamap`) |
+----------------------+---------------------------------------------+
| ``examples/``        | Example scripts showcasing `ditadocs` usage.|
+----------------------+---------------------------------------------+
| ``tests/``           | Unit tests for validation.                 |
+----------------------+---------------------------------------------+
| ``lib/``             | Additional libraries for automation.       |
+----------------------+---------------------------------------------+
| ``.github/workflows/`` | GitHub Actions for automated builds.      |
+----------------------+---------------------------------------------+
| ``package.json``     | npm package configuration.                  |
+----------------------+---------------------------------------------+
| ``README.md``        | Overview of the project.                    |
+----------------------+---------------------------------------------+
| ``LICENSE``          | MIT License file.                           |
+----------------------+---------------------------------------------+

Features
========

+------------------+--------------------------------------------------+
| Feature          | Description                                      |
+==================+==================================================+
| **DITA Support** | Handles structured DITA XML-based documentation.|
+------------------+--------------------------------------------------+
| **Automated Builds** | Uses **GitHub Actions** to auto-build and deploy docs.|
+------------------+--------------------------------------------------+
| **npm Package**  | Publishes `ditadocs` as an npm package.         |
+------------------+--------------------------------------------------+
| **Static Site Hosting** | GitHub Pages integration for documentation sites.|
+------------------+--------------------------------------------------+
| **Multi-Format Output** | Generates HTML, PDF, and other formats from DITA.|
+------------------+--------------------------------------------------+

Usage
=====

Generating Documentation
------------------------
Run::

    ./build.sh

This will process **DITA files** and output formatted documentation.

Deploying to GitHub Pages
-------------------------
To deploy the documentation site::

    git push origin main

GitHub Actions will handle the deployment.

Contributing
============

1. **Fork** the repository.  
2. **Create a feature branch** (``git checkout -b feature-branch``).  
3. **Make changes & test locally.**  
4. **Submit a pull request with a clear description.**  

For feature requests, `open an issue <https://github.com/timedilationv2/ditadocs/issues>`_.

FAQs
====
**Q: What formats does `ditadocs` support?**  
A: It supports HTML, PDF, and other structured formats.

**Q: Can I integrate this into my CI/CD pipeline?**  
A: Yes, it is designed for GitHub Actions automation.

License
=======
This project is licensed under the **MIT License**. See `LICENSE <LICENSE>`_ for details.

How to Add This to Your GitHub Wiki
===================================

1. **Go to your repository Wiki:**  
   - Navigate to `https://github.com/timedilationv2/ditadocs/wiki`
   - Click **"Create the first page"** (if you haven’t already).  
2. **Copy & Paste the reStructuredText Above.**  
3. **Save it as the Wiki homepage.**  

This ensures a **professional, clean, and well-structured Wiki**.
