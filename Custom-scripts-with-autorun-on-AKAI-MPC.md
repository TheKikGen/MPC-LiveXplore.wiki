### What is the Autorun?
The built-in `autorun` feature is a low-level system mechanism designed exclusively to execute official, digitally signed AKAI update scripts or factory content deployments. The system triggers this process from an external drive either at boot time or when a storage device is hot-plugged.

### How It Works: The Sub-Script Validation Bypass
The MPC OS validates the integrity of the `autorun` package by verification against an `autorun.check` file. This file contains a complex **SHA-256 hash** generated over the `autorun.json` and its primary target script. Because simply concatenating the files is not enough to recreate Akai's specific signing key, a clever decoupled architecture is required:

*   **The Static Package:** A main, unmodifiable shell script (`tkgl_static_script.sh`) is declared within `autorun.json`. The SHA-256 hash for this exact package (`autorun.json` + static script) is pre-calculated "manually" to satisfy the system's `autorun.check` requirements.
*   **The Dynamic Sub-Script:** Instead of processing complex commands directly, the main static script is designed to do only one thing: execute a secondary sub-script named `tkgl_sub_script.sh`.
*   **The Benefit:** Because the system verification layer only hashes the primary files, **you can modify `tkgl_sub_script.sh` as much as you like** to run any arbitrary shell commands you want. The MPC will execute it without ever breaking the global hash validation.

> 🔓 **Root Privileges Unlocked:** This mechanism grants root-level access to the standalone hardware, enabling features locked by InMusic, such as SSH terminal access, custom user interface themes, or mounting custom Linux utilities.

### Compatibility Note
This specific plug-and-play exploit folder structure works out of the box on FAT32-formatted USB drives or SD cards for MPC and Force standalone firmware versions up to **v2.9 / v3.9**, regardless of whether the machine was previously SSH-modded.

⚠️ **Disclaimer:** Modifying your device's filesystem carries a significant risk of bricking your unit and immediately voids the manufacturer's warranty. Proceed with caution.

---

# 📂 Technical Analysis: The "Static/Dynamic" Autorun Hack for AKAI MPC & Force

This page provides an in-depth breakdown of the architecture, workflow, and bypass logic used to circumvent cryptographic signature and footprint verifications within the standalone AKAI MPC / Force operating system (compatible up to firmware v3.9.1). This method allows for the execution of arbitrary root-level code without breaking the OS validation chain.

---

## 1. Overview & Research Approach

The AKAI standalone operating system implements a strict security check when an external storage device containing an `autorun` folder is inserted or detected at boot. The OS does not merely read the configuration manifest (`autorun.json`); it explicitly requires a matching verification key inside `autorun.check`.

### The Discovery Process
1.  **Signature Analysis:** The initial objective was to build a utility capable of recalculating and signing the `autorun.check` footprint on the fly whenever script files were updated.
2.  **The SHA-256 Roadblock:** Internal analysis revealed that the key stored inside `autorun.check` is not a basic file concatenation or a standard, easily reproducible hash. The internal routine utilizes a more complex structure incorporating unique salt values, specific header arrangements, or embedded private keys.
3.  **The Strategic Pivot (The Hack):** Rather than trying to reverse-engineer Akai's complex cryptographic signing tool for every single script revision, the strategy shifted toward a **Two-Script Architecture (Static / Dynamic)**:
    *   Generate the valid SHA-256 hash "manually", once and for all, for a strictly frozen package of core files (`autorun.json` + `tkgl_static_script.sh`).
    *   Delegate all custom user operations to a secondary sub-script completely hidden from AKAI's boot validator.

---

## 2. Hack Architecture & Directory Structure

The following diagram illustrates how the AKAI authentication system is bypassed by executing commands through an indirect sub-script call:

```text
[ USB Drive / SD Card (Root) ]
└── /autorun/
    ├── autorun.json          # Declares the static script (Do not modify)
    ├── autorun.check         # Contains the frozen SHA-256 Hash
    ├── tkgl_static_script.sh # Immutable script verified by the OS
    └── tkgl_sub_script.sh    # Your free, editable shell script
```

---

## 3. Detailed File Analysis

| File Name | Security Status | Role |
| :--- | :--- | :--- |
| `autorun.json` | 🔒 **Immutable** | Defines the system UI dialog text and sets the static execution target. |
| `autorun.check` | 🔒 **Immutable** | Holds the static 32-byte SHA-256 validation key. |
| `tkgl_static_script.sh` | 🔒 **Immutable** | Resolves directories and securely triggers the user sub-script. |
| `tkgl_sub_script.sh` | 📂 **Editable** | Holds your custom payload and arbitrary Linux shell commands. |

### A. The Manifest: `autorun.json`
This JSON file defines the system dialog text and establishes the initial execution target. **It must not be modified**, otherwise the signature key verification will fail.

```json
"scripts": [
  {
    "askQuestion": true, 
    "path": "tkgl_static_script.sh", 
    "message": "Install content? This will execute tkgl_static_script.sh", 
    "noButtonText": "no", 
    "yesButtonText": "yes"
  }
]
```
*Result:* It instructs the OS to prompt the user with a pop-up confirmation menu pointing exclusively to the static script file.

### B. The Security Lock: `autorun.check`
This validation file contains a single cryptographic footprint string:
```text
926b161aa9916041002b3f0bbb09dcc0ac0993e69fb475390de5edfccf17ac90
```
*Note:* This is the hexadecimal ASCII representation of the 32-byte SHA256 key pre-computed exclusively for the unchanged `autorun.json` and `tkgl_static_script.sh` package.

### C. The Static Pivot: `tkgl_static_script.sh`
This script acts as the core workaround mechanism. It dynamically resolves its execution directory path and evaluates whether the secondary payload script exists:

```sh
#!/bin/sh
SCRIPT_NAME=$(readlink -f "$0")
SCRIPT_DIR=$(dirname "$SCRIPT_NAME")

TKGL_SUB_SCRIPT_NAME=$SCRIPT_DIR/tkgl_sub_script.sh

echo "The KikGen Labs- Autorun for MPC family"

if [ -f "$TKGL_SUB_SCRIPT_NAME" ]
then
     . "$TKGL_SUB_SCRIPT_NAME"    # Sources and runs the sub-script
     EXIT_CODE=$?
else
    echo "Looks like there is not $SCRIPT_DIR/tkgl_sub_script.sh file here ! - exiting"
    exit 1
fi

echo "tkgl_sub_script.sh has ended with code $EXIT_CODE."
exit $EXIT_CODE
```
*Mechanism:* By using the dot symbol `. "$TKGL_SUB_SCRIPT_NAME"` (sourcing), the static script passes system control over to the custom script within the exact same shell environment, preserving full root privileges.

### D. The User Payload: `tkgl_sub_script.sh`
This is where user customization takes place. You can modify, rewrite, or inject any standard Linux commands into this file without invalidating the boot process:

```sh
#!/bin/sh
# Display msg on the console
echo "The KikGen Labs- Hello from sub script !"

# And again in a test file in /tmp
echo "The KikGen Labs- Hello from sub script !" > /tmp/autorunok2.txt
```

---

## 4. Why the Static Script CANNOT Be Modified

It is critically important to understand that you must never modify a single character, line break, or space within `autorun.json`, `autorun.check`, or `tkgl_static_script.sh`.

### Technical Breakdown:
*   The MPC OS calculates a fresh SHA-256 fingerprint of the target files when mounting the storage partition.
*   If a single byte of data is edited inside `tkgl_static_script.sh`, the **avalanche effect** of the SHA-256 hashing algorithm will output a completely unrecognized string.
*   The OS will match this new value against the static verification string embedded in `autorun.check`.
*   Because the values will no longer match, the OS security layer flags the script package as modified or corrupted and silently cancels the execution, preventing the installation dialog from rendering.

> 💡 **The Core Exploitation Logic:** The MPC security engine checks the integrity of `tkgl_static_script.sh`, but it does not monitor or recursively track external child processes or nested files loaded during runtime execution. The secondary file `tkgl_sub_script.sh` remains entirely invisible to AKAI's signature engine.

---

## 5. Future Horizons (Firmware v3.10+)

The "Static/Dynamic" deployment structure has proven completely reliable out of the box across MPC hardware models and the AKAI Force up to firmware **v3.9.1**. It remains a foundation for community-made modifications, custom patches, and SSH setups.

❗ **Important Structural System Notice:**
Development analysis suggests that this custom autorun method will face a major security overhaul and mitigation measures beginning with the **v3.10** release branch (succeeding the v3.9.1 firmware). AKAI is expected to patch this exploit path either by introducing recursive checks on called sub-shells or by changing the underlying file signature validation routines entirely. Ensure you utilize this flexibility while your devices remain on legacy v2.x / v3.9.x firmware branches.
