# PFC

Tools for the corpora of the project [Phonologie du français contemporain](https://www.projet-pfc.net) (PFC). The commands are in the menu `Tools > PFC`, and the coding protocols in `Analysis > Find with coding protocol`.

## Add metadata

This command adds three properties to each annotation of the project, according to the name of its file. You can then use them in queries.

| Part of the name | Property | Example: `75cab1lg.TextGrid` |
| :--- | :--- | :--- |
| Characters 1 to 3 | **Survey** | `75C` |
| Characters 1 to 6 | **Speaker** | `75CAB1` |
| Character 7 | **Task** | Free conversation |

The tasks are the following:

| Letter | Task |
| :--- | :--- |
| `g` | Guided conversation |
| `l` | Free conversation |
| `t` | Text |
| `m` | Word list |
| `m`, with `x` at the end of the name | Supplementary word list |

The last letter of the name, `g` or `w`, is optional. Files whose name does not follow this format are ignored, and are listed in the console.

If the corresponding sound file is in the same folder, such as `75cab1lw.wav` or `75cab1l.wav`, it is associated with the annotation. The formats WAV, FLAC and MP3 are accepted.

## Split speakers

In PFC transcriptions, the words of all the speakers are in the same layer. Each turn starts with the code of the speaker, and overlapping speech is between angle brackets:

    AB : Elles se laissent pas faire là <E : Oui> hein.

This command adds one layer per speaker, with the same intervals as the transcription. The codes and the brackets are removed:

| Layer | Text |
| :--- | :--- |
| `AB` | Elles se laissent pas faire là hein. |
| `E` | Oui |

1. Open an annotation, then choose `Tools > PFC > Split speakers`.
2. Choose the layer that contains the transcription.
3. Check the codes of the speakers. The codes that were found are displayed with their number of turns. If you remove a code, the words of this speaker are left out.
4. Click **OK**. The layers are added to the annotation, and a report is displayed.
5. Check the new layers, then save the annotation.

If no annotation is open, the command asks for a file, and for the name of the new file.

The report indicates the passages to check: codes that were left out, words whose speaker is unknown, intervals that do not start with a code, and brackets that are not closed. A speaker code consists of one to four capital letters or digits, and starts with a letter.

## Schwa coding

This protocol describes the codes of layer 2. A code consists of four digits, and follows the letter that it describes. For example, `usine0412` indicates that the schwa is absent, in a final syllable, after a vowel and before a consonant.

| Position | Field | Values |
| :--- | :--- | :--- |
| Letter | **Spelling** | `e`: graphical e; any other letter: no e |
| Digit 1 | **Schwa** | `0`: absent; `1`: present; `2`: uncertain |
| Digit 2 | **Position** | `1`: monosyllable; `2`: initial syllable; `3`: median syllable; `4`: final syllable; `5`: metathesis |
| Digit 3 | **Left** | `1`: vowel; `2`: consonant; `3`: start of an intonational phrase; `4`: uncertain vowel; `5`: simplified cluster |
| Digit 4 | **Right** | `1`: vowel; `2`: consonant; `3`: weak prosodic boundary; `4`: strong prosodic boundary |

The left context does not include the consonant that immediately precedes the schwa: in *usine*, it is the vowel [i].

## Liaison coding

This protocol describes the codes of layer 3. A code follows the first word of the liaison. For example, `on11nVN a` indicates that the liaison is present after a monosyllabic word, with the consonant [n], which is preceded by a nasal vowel.

| Position | Field | Values |
| :--- | :--- | :--- |
| Digit 1 | **Word** | `1`: monosyllabic; `2`: polysyllabic |
| Digit 2 | **Liaison** | `0`: absent; `1`: present; `2`: present, without *enchaînement*; `3`: uncertain; `4`: epenthetic |
| Letter | **Liaison** | Consonant of the liaison: `d`, `f`, `g`, `k`, `l`, `n`, `p`, `r`, `s`, `t`, `v` or `z` |
| Optional | **Options** | `h`: pause or hesitation; `C`: followed by a consonant |
| Optional | **Nasality** | `VO`: [n] preceded by an oral vowel; `VN`: [n] preceded by a nasal vowel |

If no option is ticked, the codes are found with and without the optional marks.

## Search for codes

1. Choose a protocol in `Analysis > Find with coding protocol`.
2. Tick the values that you are looking for. If nothing is ticked in a field, all its values are accepted.
3. Click **Search**.

If **Split result into one column per field** is ticked, the concordance has one column per field, with the descriptions above.

The protocols search layers 2 and 3, as in the PFC corpora: transcription, schwa, liaison.
