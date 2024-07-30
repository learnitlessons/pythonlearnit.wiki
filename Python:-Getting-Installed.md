<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Python Development Environment Setup Wiki</title>
    <style>
        body { font-family: Arial, sans-serif; line-height: 1.6; padding: 20px; max-width: 800px; margin: 0 auto; }
        h1 { color: #2c3e50; border-bottom: 2px solid #2c3e50; padding-bottom: 10px; }
        h2 { color: #3498db; border-bottom: 1px solid #3498db; padding-bottom: 5px; }
        h3 { color: #e74c3c; }
        a { color: #2980b9; text-decoration: none; }
        a:hover { text-decoration: underline; }
        code { background-color: #f0f0f0; padding: 2px 4px; border-radius: 4px; }
        .toc { background-color: #ecf0f1; padding: 15px; border-radius: 5px; margin-bottom: 20px; }
        .toc h2 { margin-top: 0; }
    </style>
</head>
<body>
    <h1>Python Development Environment Setup Wiki</h1>

    <div class="toc">
        <h2>Table of Contents</h2>
        <ul>
            <li><a href="#introduction">Introduction</a></li>
            <li><a href="#core-python">Core Python Setup</a></li>
            <li><a href="#version-control">Version Control Setup</a></li>
            <li><a href="#ide-setup">IDE Setup</a></li>
            <li><a href="#project-setup">Project Setup</a></li>
            <li><a href="#cloud-options">Cloud Development Options</a></li>
        </ul>
    </div>

    <h2 id="introduction">Introduction</h2>
    <p>This wiki guides Python developers through setting up a comprehensive development environment. It covers installing Python, version control with Git, choosing and configuring an IDE, and initializing a project.</p>

    <h2 id="core-python">Core Python Setup</h2>
    <h3>Installing Python</h3>
    <ol>
        <li>Download Python from the <a href="https://www.python.org/downloads/" target="_blank">official site</a>.</li>
        <li>Run the installer, checking "Add python.exe to PATH".</li>
        <li>Verify installation: Open a terminal and run <code>python --version</code>.</li>
    </ol>

    <h3>Python REPL</h3>
    <p>Test the Python REPL:</p>
    <ol>
        <li>Open a terminal and type <code>python</code>.</li>
        <li>Try: <code>print("Hello, Python!")</code></li>
        <li>Exit with <code>exit()</code></li>
    </ol>

    <h2 id="version-control">Version Control Setup</h2>
    <h3>Installing Git</h3>
    <ol>
        <li>Download Git from the <a href="https://git-scm.com/downloads" target="_blank">Git website</a>.</li>
        <li>Run the installer with default options.</li>
        <li>Verify installation: Open a new terminal and run <code>git --version</code>.</li>
    </ol>

    <h2 id="ide-setup">IDE Setup</h2>
    <p>Choose one of the following IDEs:</p>

    <h3>PyCharm (Python-specific)</h3>
    <ol>
        <li>Download <a href="https://www.jetbrains.com/pycharm/download/" target="_blank">PyCharm Community Edition</a>.</li>
        <li>Install, selecting "Create Desktop Shortcut" and "Update PATH variable".</li>
    </ol>

    <h3>Visual Studio Code (Multi-language)</h3>
    <ol>
        <li>Download <a href="https://code.visualstudio.com/download" target="_blank">Visual Studio Code</a>.</li>
        <li>Install, selecting "Add to PATH".</li>
        <li>Open VS Code and install the Python extension.</li>
    </ol>

    <h2 id="project-setup">Project Setup</h2>
    <h3>Cloning the Course Repository</h3>
    <ol>
        <li>Open a terminal and navigate to your projects directory.</li>
        <li>Run: <code>git clone https://github.com/learnitlessons/pythonlearnit.git</code></li>
        <li>Enter the project: <code>cd pythonlearnit</code></li>
    </ol>

    <h3>Opening the Project in Your IDE</h3>
    <ul>
        <li>For PyCharm: Run <code>pycharm .</code> in the project directory.</li>
        <li>For VS Code: Run <code>code .</code> in the project directory.</li>
    </ul>

    <h2 id="cloud-options">Cloud Development Options</h2>
    <p>For quick starts or cloud-based development:</p>
    <ul>
        <li><a href="https://jupyter.org/try" target="_blank">Jupyter Notebook</a>: Interactive Python development.</li>
        <li><a href="https://colab.research.google.com/" target="_blank">Google Colab</a>: Jupyter notebooks with GPU support.</li>
        <li><a href="https://github.com/codespaces" target="_blank">GitHub Codespaces</a>: Cloud-based VS Code environment.</li>
    </ul>

    <p>With these steps completed, your Python development environment is ready. Happy coding!</p>
</body>
</html>