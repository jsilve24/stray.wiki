The following instructions should enable *stray* to be installed on 64-bit windows machines with OpenMP support. Level 2 Vectorization and Level 4 MKL support can be added for further speed-ups as detailed on the [main installation page](https://github.com/jsilve24/stray/wiki/Installation-Details). 

Stray​ currently requires a more recent version of gcc/g++ than the default installed by Rtools. These instructions describe a complete installation of ​Stray​ assuming the user has already installed R and Rtools.

# Install gcc for Windows via MinGW
Download MinGW at: ​https://sourceforge.net/projects/mingw/​. Run the installer and choose gcc version 6.1.0 (or higher). Choose the architecture option “x86_64” to installs 64-bit executables. This will create a directory of the format:

`path_to_mingw/mingw64`

# Configure the path to gcc for Rtools
In R, update the PATH environment variable to include the path to the executables installed by MinGW (replacing ​`path_to_mingw​/​mingw64`​ with the appropriate path to the MinGW install contents on your system):

`Sys.setenv(PATH = paste("path_to_shared/mingw64/bin/",Sys.getenv("PATH"),sep=";"))`

Update the `BINPREF` environment variable

`Sys.setenv(BINPREF = "path_to_shared/mingw64/bin/")`

Alternatively we can use the `$(WIN)` variable shorthand recognized by Rtools:

`Sys.setenv(BINPREF = "path_to_shared/mingw$(WIN)/bin/")`

# Install *stray*
Build ​*stray*​ for the primary architecture only via:

`devtools::install_github("jsilve24/stray", INSTALL_opts=c("--no-multiarch"))`

# Test *stray*
Test the install with simulated data:

```
sim <- pibble_sim()
fit <- pibble(sim$Y, sim$X)
```

The simulation and fit should proceed without errors or warnings.