Working in a workspace is as simple as creating one and starting up the default cluster. The example shown below creates the workspace named `my-workspace` and starts the `inventory` cluster. As the example demonstrates, you can switch between workspaces and clusters on the fly. All the PadoGrid commands include full support for [bash auto-completion](wiki/bash-auto-completion) and man pages.

```console
create_workspace -name my-workspace
switch_workspace my-workspace
create_cluster -cluster inventory
switch_cluster inventory
start_cluster
```