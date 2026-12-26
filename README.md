# PFC

Tools for the corpora of the project [Phonologie du français contemporain](https://www.projet-pfc.net) (PFC) in [Phonometrica](https://www.phonometrica-ling.org). The corpora themselves are not included.

| Tool | Use |
| :--- | :--- |
| **Add metadata** | Adds the survey, the task and the speaker to the annotations of a project, and associates them with their sound files |
| **Split speakers** | Divides a transcription into one layer per speaker |
| **Schwa coding** | Coding protocol for schwa, to search for codes such as `0412` |
| **Liaison coding** | Coding protocol for liaison, to search for codes such as `11nVN` |

## Installation

In Phonometrica, choose `Tools > Plugins > Install plugin from GitHub...` and enter the address <https://github.com/jeychenne/PFC>. Phonometrica will tell you when a new version is available.

## Use

The commands are in the menu `Tools > PFC`, and the protocols in `Analysis > Find with coding protocol`. The [help page](Documentation/help.md), which is also available with `Tools > PFC > Help`, describes the commands and all the codes.

To split the speakers from the command line, set the parameters at the beginning of `Scripts/split_speakers.phon`, then run `phonometrica -r split_speakers.phon`.

Please report errors on the [issues page](https://github.com/jeychenne/PFC/issues).

## License and citation

The plugin is distributed under the [GNU General Public License](LICENSE), version 3 or any later version. If you use it in a publication, please cite:

> Eychenne, J. (2026). *PFC plugin for Phonometrica* (version 1.0.1) [Computer software]. https://github.com/jeychenne/PFC
>
> Durand, J., Laks, B. & Lyche, C. (2009). Le projet PFC : une source de données primaires structurées. In J. Durand, B. Laks & C. Lyche (eds), *Phonologie, variation et accents du français*, 19–61. Paris: Hermès.
