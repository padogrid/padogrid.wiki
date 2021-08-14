**[◀️  JupyterLab](JupyterLab) :link: [Geode CLASSPATH ▶️](Geode-CLASSPATH) :link: [Hazelcast CLASSPATH ▶️](Hazelcast-CLASSPATH) :link: [SnappyData CLASSPATH ▶️](SnappyData-CLASSPATH) :link: [Coherence CLASSPATH ▶️](Coherence-CLASSPATH) :link: [Hadoop CLASSPATH ▶️](Hadoop-CLASSPATH) :link: [Kafka CLASSPATH ▶️](Kafka-CLASSPATH) :link: [Spark CLASSPATH ▶️](Spark-CLASSPATH)**

---

VS Code is an Eclipse-based IDE for developing applications in many popular languages such as Java, Python, R, C#, C/C++, Go, Ruby, PHP, etc. PadoGrid automatically integrates workspaces with VS Code, allowing the user to run PadoGrid inside VS Code.

| Command       | Description |
| ------------- | ----------- |
| `open_vscode` | Open the specified workspace in VS Code |

## Installing VS Code

To install VS Code, please follow the instructions provided in the following link.

[Install VS Code](https://code.visualstudio.com/)

You can verify the installation by running the `code` executable. The PadoGrid VS Code commands will fail if the `code` executable is not found.

### macOS

For macOS, to add the `code` executable to `PATH`, from VS Code, run the "Shell Command: Install 'code' command in PATH" command (available through the Command Palette, Shift-Command-P).

### jq

The `open_vscode` command requires the `jq` executable available from the following link. Please add it in PATH.

[Install JQ](https://stedolan.github.io/jq/download/)

## Running VS Code

Once VS Code is installed, you can use the `open_vscode` to start VS Code with the specified PadoGrid workspace integrated.

```bash
# Start VS Code with the current workspace
open_vscode

# Start VS Code with the specified workspace
open_vscode -workspace myws

# Start VS Code with the specified rwe and workspace
open_vscode -rwe myrwe -workspace myws
```

![PadoGrid in VS Code](images/vscode-workspace.png)

---

**[◀️  JupyterLab](JupyterLab) :link: [Geode CLASSPATH ▶️](Geode-CLASSPATH) :link: [Hazelcast CLASSPATH ▶️](Hazelcast-CLASSPATH) :link: [SnappyData CLASSPATH ▶️](SnappyData-CLASSPATH) :link: [Coherence CLASSPATH ▶️](Coherence-CLASSPATH) :link: [Hadoop CLASSPATH ▶️](Hadoop-CLASSPATH) :link: [Kafka CLASSPATH ▶️](Kafka-CLASSPATH) :link: [Spark CLASSPATH ▶️](Spark-CLASSPATH)**
