## How do I stop/kill all cluster processes started by PadoGrid?

You can use `stop_rwe` or `kill_rwe` to achiev this.

```bash
stop_rwe -all
kill_rwe -all
```

If you have more than one RWE then use `list_rwes` to get a list of all RWEs and stop/kill each RWE as shown below. The `-quiet` option is for running in non-interactive mode.

```bash
# Stop all RWEs (-quiet suppresses prompts)
for rwe in $(list_rwes); do stop_rwe -quiet -all -rwe $rwe; done

# Kill all RWEs (-quiet suppresses prompts)
for rwe in $(list_rwes); do kill_rwe -quiet -all -rwe $rwe; done
```
