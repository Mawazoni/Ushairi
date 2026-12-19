# Running Ushairi with Docker

The Docker image fixes the software environment of the scripts, so that they can still be run when the versions below are no longer current:

- Python 3.12
- praat-parselmouth 0.4.7, which embeds Praat 6.1.38
- numpy 2.5.3
- matplotlib 3.11.2

With these versions, all 34 scripts reproduce the figures of the book: the speaker median and the declination slope printed under each figure were obtained again, identically, for all 34 figures (check run of 3 October 2026).

## 1. Get the image

**Rebuild it** from the root of this repository:

```
docker build -t ushairi:1.1.2 .
```

**Or take the archived image.** The image archived on Zenodo, `Ushairi-1.0.0-docker-image.tar.gz`, belongs to version 1.0.0 of the repository: https://doi.org/10.5281/zenodo.23089282. The same image accompanies the archive of version 1.1.2: https://doi.org/10.5281/zenodo.25416993. It runs all the scripts, but it does not contain the recording of *Kiswahili!!*, which folder 6 needs (see section 3). Load it with:

```
docker load -i Ushairi-1.0.0-docker-image.tar.gz
```

and write `ushairi:1.0.0` instead of `ushairi:1.1.2` in the commands below.

## 2. Run one script

From the root of the repository, so that the figures are written into your own folders:

```
docker run --rm -v "$PWD":/ushairi ushairi:1.1.2 python 1_Utenzi_wa_Rasi_Lghuli/Utenzi_wa_Rasi_Lghuli_Stanza28_Line4.py
```

The option `-v "$PWD":/ushairi` makes your folder visible inside the container: the script reads the recording from it and writes the figure and its caption into it.

## 3. Run all the scripts

```
docker run --rm -v "$PWD":/ushairi ushairi:1.1.2 bash -c 'for f in */*.py; do python "$f"; done'
```

The scripts of folder 6 need the recording of *Kiswahili!!*, stored in `6_Kiswahili/`. An image rebuilt from version 1.1.0 or later contains it; the archived image 1.0.0 does not, so with that image, download the WAV file from https://doi.org/10.5281/zenodo.25339536 into `6_Kiswahili/` of your own copy of the repository and mount it with `-v`.

## Without your own copy of the repository

An image rebuilt from this repository also contains a copy of the repository itself, with the recordings of all six folders. To work inside it:

```
docker run --rm -it ushairi:1.1.2
```

This opens a shell in `/ushairi`. Figures produced there disappear when the container is closed, unless you copy them out with `docker cp`.

## Platform

The archived image 1.0.0 is built for `linux/amd64`, the most common platform. On a computer with an ARM processor, such as a recent Mac, Docker runs it through emulation: add `--platform linux/amd64` after `docker run`. Rebuilding the image with `docker build` produces a native image for your machine.

On Windows, in PowerShell, write `${PWD}` instead of `$PWD`.
