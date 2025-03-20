=========================================
DITADocs Documentation Portal
=========================================

**DITADocs** is a **modular DITA-based documentation automation framework** designed for enterprise-grade CI/CD pipelines.  
It integrates **GitHub Actions**, **Jekyll**, and **multi-format outputs** for professional documentation workflows.

.. contents::
   :depth: 3
   :local:

------------------------------------------------------
📌 Overview
------------------------------------------------------
DITADocs enables scalable, automated, and structured documentation workflows, ensuring:
✔ **DITA-compliant** structured authoring  
✔ **Multi-format publishing** (HTML, PDF, ePub)  
✔ **CI/CD automation** with **GitHub Actions**  
✔ **GitHub Pages integration** for hosted docs  
✔ **npm package integration** for extended automation  

------------------------------------------------------
📦 Installation Guide
------------------------------------------------------

Clone the repository:

.. code-block:: bash

    git clone https://github.com/timedilationv2/ditadocs.git
    cd ditadocs
    npm install

Build the documentation:

.. code-block:: bash

    ./build.sh

**Output directory:** ``output/``

------------------------------------------------------
📂 Repository Structure
------------------------------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - **Path**
     - **Description**
   * - ``docs/``
     - **Primary DITA documentation** (DITA topics, maps)
   * - ``examples/``
     - Sample scripts showcasing `DITADocs` usage
   * - ``tests/``
     - Automated tests for validation
   * - ``lib/``
     - Libraries for API integrations and automation
   * - ``.github/workflows/``
     - **GitHub Actions** for automated builds
   * - ``package.json``
     - **npm package metadata** and dependencies
   * - ``README.md``
     - General project overview
   * - ``LICENSE``
     - MIT License file

------------------------------------------------------
💡 Key Features
------------------------------------------------------

+------------------------+------------------------------------------------+
| **Feature**           | **Description**                                |
+========================+================================================+
| **DITA Support**      | Full **DITA XML** authoring & multi-format export |
+------------------------+------------------------------------------------+
| **Automated Builds**  | CI/CD **GitHub Actions** for documentation processing |
+------------------------+------------------------------------------------+
| **Static Hosting**    | Built-in **GitHub Pages** support for live docs |
+------------------------+------------------------------------------------+
| **Package Support**   | `DITADocs` is available as an **npm package**  |
+------------------------+------------------------------------------------+
| **Multi-Format Output** | Generate **HTML, PDF, ePub** from structured sources |
+------------------------+------------------------------------------------+

------------------------------------------------------
📖 Usage Guide
------------------------------------------------------

To build and deploy documentation:

.. code-block:: bash

    ./build.sh

This will process all **DITA XML** sources and generate structured documentation in ``output/``.

To deploy the documentation site:

.. code-block:: bash

    git push origin main

GitHub Actions will handle the **deployment process** automatically.

------------------------------------------------------
🔗 Additional Resources
------------------------------------------------------

- **GitHub Repository**: [`DITADocs Repo`](https://github.com/timedilationv2/ditadocs)
- **API Reference**: [`DITADocs API Docs`](https://github.com/timedilationv2/ditadocs/wiki/API)
- **Contributing Guide**: [`How to Contribute`](https://github.com/timedilationv2/ditadocs/blob/main/CONTRIBUTING.md)
- **License Information**: [`MIT License`](https://github.com/timedilationv2/ditadocs/blob/main/LICENSE)

------------------------------------------------------
📢 Contributing
------------------------------------------------------

**How to contribute:**
1. **Fork** the repository.
2. **Create a feature branch** (`git checkout -b feature-branch`).
3. **Make improvements & test locally.**
4. **Submit a pull request** with a clear summary.

Issues and discussions: [`Open an issue`](https://github.com/timedilationv2/ditadocs/issues)

------------------------------------------------------
📜 License
------------------------------------------------------

This project is licensed under the **MIT License**.  
Refer to [`LICENSE`](https://github.com/timedilationv2/ditadocs/blob/main/LICENSE) for more details.

------------------------------------------------------
📄 How to Add This to Your Wiki?
------------------------------------------------------

1. **Go to your repository Wiki**:  
   - Navigate to `https://github.com/timedilationv2/ditadocs/wiki`
   - Click **"Create the first page"**  
2. **Paste the reStructuredText Above**  
3. **Save as the Wiki homepage**  

---

### ✅ **This ensures a professional, structured, and corporate-styled Wiki.**  
Let me know if you need further refinements.