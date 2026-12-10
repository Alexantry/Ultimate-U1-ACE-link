# Top cover fan control (optional component)

This component is for a U1 with the official top cover. It needs no ACE.
You can install it alone, or together with the ACE integration.

**No physical print test.** Offline checks and a simulated test on one U1 only.
The exhaust fan has no speed sensor, so the 30% minimum speed was not confirmed by measurement.

## What it changes

| Before | After |
| --- | --- |
| The slicer or the purifier turns the exhaust fan on at a fixed speed. | The speed follows the chamber temperature (`temperature_sensor cavity`), checked every 10 seconds. |
| After a print, the fan can stay on (the slicer sends `M106 P3` after the end G-code). | The fan stops when the print ends. `M106 P3` with a speed is ignored during a print. |
| In heat retention, the firmware holds the exhaust fan off. | The fan starts only above the heat-retention threshold. |

Default thresholds:

| Mode | Fan on | Full speed | Fan off |
| --- | --- | --- | --- |
| Cooling (purifier mode 1) | 40 °C | 46 °C | below 38 °C |
| Heat retention (purifier mode 3) | 45 °C | 51 °C | below 43 °C |

Between "on" and "full", the speed rises in a straight line from 30% to 100%.

### Limits in heat retention

To let the exhaust fan run, the component runs heat retention through the firmware cooling mode.
The circulation fan still runs at the requested speed. These firmware functions do not apply in heat retention:

- The wait for the chamber preheat temperature.
- The circulation fan fault check.
- The filter-hour count.
- The 600-second circulation run-on after the print.

If you need one of them, do not install this component.

## Install

**Wizard.** Start `START-HERE.cmd`, select menu 1, then select:

| Choice | Installs |
| --- | --- |
| 1 | ACE integration only |
| 2 | ACE integration and top cover fan control |
| 3 | Top cover fan control only. No ACE question, no ACE firmware stage. |

**Manual.** Upload the files as in [manual installation](installation.md), sections 1 to 4. Then name the components:

```powershell
ssh.exe $PrinterTarget "cd '$RemoteDir' && python3 installer.py check --components topcover"
```

```powershell
ssh.exe $PrinterTarget "cd '$RemoteDir' && python3 installer.py install --components topcover"
```

For both components, use `--components ace,topcover` and add `--settings config/settings.local.json` as in the manual.
Without `--components`, the installer installs or updates the ACE integration only, as before.

The installer writes one file: `/home/lava/printer_data/config/extended/klipper/topcover_fan_auto.cfg`.
It makes a backup first, restarts Klipper, and restores the previous state if Klipper does not become ready.
It stops if the firmware files `purifier.py`, `fan.py`, or `fan_generic.py` are not the reviewed ones,
or if another configuration file already defines the same macros.

## Change the thresholds

Add a `topcover` object to the settings file and install again. Keys you omit keep the default.

```json
{
  "components": ["topcover"],
  "topcover": {
    "cool_temp_on": 40, "cool_temp_off": 38, "cool_temp_full": 46,
    "hot_temp_on": 45, "hot_temp_off": 43, "hot_temp_full": 51,
    "min_speed": 0.3
  }
}
```

Rules: `off` < `on` < `full` for each mode, temperatures from 20 to 70 °C, and `min_speed` from 0.1 to 1.
`python3 installer.py status` shows the active values as `topcover_settings`.

## Remove

Wizard: menu 5, then 1. If both components are installed, the wizard asks which to remove.

Manual:

```powershell
ssh.exe $PrinterTarget "cd '$RemoteDir' && python3 installer.py remove-check --components topcover"
```

```powershell
ssh.exe $PrinterTarget "cd '$RemoteDir' && python3 installer.py remove --components topcover"
```

Removal deletes only `topcover_fan_auto.cfg`. The ACE integration stays.
`remove` without `--components` removes every installed component.
