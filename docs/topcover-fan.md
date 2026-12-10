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

## Parameters

All parameters are in the `topcover` object of the settings file. Each is optional.

- With a `topcover` object in the file, a parameter that you omit is set to its default. Write all the values that you want to keep.
- Without a `topcover` object (the wizard, or `--components topcover` alone), an update keeps the values in use.
- After removal, a new installation starts from the defaults.

| Parameter | Default | Range | Meaning |
| --- | --- | --- | --- |
| `cool_temp_on` | 40 | 20 to 70 °C | Cooling: the fan starts at this chamber temperature, at `min_speed`. |
| `cool_temp_full` | 46 | 20 to 70 °C | Cooling: the fan reaches 100% at this temperature. |
| `cool_temp_off` | 38 | 20 to 70 °C | Cooling: a running fan stops below this temperature. |
| `hot_temp_on` | 45 | 20 to 70 °C | Heat retention: the fan starts at this temperature, at `min_speed`. |
| `hot_temp_full` | 51 | 20 to 70 °C | Heat retention: the fan reaches 100% at this temperature. |
| `hot_temp_off` | 43 | 20 to 70 °C | Heat retention: a running fan stops below this temperature. |
| `min_speed` | 0.3 | 0.1 to 1 | Speed at the start temperature. 0.3 is 30%. |

Rules that the installer checks:

- For each mode: `off` < `on` < `full`.
- Numbers only, without quotation marks or units. An unknown name stops the installation.

How the values act:

- Between `on` and `full`, the speed rises in a straight line from `min_speed` to 100%.
- The gap between `off` and `on` prevents fast on-off switching. Keep it at 2 °C or more.
- A higher `min_speed` helps if the fan does not start reliably at a low speed.
- Which mode applies comes from the slicer or the screen: the cooling modes use the `cool_` values, heat retention uses the `hot_` values.

## Set the parameters manually

This changes one file on the printer and restarts Klipper. Do it with the printer idle and cold, not during a print.

### 1. Open PowerShell in the project folder and upload

Open the extracted folder that contains `installer.py`. Type `powershell` in the File Explorer address bar and press Enter.
Use this window for every block. If a command reports an error, stop.

```powershell
if (-not (Test-Path -LiteralPath .\installer.py)) { throw "Open the folder containing installer.py first." }
$PrinterAddress = Read-Host "Printer IP from the Wi-Fi page"
$PrinterTarget = "root@$PrinterAddress"
$RemoteDir = "/userdata/ultimate-u1-ace-tuning-" + (Get-Date -Format "yyyyMMdd-HHmmss")
$UploadDir = Join-Path ([IO.Path]::GetTempPath()) ("U1TopCover-" + [guid]::NewGuid().ToString('N'))
foreach ($Name in @('installer.py', 'manifest.json', 'payload/ace.py', 'payload/filament_feed.py',
        'payload/filament_detect.py', 'payload/extruder.py', 'payload/topcover_fan_auto.cfg')) {
    $Destination = Join-Path $UploadDir $Name
    New-Item -ItemType Directory -Force -Path (Split-Path $Destination -Parent) | Out-Null
    Copy-Item -LiteralPath (Join-Path (Get-Location).Path $Name) -Destination $Destination -ErrorAction Stop
}
New-Item -ItemType Directory -Force -Path (Join-Path $UploadDir 'config') | Out-Null
scp -O -r "$UploadDir" "${PrinterTarget}:$RemoteDir"
if ($LASTEXITCODE -ne 0) { throw "Upload failed. Stop here." }
```

Enter the root password when requested. The password is not displayed while you type.

### 2. Read the values in use

```powershell
ssh $PrinterTarget "cd '$RemoteDir' && python3 installer.py status"
```

`topcover_settings` shows the values in use. `null` means that the component is not installed by this installer.

### 3. Write the settings file

Create `config\topcover.local.json` in the project folder with Notepad. Write all seven values, changed or not:

```json
{
  "components": ["topcover"],
  "topcover": {
    "cool_temp_on": 40,
    "cool_temp_full": 46,
    "cool_temp_off": 38,
    "hot_temp_on": 45,
    "hot_temp_full": 51,
    "hot_temp_off": 43,
    "min_speed": 0.3
  }
}
```

This file has no ACE settings. With `"components": ["topcover"]`, the installer does not touch the ACE integration.

### 4. Check, apply, and verify

```powershell
scp -O .\config\topcover.local.json "${PrinterTarget}:$RemoteDir/config/topcover.local.json"
if ($LASTEXITCODE -ne 0) { throw "Settings upload failed. Stop here." }
ssh $PrinterTarget "cd '$RemoteDir' && python3 installer.py check --settings config/topcover.local.json"
if ($LASTEXITCODE -ne 0) { throw "Check failed. Do not install." }
```

The check is read-only. Confirm your values under `topcover` / `settings`. Then apply them:

```powershell
ssh $PrinterTarget "cd '$RemoteDir' && python3 installer.py install --settings config/topcover.local.json"
if ($LASTEXITCODE -ne 0) { throw "Install failed. Read the rollback result and backup ID. Stop here." }
ssh $PrinterTarget "cd '$RemoteDir' && python3 installer.py status"
```

Expect `installed: true`, then your values in `topcover_settings`.
`Automatic rollback VERIFIED` means that the change failed and the previous file is back.

To undo the last change, run `python3 installer.py rollback` from the same folder. It restores the state before the last installation. If it stops with `Ready verification failed`, wait until the printer screen is ready, then run it again.

### Try a value without installing

For a test during one print, enter this in the Fluidd or Mainsail console. The value is lost when Klipper restarts.

```text
SET_GCODE_VARIABLE MACRO=_TOPCOVER_FAN_AUTO VARIABLE=temp_on VALUE=42
```

| Settings file | Console variable |
| --- | --- |
| `cool_temp_on`, `cool_temp_full`, `cool_temp_off` | `temp_on`, `temp_full`, `temp_off` |
| `hot_temp_on`, `hot_temp_full`, `hot_temp_off` | `hot_temp_on`, `hot_temp_full`, `hot_temp_off` |
| `min_speed` | `speed_min` |

The console does not check the rules above. Keep `off` < `on` < `full`.

### Do not edit the file on the printer

Do not change `topcover_fan_auto.cfg` by hand. The installer identifies the file by its hash.
It stops at the next update or removal if the file has unknown content.

### Switch the fan by hand

- When the printer is not printing, `M106 P3 S255` turns the exhaust fan on and `M106 P3 S0` turns it off, as before.
- During a print, the component sets the speed every 10 seconds. A manual `M106 P3` with a speed is ignored.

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
