# sm4-piano-mp3

MP3 (6 velocity layers x 30 keys, plus key-release and pedal sounds) of a per-key tone-corrected variant ("sm4") of the
Salamander Grand Piano V3 by Alexander Holm, licensed CC BY 3.0
(https://creativecommons.org/licenses/by/3.0/ , https://archive.org/details/SalamanderGrandPianoV3).
Derived work: per-key gain/EQ correction applied, converted to MP3. Attribution required, same licence.
`bank.json` describes layers (v5..v15 = 5/7/9/11/13/15) for the Clefica OMR Lab piano sampler.

v1.3: long notes fixed. In v1.0-v1.2 the per-key correction curves were extrapolated from the silent end of short reference takes, so sustained notes
collapsed abruptly 2-4 s after the onset. The correction is now held at its last valid value; the first second of every note is unchanged (within 0.05 dB RMS).
Only the 180 files under v5..v15 changed.
