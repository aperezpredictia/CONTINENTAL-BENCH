# Download data

!!! danger "Data corrected on 15 December 2026"
    The `tasmin`, `tas` and `tasmax` target files of all blocks were corrected on 15 December 2026. An error in the
    RegCM5 lake model produced isolated single-cell temperature spikes over lakes (152 cells on 146 dates). At each of
    them, the three variables were replaced by the mean of the 3x3 kernel centred on the cell, leaving out the cell
    itself and any other spike on the same date. The corrected cells per block are

    | Block | Used in | Corrected cells | Dates |
    |---|---|---|---|
    | EC-Earth3-Veg/1961-1980 | Experiments A, B and C | 12 | 12 |
    | EC-Earth3-Veg/1981-2000 | Test | 18 | 18 |
    | EC-Earth3-Veg/2001-2014 | Experiment B | 11 | 11 |
    | EC-Earth3-Veg/2015-2040 | Experiment B | 21 | 20 |
    | EC-Earth3-Veg/2041-2060 | Test | 11 | 11 |
    | EC-Earth3-Veg/2061-2079 | Experiment B | 6 | 6 |
    | EC-Earth3-Veg/2080-2099 | Experiments A, B and C | 4 | 4 |
    | MPI-ESM1-2-HR/1961-1980 | Experiment C | 8 | 8 |
    | MPI-ESM1-2-HR/1981-2000 | Test | 7 | 7 |
    | MPI-ESM1-2-HR/2041-2060 | Test | 2 | 2 |
    | MPI-ESM1-2-HR/2080-2099 | Experiment C | 5 | 5 |
    | NorESM2-MM/1961-1980 | Experiment C | 10 | 8 |
    | NorESM2-MM/1981-2000 | Test | 18 | 16 |
    | NorESM2-MM/2041-2060 | Test | 5 | 5 |
    | NorESM2-MM/2080-2099 | Experiment C | 7 | 6 |
    | ERA5/1981-2000 | Test | 7 | 7 |

    If you downloaded the data before 15 December 2026, run the `rsync` command below again. Only the corrected files
    are transferred.

The [data blocks](../introduction/data.md#data-blocks) are copied to your HPC with `rsync` over SSH. The transfer is run
from your HPC.

1. Send us the public SSH key of the HPC account that will run the transfer. We will tell you when it has been added.
2. From that account, run:

```bash
rsync -avP --rsh="ssh \
    -o ServerAliveInterval=60 \
    -o ServerAliveCountMax=10 \
    -o TCPKeepAlive=yes" anonsftp@ui.sci.unican.es::bmedina-CONTINENTAL-BENCH/ ./<download_path>/
```

`<download_path>` is the directory on your HPC where the data will be stored. It receives the mask, the orography, the `train/`
directory (one subdirectory per experiment with all its training blocks) and the `test/` directory, with one directory per
block (`<driver>/<period>/`).

The full transfer is about 555 GB:

| Directory | Size |
|---|---|
| `train/Experiment_A` | 53 GB |
| `train/Experiment_B` | 147 GB |
| `train/Experiment_C` | 144 GB |
| `test` | 212 GB |

To transfer a single experiment, list its training directory, the test blocks, the mask and the orography. For example, for
experiment A (about 265 GB):

```bash
rsync -avPR --rsh="ssh \
    -o ServerAliveInterval=60 \
    -o ServerAliveCountMax=10 \
    -o TCPKeepAlive=yes" \
    anonsftp@ui.sci.unican.es::bmedina-CONTINENTAL-BENCH/./mask_EUR-100_ICTP_RegCM5-0_fx.nc \
    ::bmedina-CONTINENTAL-BENCH/./orog_EUR-12_ICTP_RegCM5-0_fx.nc \
    ::bmedina-CONTINENTAL-BENCH/./train/Experiment_A \
    ::bmedina-CONTINENTAL-BENCH/./test \
    ./<download_path>/
```

`-R` keeps the directory layout under `<download_path>`. For experiment B or C, replace `train/Experiment_A` by
`train/Experiment_B` or `train/Experiment_C`.
