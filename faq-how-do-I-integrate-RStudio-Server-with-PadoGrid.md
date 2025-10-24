## How do I integrate RStudio Server with PadoGrid?

✏️  *The steps described here apply to RStudio Server only. If you are using RStudio Desktop, then PadoGrid is already integrated requiring no further steps.*

RStudio Server runs only on Linux and requires `root` privileges for installation. PadoGrid, on the other hand, is typically installed as a normal or system user. Due to the limited support for startup configuration in RStudio Server, to integrate RStudio Server with PadoGrid, the following two (2) steps are required.

1. Set all PadoGrid environment variables in the `~/.Renviron` file.

   ```bash
   env | grep PADO | sed -e 's/=/="/' -e 's/$/"/' >> ~/.Renviron
   ```

2. When you open a new terminal from RStudio Server, start a bash shell. This is required because RStudio Server launches terminals as `root` but PadoGrid initialization is done in the PadoGrid user's `.bashrc` file.

   ```bash
   bash
   ```

## References

1. *Download RStudio Server*, Posit, https://posit.co/download/rstudio-server/
