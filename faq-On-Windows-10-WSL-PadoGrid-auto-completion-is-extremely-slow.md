## On Windows 10 WSL, PadoGrid auto-completion is extremely slow. How do I fix this?

This is a common problem for WSL users. Your `PATH` contains Windows path entries which take a long time for WSL to scan. Unfortunately, there is no other way than simply remove the Windows entries from your `PATH`. Typically, Windows entries begin with `/c/`. For example, `/c/Windows/System32`.

You can remove all of the Windows entries from `PATH` or keep some as needed to speed up the auto-completion.