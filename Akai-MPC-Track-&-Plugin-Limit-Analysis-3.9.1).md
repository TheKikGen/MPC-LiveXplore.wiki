# Akai MPC Track & Plugin Limit Analysis (3.9.1)


| Category | Description | Default Limit | Virtual Address (IDA) | File Offset | Original Instruction (Hex) | Patch Mechanism |
|---|---|:---:|:---:|:---:|---|---|
| **Plugin Tracks** | Single track creation check | **8** | `0x2A467BC` | `0x25757BC` | `CMP R4, #8` (`08 00 54 E3`) | Replace `08` with `NEW_LIMIT` |
| **Plugin Tracks** | Batch track creation check | **8** | `0x2A468F4` | `0x25758F4` | `CMP R7, #8` (`08 00 57 E3`) | Replace `08` with `NEW_LIMIT` |
| **Audio Tracks** | Single track creation check | **8** | `0x2A46794` | `0x2575794` | `CMP R4, #8` (`08 00 54 E3`) | Replace `08` with `NEW_LIMIT` |
| **Audio Tracks** | Batch track creation check | **8** | `0x2A4694C` | `0x257594C` | `CMP R2, #8` (`08 00 52 E3`) | Replace `08` with `NEW_LIMIT` |
| **Total Project Tracks** | Global track count limit | **128** (`0x80`) | `0x2A46874` | `0x2575874` | `CMP R12, #0x80` (`80 00 5C E3`) | Replace `80` with `NEW_TOTAL` |
| **AIR Vocal Harmonizer** | Max simultaneous instances | **1** | `0x2A46C4C`<br>`0x2A46C50` | `0x2575C4C`<br>`0x2575C53` | `CMP R0, #0` (`00 00 50 E3`)<br>`BEQ` (`03 00 00 0A`) | Replace `00` with `(LIMIT - 1)`<br>Replace `0A` with `9A` (`BLS`) |
| **AIR Sprite** | Max simultaneous instances | **2** | `0x2A46C80` | `0x2575C80` | `CMP R0, #1` (`01 00 50 E3`) | Replace `01` with `(LIMIT - 1)` |
| **AIR Ether** | Max simultaneous instances | **2** | `0x2A46CD0` | `0x2575CD0` | `CMP R0, #1` (`01 00 50 E3`) | Replace `01` with `(LIMIT - 1)` |
| **AIR Reverb Pro** | Max simultaneous instances | **4** | `0x2A46D18` | `0x2575D18` | `CMP R0, #3` (`03 00 50 E3`) | Replace `03` with `(LIMIT - 1)` |
| **DrumSynth:Multi** | Max simultaneous instances | **1** | `0x2A47258` | `0x2576258` | `MOV R2, #1` (`01 20 A0 E3`) | Replace `01` with `NEW_LIMIT` |


### C. Specific Plugin Instance Limits: `sub_2A46B8C`

* **AIR Vocal Harmonizer** (`'aFVH'`, `0x61486648`):
  Original code checks `CMP R0, #0` followed by `BEQ loc_2A46C64`.
  Patching changes condition to `BLS` (branch if lower or same, unsigned $\le$) and threshold to $(M - 1)$, enabling $M$ instances.
* **AIR Sprite** (`'aSyM'`, `0x6155894D`):
  `CMP R0, #1` + `BLS`. Default allows 2 instances ($0, 1$). Threshold $(M - 1)$ allows $M$ instances.
* **AIR Ether** (`'aLRv'`, `0x614E6676`):
  `CMP R0, #1` + `BLS`. Default allows 2 instances ($0, 1$). Threshold $(M - 1)$ allows $M$ instances.
* **AIR Reverb Pro** (`'aPRv'`, `0x61526676`):
  `CMP R0, #3` + `BLS`. Default allows 4 instances ($0, 1, 2, 3$). Threshold $(M - 1)$ allows $M$ instances.

### D. DrumSynth:Multi: `sub_2A46E84`
Counts instances using `sub_2A4584C(track_list, plugin_info, limit)`:
At `0x2A47258` (file offset `0x2576258`), `MOV R2, #1` passes the maximum allowed instances directly as an integer argument.


