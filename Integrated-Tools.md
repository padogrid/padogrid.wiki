**[◀️  VM-Enabled Pods](VM-Enabled-Pods) :link: [JupyterLab ▶️](JupyterLab)**

---

One of the main golas of the PadoGrid project is to provide a data grid environment that can easily be setup by end users such as data scientists, deveopers and testers. To achieve this goal, PadoGrid introduced and implemented the concept of distributed workspaces for creating sand-boxed envirnoments in which each user can readily install and run online bundles that capture and implement specific use cases. The bundles free up the end users from taking on the complex product integration tasks and allow more time to focus on applications.

To further increase end user productivity, PadoGrid aims to integrate popular tools with workspaces. PadoGrid currently supports the following tools.

## [JupyterLab](JupyterLab) 

JupyterLab is a browser-based IDE for running Python and R programs in Jupyter NoteBook. PadoGrid provides the following commands for integrating PadoGrid workspaces with JupyterLab workspaces.

| Command | Description |
| ------- | ----------- |
| `start_jupyter` | Start Jupyter Notebook server in the current RWE JupyterLab workspace |
| `open_jupyter`  | Open the current RWE JupyterLab workspace |
| `show_jupyter`  | Display Jupyter Notebook server status |
| `stop_jupyter`  | Stop Jupyter Notebook server |

## [Visudal Studio Code (VS Code)](VS-Code)

VS Code is an Eclipse-based IDE for developing applications in many popular languages such as Java, Python, R, C#, C/C++, Go, Ruby, PHP, etc. PadoGrid automatically integrates workspaces with VS Code, allowing the user to run PadoGrid inside VS Code.

| Command       | Description |
| ------------- | ----------- |
| `open_vscode` | Open the specified workspace in VS Code |

---

**[◀️  VM-Enabled Pods](VM-Enabled-Pods) :link: [JupyterLab ▶️](JupyterLab)**
