# Ushairi: acoustic verification scripts for *The Procrustean Bed*
[![Software DOI](https://img.shields.io/badge/Software%20DOI-10.5281%2Fzenodo.25416993-blue.svg)](https://doi.org/10.5281/zenodo.25416993) [![Book DOI](https://img.shields.io/badge/Book%20DOI-10.5281%2Fzenodo.21720211-blue.svg)](https://doi.org/10.5281/zenodo.21720211) [![HAL](https://img.shields.io/badge/HAL-hal--05801863-00539C.svg)](https://hal.science/hal-05801863) [![Code License: MIT](https://img.shields.io/badge/Code%20License-MIT-green.svg)](https://opensource.org/licenses/MIT) [![Data & Docs: CC BY 4.0](https://img.shields.io/badge/Data%20%26%20Docs-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) [![Python 3](https://img.shields.io/badge/Python-3-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/) [![Docker](https://img.shields.io/badge/Docker-ready-2496ED.svg?logo=docker&logoColor=white)](DOCKER.md)

*Ushairi* is the Swahili word for poetry. This repository contains the Python scripts that produce the acoustic figures of the book:

Roy, M. (2026). *The Procrustean Bed: The Fallacy of Accentual Metrics in Swahili Poetry. A Manifesto for Data-Driven Models for the Utenzi, Wimbo, and Shairi Meters*. DL2A Buluu Publishing. ISBN 978-1-291-70670-3. https://doi.org/10.5281/zenodo.21720211

The book tests two accounts of the classical Swahili meters. The first is the account given by the master poets of the Swahili language, who wrote about the rules of their own art: a line is governed by its syllable count (*mizani*) and by its rhyme (*vina*). The second is the account of the accentual school, which holds that the line is organized by a fixed number of stressed beats. Chapter 9 of the book confronts both with a corpus of recordings. Each of the 34 scripts in this repository reproduces one of its figures, line by line, from the recording itself.

## How this repository relates to the other records

This repository is one part of a set of linked deposits, gathered in the Zenodo community *The Procrustean Bed Project: Data-Driven Swahili Poetics*:

- **The book**, which states the questions, gives the analyses and prints the figures: https://doi.org/10.5281/zenodo.21720211 (section 9.2.7 describes all deposits).
- **Chapter 9 of the book, as a separate document with its own DOI**, which describes the protocol, analyzes the figures produced by these scripts and states the results. It is available as a single Markdown file and segmented PDFs derived from the chapter, in the Zenodo community *Chapter by Chapter, The Procrustean Bed: The Fallacy of Accentual Metrics in Swahili Poetry*: https://doi.org/10.5281/zenodo.25618682
- **The plain text of the book on GitHub**, part by part, with Chapter 9 divided by section: https://github.com/Mawazoni/procrustean-bed-swahili-poetry-accentual-metrics-chapter-by-chapter
- **The Fatuma Shaaban Acoustic Corpus**, the formal readings of the classical poems analyzed in folders 1 to 5, with the reading sheets and the reading protocol: https://doi.org/10.5281/zenodo.22162387
- **The recording of *Kiswahili!!*** read by its author, Sheikh Mahmud Ahmed Abdull Kadir (Ustadh Mau), in Lamu in 2005, analyzed in folder 6. It was recorded on a MiniDisc, copied onto an audio CD, and ripped into a WMA file, archived on Zenodo: https://doi.org/10.5281/zenodo.19828379. The reading was extracted from that file into an MP3 file: https://zenodo.org/records/19827932. The scripts read a WAV conversion of the MP3 file, stored in `6_Kiswahili/` and deposited on Zenodo: https://doi.org/10.5281/zenodo.25339536
- **The archived copy of version 1.1.2 of this repository**, self-contained: all the recordings, including the WAV file of *Kiswahili!!*, the 34 reference figures of the book, and a Docker image that preserves the software environment over the long term: https://doi.org/10.5281/zenodo.25416993
- **The archived copy of version 1.0.0**, the version cited in the printed book. Its scripts are identical to those of version 1.1.2. Version 1.1.2 added the WAV file of *Kiswahili!!*, so that the repository is self-contained, and the folder of reference figures: https://doi.org/10.5281/zenodo.23089282

## Contents

```
1_Utenzi_wa_Rasi_Lghuli/   8 scripts   utenzi meter     book section 9.4.1
2_Utendi_wa_Haudaji_V2/    8 scripts   utenzi meter     book section 9.4.2
3_Nyimbo/                  5 scripts   wimbo meter      book section 9.5.4
4_Dua_ya_Kuombea_Mvua/     4 scripts   shairi meter     book sections 9.6.1 and 9.6.4
5_Uwongo/                  3 scripts   shairi meter     book sections 9.6.3 and 9.6.4
6_Kiswahili/               6 scripts   shairi meter     book sections 9.3.1, 9.6.2 and 9.6.4
figures/                   34 figures  the reference figures of the book, with their captions
```

Each folder is named after the recording it contains, without its extension, and has its own README. That README describes the poem and its source edition, and lists for each script the line it measures, its lexical and auditory readings, and the page of the printed book where its figure appears. The same recordings are deposited on Zenodo, which serves as their archival reference; each folder's README gives their checksums, so that both can be checked against each other.

## Reference figures

The folder `figures/` holds the 34 figures of the book at full resolution (PNG, 300 dpi), each with its caption, in subfolders named after the six case studies. In the printed book, the figures had to be reduced to fit the page; here they can be read in full detail.

These are the reference figures. The scripts never write into this folder: each script writes its own figure in the folder of its case study, next to itself. Anyone who runs the scripts can therefore compare the figures they obtain with the reference figures, and so verify every acoustic result of the book.

## Installation

The scripts need Python 3 and three libraries, pinned in `requirements.txt` to the versions with which all 34 figures of the book were reproduced: `praat-parselmouth` 0.4.7, which gives Python access to the acoustic engine of Praat, `numpy` 2.5.3 and `matplotlib` 3.11.2.

```
pip install -r requirements.txt
```

To run the scripts in a fixed environment, with nothing to install but Docker, see `DOCKER.md`: the Docker image of version 1.0.0 is archived on Zenodo, with versions 1.0.0 and 1.1.2, and the image of the present version can be rebuilt from this repository.

## Running a script

```
python 1_Utenzi_wa_Rasi_Lghuli/Utenzi_wa_Rasi_Lghuli_Stanza28_Line4.py
```

A script can be run from any directory: it looks for its recording in its own folder. It writes two files next to itself, the figure (PNG, 300 dpi) and its caption (plain text), and prints their names. The scripts read the recordings under the exact file names they have in this repository, so the names must not be changed.

All the recordings, including that of folder 6, are stored in this repository, so that the 34 scripts run without any download.

## What each script does

Each script contains, in its header, the line it measures and two readings established before any measurement:

- the **lexical reading**, derived from the printed text by the penultimate stress rule of Swahili, which needs no recording;
- the **auditory reading**, the screening of the recording by ear.

The script then measures the line in the recording. This instrumental reading is reported for information. In the book, no statistic rests on it, and it never overrides the auditory reading.

The method, documented in the header of every script, is the same for all lines:

- **Speaker-derived F0 range.** A first pass tracks the whole recording with a wide range. The tenth and ninetieth percentiles of the voiced frames then define the range used for measurement (floor = 0.75 × q10, ceiling = 1.5 × q90), so that the range is not set by hand.
- **Semitone scale.** F0 is converted to semitones relative to the speaker's median over the whole recording, so that the lines of a recording share one scale.
- **Declination.** A linear trend is fitted to the voiced frames of the line and subtracted, so that a prominence late in the line is not penalized relative to an early one.
- **Prominence by mean.** The prominence of a syllable is the mean of the detrended contour over that syllable, not its maximum: a single frame at a voicing onset must not create an accent.
- **Peak latency.** The time of the maximum within each syllable is reported, since melodic peaks often fall after the onset of the syllable that carries the prominence.
- **Instrumental reading.** A syllable counts as instrumentally prominent when its detrended F0 mean is a local maximum across the syllables of the line and lies above the declination. The criterion uses no information from the lexical or auditory readings.
- **Edge positions.** The first and last syllables are flagged and excluded from durational comparison, because the segmentation of the onset, final lengthening and the boundary tone affect their durations.
- **Signal conditioning.** A three-point median filter is applied within voiced runs, and voiced runs shorter than 40 ms are discarded, uniformly for every line.

The syllable boundaries written in each script were placed by the researcher in Praat, by ear and by eye; nothing in the segmentation is automated. One script, `Utendi_wa_Haudaji_Stanza20_Line4.py`, documents in its header the exclusion of a false start by the reader.

## Reading the figures

Green: intensity. Blue: F0 in semitones relative to the speaker median, measured once over the whole recitation so that all figures of a recitation share one scale. Dotted blue: the declination internal to the line, removed before measurement. Red triangles mark the accentual nuclei established by ear; a question mark above a triangle marks a nucleus heard but judged weak. Open circles mark the measured F0 peak of each annotated nucleus, with its latency from the syllable onset. Durations are in milliseconds; a dagger marks the first and last syllables, excluded from durational comparison.

## Licenses

- The **code** in this repository is released under the MIT License (see `LICENSE.md`).
- The **documentation** and the **figures** the scripts produce are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0).
- The **recordings** are released under CC BY 4.0, as stated on their Zenodo records.

## How to cite

Please cite the book, and this software archive if you use the scripts:

Roy, M. (2026). *The Procrustean Bed: The Fallacy of Accentual Metrics in Swahili Poetry. A Manifesto for Data-Driven Models for the Utenzi, Wimbo, and Shairi Meters*. DL2A Buluu Publishing. https://doi.org/10.5281/zenodo.21720211

Roy, M. (2026). *Ushairi: Acoustic verification scripts for The Procrustean Bed* (Version 1.1.2) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25416993

The book cites version 1.0.0 of the scripts: Roy, M. (2026). *Ushairi: Acoustic verification scripts for The Procrustean Bed* (Version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.23089282

## Author

Mathieu Roy (Mawazoni), DL2A Buluu Publishing. ORCID: https://orcid.org/0000-0001-7684-4355
