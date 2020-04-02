The first RWE you create initializes PadoGrid for all subsequent RWEs you create. Continuing with our example, you would take the steps shown below to initialize PadoGrid. As you execute the `create_root` command, it displays step-by-step instructions including details of these steps.

1. Initialize PadoGrid environment. This is an interactive command. Enter valid values for all prompts.

```console
~/padogrid/products/padogrid_0.9.1-SNAPSHOT/bin_sh/create_root -path ~/padogrid/products/workspaces/myrwe
```

2. If Hazelcast Enterprise and/or Jet Enterprise are installed then enter their license keys in the `~/padogrid/workspaces/myrwe/setenv.sh` file as follows (Geode and GemFire do not require license keys):

```console
vi ~/padogrid/workspaces/myrwe/setenv.sh

# Enter license keys
IMDG_LICENSE_KEY=***
JET_LICENSE_KEY=***
```

3. Source in the generated `initenv.sh` file. `initenv.sh` sets the required environment variables including `PATH`.

```console
. ~/padogrid/products/workspaces/myrwe/initenv.sh
```

4. Add the above line to `.bashrc` (.bash_profile, etc) so that the required environment variables are automatically set when you login next time. 

```console
echo ". ~/padogrid/products/workspaces/myrwe/initenv.sh -quiet" >> ~/.bashrc
echo ". ~/padogrid/products/workspaces/myrwe/initenv.sh -quiet" >> ~/.bash_profile
```

---

**[◀️ Root Workspaces Environments (RWEs)](Root-Workspaces-Environments-(RWEs)) :link: [Workspace Lifecycle Management ▶️](Workspace-Lifecycle-Management)**