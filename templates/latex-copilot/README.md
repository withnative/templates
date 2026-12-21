# LaTeX-Copilot

Click a paragraph on the page and type. The editor writes your changes back to the LaTeX file in Native. Switch to **Source** to edit equations and commands. **Next chart** jumps between previews of supported PGFPlots bar and scatter charts. Make a PDF to check the final layout.

[Install the template](../../README.md#for-agents-install-a-template) in Native (core kit 1.7.13 or later).

## Where your work goes

Choose a folder in Native or let the app create one called **LaTeX-Copilot**. Each project gets its own subfolder. Each text file, such as `main.tex`, is a Native document.

To work with an agent, open Native Desktop and connect an agent with Native tools. To start an agent from the editor, the app needs **Everything**, which lets it access the whole workspace. Choose the project folder on your computer.

- **Sync folder** asks the agent to copy text changes both ways between Native and that folder.
- **Make PDF** asks the agent to compile the project in that folder. Your computer needs Tectonic or `latexmk` with pdfLaTeX, XeLaTeX or LuaLaTeX.
