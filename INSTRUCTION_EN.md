# "Alloys Boost" Mod Instructions

## Description
This mod adds an edict to Stellaris that significantly increases alloys production (+500 per month).

## Installation
1. Copy the `my_alloys` folder to your Stellaris mods directory:
   - **Windows**: `Documents\Paradox Interactive\Stellaris\mod\`
   - **Mac**: `~/Documents/Paradox Interactive/Stellaris/mod/`
   - **Linux**: `~/.local/share/Paradox Interactive/Stellaris/mod/`

2. Copy the `my_alloys.mod` file to the same `mod` directory

3. Launch the Stellaris launcher and enable the "Alloys Boost" mod in the mod list

## Usage

### Edict
The mod adds one campaign category edict:

**mod – Alloys Production Program**
- Effect: +500 alloys per month
- Cost: 10 energy (activation)
- Upkeep: 10 energy per month
- Duration: infinite (until you disable it)
- Scaling: NO (cost does not scale with empire size)

### How to activate:
1. Open the "Edicts and Campaigns" menu (button in the top panel or F4 key)
2. Go to the "Campaigns" tab
3. Find the "mod – Alloys Production Program" edict
4. Click "Activate"
5. The edict will remain active until you disable it

## Customization

If you want to modify the mod parameters, edit the file:
`my_alloys/common/edicts/00_alloys_boost_edicts.txt`

### Adjustable parameters:

**1. Alloys amount per month:**
```
modifier = {
    country_base_alloys_produces_add = 500  # Change this value
}
```

**2. Energy cost:**
```
resources = {
    category = campaigns
    cost = {
        energy = 10  # Activation cost
    }
    upkeep = {
        energy = 10  # Monthly upkeep cost
    }
}
```

## Compatibility
- Compatible with Stellaris version 4.0 and above (tested on v4.1.3)
- Compatible with all DLCs
- Compatible with most other mods
- Does not modify base game files

## Supported Languages
- English
- Русский (Russian)
- 简体中文 (Simplified Chinese)

## Technical Information
See `DETAILS.md` for detailed technical information

## Uninstalling the Mod
1. Disable the edict in-game (if activated)
2. Save the game
3. Exit the game
4. Disable the mod in the launcher
5. Delete the `my_alloys` folder and `my_alloys.mod` file from the mods directory

## Support
This mod is created for Stellaris 4.0+. If you encounter issues, check:
- Game version (must be 4.0+)
- Mod is enabled in the launcher
- No conflicts with other mods that modify alloys production

---

**Mod Version:** 1.0.0
**Compatibility:** Stellaris v4.1.3+
