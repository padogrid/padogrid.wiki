**[◀️  Integrated Tools](Integrated-Tools) :link: [VS Code ▶️](VS-Code)**

---

JupyterLab is a browser-based IDE for running Python and R programs in Jupyter NoteBook. PadoGrid provides the following commands for integrating PadoGrid workspaces with JupyterLab workspaces.

| Command | Description |
| ------- | ----------- |
| `start_jupyter` | Start Jupyter Notebook server in the current RWE JupyterLab workspace |
| `open_jupyter`  | Open the current RWE JupyterLab workspace |
| `show_jupyter`  | Display Jupyter Notebook server status |
| `stop_jupyter`  | Stop Jupyter Notebook server |

## Installing JupyterLab

To install JupyterLab, please follow the instructions provided in the following link.

[Install JupyterLab](https://jupyter.org/install.html)

You can verify the installation by running the `jupyter` executable. The PadoGrid Jupyter commands will fail if the `jupyter` executable is not found.

## Running JupyterLab in PadoGrid

### Running Locally

If you are running PadoGrid locally on your PC, then you can run `open_jupyer` to open JupyterLab in the browser. This command starts the JupyterLab server if it is not running and then launches the browser with the PadoGrid integrated. The screen will look similar to the example shown below. The browser display is divided with the workspace's `README.md` file if exists and three (3) terminals.

```bash
# Start Jupyter server on the default port 8888 if it's not running and then launch browser
open_jupyter

# Start Jupyter server on the specified port and then launch browser
open_jupyter -port 8889
```

Example Output:

```console
Saved workspace: /Users/dpark/.jupyter/lab/workspaces/labworkspacesrwe-bundles-5382.jupyterlab-workspace

Notebook server started.
   http://localhost:8888/lab/workspaces/rwe-bundles
```

![Jupyter Workspace in Browser](images/jupyter-workspace-browser.png)

### Running Remotely

You can use `start_jupyter` to launch the Jupyter Notebook server without opening the browser. This command is useful if your workspace is remotely distributed and you are not able to launch the browser from there. Once the Jupyter Notebook server is started using this command, you can launch the browser from your local machine and enter the Jupyter Notebook server URL in the browser to remotely access the PadoGrid workspace.

```bash
# Start Jupyter Notebook server on the default port 8888
start_jupyter

# Start Jupyter Notebook server on the specified port
start_jupyter -port 8889
```

Example Output:

```console
Notebook server started.
   http://localhost:8888/lab/workspaces/rwe-bundles

The workspace in the Jupyter terminals may be incorrect due to JupyterLab limitations. Switch
into the current workspace by running the following command in each Jupyter terminal.

   switch_rwe rwe-bundles/bundle-hazelcast-4-k8s-cdc_demo
```

:pencil2: The `open_jupyter` command opens each terminal in the current workspace directory but the workspace context is set by the login shell script, i.e., `.bashrc` or `.bash_profile`. You must explicitly run the `switch_rwe` command in each terminal to switch into the current workspace as described in the `open_jupyter` output. You can copy/paste the command output in each Jupyter terminal.

The Jupyter Notebook server URL can be obtained by running `show_jupyter` which displays all running servers with their URL information.

```bash
# Display running servers
show_jupyter
```

Example Output:

```console
Currently running servers:
http://localhost:8888/?token=f169c6368999c83df5179fdece046d136040668e1204af21 :: /Users/dpark/Padogrid/workspaces/rwe-bundles
```

### Stopping Jupyter

You can stop a specific Jupyter Notebook server or all servers with `stop_jupyter`.

```bash
# Stop the server running on the default port 8888
stop_jupyter

# Stop the server running on the specified port
stop_jupyter -port 8889

# Stop all servers
stop_jupyter -all
```

Example Output:

```console
Jupyter notebook server stopped: [8888]
```

---

**[◀️  Integrated Tools](Integrated-Tools) :link: [VS Code ▶️](VS-Code)**
