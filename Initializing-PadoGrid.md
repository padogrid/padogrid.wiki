The first RWE you create initializes PadoGrid for all the subsequent RWEs you create. Continuing with our example, initialize PadoGrid as shown below. When you execute the `create_root` command, it displays step-by-step instructions.

1. Initialize PadoGrid environment. This is an interactive command. Enter valid values for all prompts.

```console
~/products/padogrid_0.9.1-SNAPSHOT/bin_sh/create_root \
-path ~/workspaces/myrwe -cluster mycluster
```

2. If installed Hazelcast Enterprise and/or Jet Enterprise, then enter their license keys in the `~/workspaces/myrwe/.hazelcastenv.sh` file as shown below (Geode and GemFire do not require license keys). You set Hazelcast IMDG/Jet specifics in .hazelcastenv.sh and Geode/GemFire specifics in .geodeenv.sh.

```console
vi ~/workspaces/myrwe/.hazelcastenv.sh

# Enter license keys
IMDG_LICENSE_KEY=***
JET_LICENSE_KEY=***
```

3. Source in the generated `initenv.sh` file. `initenv.sh` sets the required environment variables including `PATH`.

```console
. ~/workspaces/myrwe/initenv.sh
```

4. Add the above line to `.bashrc` (.bash_profile, etc) so that the required environment variables are automatically set when you login next time. By sourcing in `initenv.sh`, you are setting the default RWE. If you create additional RWEs under the same directory as `myrwe`, i.e., `~/workspaces`, then you only need to source in one of the RWE's `initenv.sh` file. The one that you source in becomes the default reference to all other RWEs. All PadoGrid operations are performed relative to the default RWE.

```console
# for .bashrc
echo ". ~/workspaces/myrwe/initenv.sh -quiet" >> ~/.bashrc

# For .bash_profile
echo ". ~/workspaces/myrwe/initenv.sh -quiet" >> ~/.bash_profile
```

---

**[◀️ Root Workspaces Environments (RWEs)](Root-Workspaces-Environments-(RWEs)) :link: [Bash Auto-Completion ▶️](Bash-Auto-Completion)**