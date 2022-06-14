## How do I stop/kill all cluster processes started by PadoGrid?

You can use `stop_rwe` or `kill_rwe` to achiev this. The following stops/kills all running processes.

```bash
# Stop all RWEs (-quiet suppresses prompts)
for rwe in $(list_rwes); do stop_rwe -quiet -all -rwe $rwe; done

# Kill all RWEs (-quiet suppresses prompts)
for rwe in $(list_rwes); do kill_rwe -quiet -all -rwe $rwe; done
```
