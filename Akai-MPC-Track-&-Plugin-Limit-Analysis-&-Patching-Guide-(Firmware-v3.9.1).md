# Akai MPC Track & Plugin Limit Analysis & Patching Guide (Firmware v3.9.1)

## 1. Overview & Architecture
* **Target Binary:** `MPC` (Akai MPC Live / X / One / Key standalone firmware v3.9.1)
* **Target Architecture:** ARM 32-bit Little-Endian (ELF Position-Independent Executable `ET_DYN`)
* **IDA Pro Base Memory Address:** `0x4D1000`
* **Address Translation Formula:** `File Offset = IDA Virtual Address - 0x4D1000`
* **Central Limit Alert Function:** `fn_MaxiPluginTrackreached` (`0x2A45E58`)

---

## 2. Complete Limits & Patch Points Reference Table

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

---

## 3. Disassembly & Control Flow Details

### A. Track Limits: `check_can_add_single_track` (`0x2A466B8`)
Evaluates whether adding 1 track exceeds the category limit:
```c
if ( a2 == 6 ) {
    // Audio Tracks: case 1
    v6 = (count + 1) > 8; // Offset 0x2575794: CMP R4, #8
} else if ( a2 == 3 ) {
    // Plugin Tracks: case 2
    v6 = 2 * ((count + 1) > 8); // Offset 0x25757BC: CMP R4, #8
}
```

### B. Track Limits: `check_can_add_batch_tracks` (`0x2A46818`)
Evaluates whether adding $N$ tracks exceeds total or category limits:
```c
if ( (total_count + a3) > 128 ) { // Offset 0x2575874: CMP R12, #0x80
    v9 = 3; // Total tracks limit error popup
} else if ( a2 == 6 ) {
    v9 = (audio_count + a3) > 8; // Offset 0x257594C: CMP R2, #8
} else if ( a2 == 3 ) {
    v9 = 2 * ((plugin_count + a3) > 8); // Offset 0x25758F4: CMP R7, #8
}
```

### C. Specific Plugin Instance Limits: `sub_2A46B8C`
Counts existing instances with `sub_1F1E010(context, fourcc, 0)`:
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

---

## 4. Using the Automated Script `patch_mpc_tracks.sh`

### Syntax:
```bash
[ENVIRONMENT_VARIABLES] ./patch_mpc_tracks.sh [input_binary] [output_binary]
```

### Examples:

1. **Standard Patch (Plugins: 16, Audio: 16, Defaults for others):**
   ```bash
   ./patch_mpc_tracks.sh "/path/to/MPC" "/path/to/MPC_patched"
   ```

2. **Full Custom Studio Configuration:**
   ```bash
   PLUGIN_LIMIT=32 \
   AUDIO_LIMIT=32 \
   TOTAL_TRACKS=255 \
   HARMONIZER_LIMIT=8 \
   SPRITE_LIMIT=8 \
   ETHER_LIMIT=8 \
   REVERB_PRO_LIMIT=16 \
   DRUMSYNTH_LIMIT=8 \
   ./patch_mpc_tracks.sh "/path/to/MPC" "/path/to/MPC_custom"
   ```

3. **In-place Patch with Automatic Backup (`.bak`):**
   ```bash
   PLUGIN_LIMIT=32 ./patch_mpc_tracks.sh "/path/to/MPC"
   ```
