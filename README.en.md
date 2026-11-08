# Powerful6700 0.3.8

[简体中文](README.md) | English

> [!WARNING]
>
> ### Read before use
>
> This is a free, open-source, independent research project for learning and technical discussion. It is not affiliated with, authorized by, or endorsed by Sony.
>
> ### Free software
>
> The software can be downloaded free of charge from the [project's releases page](https://github.com/wanghm105/Powerful6700-Windows/releases). There is no paid version, activation code, or dongle. The author does not offer paid camera modifications, remote installations, or unlocks and has not authorized anyone to offer these services in the author's name. Paying a third party does not mean the author participated in or approved the service.
>
> ### No official or author authorization
>
> The author has not authorized anyone to sell services, promote them, or promise warranty coverage in the name of the author or Sony. Do not impersonate Sony, the author, or an authorized service provider. Third-party charges do not imply the author's participation, endorsement, or guarantee.
>
> ### Risk and recovery
>
> Modifying a camera can cause failure to start, repeated restarts, malfunctions, or data loss. It may also affect official updates, warranty coverage, or repairs. A successful write and matching readback do not guarantee that the camera will boot. The restore functions do not guarantee recovery of a damaged camera.
>
> Operate only on a device you own lawfully or have the owner's explicit permission to modify. Back up important data first. Do not use the tool if you cannot accept the risk and possible repair costs. This disclaimer does not exclude liability that cannot legally be excluded.
>
> ### License
>
> This project is free software under GPL-3.0-only. You may use, modify, and redistribute it subject to that license. When distributing binaries covered by the license, provide the exact corresponding source and necessary build materials as required by the license. See [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for upstream and third-party licenses and attribution.

Powerful6700 is an unofficial Windows desktop tool for the **Sony A6700 (ILCE-6700), firmware 2.00**. The packaged version can be extracted and run without installing Python. The project is independent of Sony and the upstream author.

It can enable or disable some hidden features and configure the colors and menu names of four Creative Looks. The colors are approximations, not official presets or endorsements from the referenced brands.

Version 0.3.8 adds pre-write confirmations, failure messages, and diagnostic details. This version has not been retested on the author's current physical camera. Historical tests and other users' reports do not prove it will work on every camera or that its risk is identical to an older version.

> [!WARNING]
> Some operations write to the camera's internal storage and firmware-side resource partition, **not the SD card**. An interrupted write or incompatible content can leave the camera unable to start, with a black screen, or in a restart loop. This project has a recorded device failure after a write error. Backups and software restore do not guarantee recovery.
>
> Software restore requires a working, supported camera connection. If the camera cannot connect, hardware recovery or professional repair may be needed. See the upstream [hardware notes](https://github.com/xyzhangxin/sony-a6700-powerful/blob/main/硬件说明.md); their applicability and recovery results are not guaranteed.

## Supported camera

> [!IMPORTANT]
> Only the **Sony A6700 (ILCE-6700) with firmware 2.00** is supported. Do not use this tool with other models, including the A7C II, A7 IV, A7CR, or ZV-E10. The program refuses a connection when camera contents do not match; do not bypass that check.

For other cameras, see these independent projects. Their support and risks are described in their own documentation:

| Camera | Project | Scope |
| --- | --- | --- |
| A7C II | [QAQLeonard/a7c2-fl23-research](https://github.com/QAQLeonard/a7c2-fl23-research) | FL2/FL3, custom Creative Looks, electronic shutter sound, and vertical display, with a GUI |
| A7C II | [MDHan/a7c2-fl23-macos](https://github.com/MDHan/a7c2-fl23-macos) | macOS version of the project above |
| A6700 | [xyzhangxin/sony-a6700-powerful](https://github.com/xyzhangxin/sony-a6700-powerful) | Upstream macOS project on which this tool is based |
| Other | [chocotan/a7c2-re](https://github.com/chocotan/a7c2-re), [YuuLuo/a7c2-camera-tools](https://github.com/YuuLuo/a7c2-camera-tools) | Firmware research and camera-side tools |

For problems, open an [issue](https://github.com/wanghm105/Powerful6700-Windows/issues). A reviewed and sanitized diagnostic bundle is helpful.

## FL2 and FL3

The current Windows version does not provide native A6700 FL2/FL3 looks. Compatibility research has not produced a usable version, and there is no promised release date. Do not write another camera model's configuration to an A6700.

> [!IMPORTANT]
> Read the complete [operation guide](#operation-guide) before using the tool. If the software reports an error, export a diagnostic bundle first and **do not repeatedly retry the write**. Repeated writes can make recovery harder or impossible.

## Contents

- [Supported camera](#supported-camera)
- [FL2 and FL3](#fl2-and-fl3)
- [Features](#features)
- [Download and requirements](#download-and-requirements)
- [Before you start](#before-you-start)
- [Operation guide](#operation-guide)
  - [Step 1: Extract and launch](#step-1-extract-and-launch)
  - [Step 2: Prepare the driver](#step-2-prepare-the-driver)
  - [Step 3: Prepare the camera](#step-3-prepare-the-camera)
  - [Step 4: Read-only check](#step-4-read-only-check)
  - [Step 5: Enable or disable features](#step-5-enable-or-disable-features)
  - [Step 6: Backup and restore](#step-6-backup-and-restore)
- [Individual features](#individual-features)
- [Troubleshooting](#troubleshooting)
- [Validation status](#validation-status)
- [Command line and development](#command-line-and-development)
- [Older releases](#older-releases)
- [Sources and licensing](#sources-and-licensing)
- [Acknowledgements](#acknowledgements)

## Features

| Feature | Details |
| --- | --- |
| Enable or disable supported hidden features | FTP-related settings, shutter curtain close on power off, electronic shutter sound (including silent), and flexible exposure. FTP transfers can still stall after the first image. |
| Rename Creative Look menu entries | Switch the four display names to English original names or Chinese abbreviations. The full language file is backed up before writing; restoring it writes the full file back and compares it byte for byte. |
| Change four look colors | Change PT, NT, VV, and VV2 to approximations of Classic Chrome, Classic Negative, Positive Film, and Negative Film. Only color and hue distribution are changed, not tone curves. |
| Combined color and name write | Two connections with an automatic wait for reset between them, taking about two minutes. Do not disconnect the cable, remove power, or turn off the camera during the operation. |
| Restore | Disable supported features, restore colors or menu text, and back up feature states to `.a6700backup`. These backups are not full disk images and do not guarantee a complete factory restore. |
| Driver preparation | Driver components are included for offline use. The app can bind WinUSB and set up the driver for the second connection after authentication. |
| Offline self-test | Run nine checks without connecting a camera using `--offline-self-test`. |

Work still under consideration includes custom electronic shutter sounds, another strength adjustment for Classic Chrome after photo testing, improvements to the blue range, and native FL2/FL3 looks. The A6700 firmware lacks that FL2/FL3 layer, so it would need to be added; see [FL2 and FL3](#fl2-and-fl3).

The project does not provide a full firmware dump, an in-camera 3D LUT, video card-speed options, pixel shift, or active stabilization. The firmware has an in-camera LUT layer, but usable data for the photo path is unavailable, so that work is paused because constructing it could damage the camera. The upstream project tried and withdrew card-speed and active-stabilization changes after they could not be made stable.

Before a write, the program reads the camera and stops when it encounters unrecognized content. There is no force-write switch. See [docs/FEATURES.md](docs/FEATURES.md) for changes, validation, and limits for each feature.

## Download and requirements

| System | Download | Notes |
| --- | --- | --- |
| Windows 10/11 x64 | `Powerful6700-Windows-x64.zip` (about 46 MB) from [Releases](https://github.com/wanghm105/Powerful6700-Windows/releases/latest) | Extract the whole archive and run `Powerful6700.exe`. Keep `_internal` beside the executable. Python is included. |

- Checksum for v0.3.8-win.1: `e1f6449fbcb802bf983083389b022472f685d2e0413e9a68902ee6ae1337e913`.
- The first driver binding requires administrator privileges. The Chinese guide recommends running the app as administrator.
- The package contains `必读.txt` (required reading), covering extraction, Windows security prompts, drivers, and restoration. Read it before first use.
- To run from source, create a virtual environment and run `python main.py`, or double-click `启动.cmd`. See [docs/BUILD.md](docs/BUILD.md) and [requirements.txt](requirements.txt).
- Opening the app alone does not connect to or write to the camera.

## Before you start

- **Battery:** Preferably above 80%. Losing power during a write has the same consequence as disconnecting the cable.
- **USB mode:** Set the camera's USB connection to **Mass Storage (MSC)**, not MTP or another mode.
- **Connection:** Use a data-capable USB-C cable directly connected to the computer, without a dock or hub. The Chinese guide recommends a black USB 2.0 port; if a blue USB 3 port does not recognize the device, try a black port. Connect only one camera.
- **FTP:** Turn FTP off if the menu exists. If the menu is absent before the relevant feature has been enabled, select **没有 FTP 菜单，直接继续** (no FTP menu; continue) on the camera-preparation page.
- **Expected message:** During connection or driver switching, the camera may display **请检查所连接的设备** (check the connected device), and its drive letter may disappear. Follow the app's progress and logs. Do not disconnect the cable or reinstall the driver solely because of that message.
- **During a write:** Do not disconnect the cable, turn off the camera, or close the software while it is working. Follow its instructions only after it explicitly reports that reading or writing has finished.
- **Power cycle:** After every write, follow all five steps below; skipping a step can prevent settings from being saved.

> [!NOTE]
> A power cycle is required throughout the process after each write. Turning the camera off and on alone is not enough:
>
> 1. Disconnect the USB cable.
> 2. Wait for the access lamp to stop flashing.
> 3. Set the power switch to OFF and wait until the screen and access lamp are completely off.
> 4. Remove the battery and wait **at least one full minute**.
> 5. Reinsert the battery and turn the camera on.
>
> Before considering another write, check that the camera can take photos and that its menus open normally. The written changes need this cycle to load.

## Operation guide

The app interface and screenshots are currently in Chinese. Chinese labels are included below so you can match them to the app. Follow the six pages in order; the left navigation and page counter show your position. Each page has previous/next controls, and the next step remains disabled until its requirements are met.

### Step 1: Extract and launch

Extract the complete ZIP to a directory you create, for example `D:\Powerful6700`. Right-click `Powerful6700.exe` and choose **Run as administrator**. The included [必读.txt](packaging/必读.txt) covers extraction, Windows security prompts, driver installation, and restoration.

Click **开始启动检查** (start startup checks). When the checks are green and the lower-right corner says the environment is ready, acknowledge that you have read the notices. **下一步** (next) becomes available.

![Notices and startup checks](docs/images/notice.png)

The first two of the seven notices were added in 0.3.8: writes affect internal storage, and the battery must be removed for a full 60 seconds after writing. The others cover compatibility, version and validation status, device and data risks, warranty and official support, and use boundaries. Read them before acknowledging.

### Step 2: Prepare the driver

On **驱动准备** (driver preparation):

1. Click **扫描设备** (scan devices) and check that the camera's storage device is detected.
2. The driver components are bundled and do not require a network connection; on first run they are copied to the data directory.
3. Click **绑定 WinUSB** (bind WinUSB). The camera's drive letter disappearing from File Explorer after binding is expected.

During the first read-only check, the camera changes to a second connection after authentication, called **服务模式** (service mode) in the log. The app detects it and installs the driver for that connection automatically.

![Driver preparation page](docs/images/driver.png)

If installation fails, see the code 28 and missing-drive-letter entries in [Troubleshooting](#troubleshooting). Uninstall and reinstall as described; do not keep clicking repeatedly.

### Step 3: Prepare the camera

The camera-preparation page lists the menu paths for these checks:

1. Turn FTP off. If the menu is absent before first enabling the feature, select **没有 FTP 菜单，直接继续** (no FTP menu; continue).
2. Select Mass Storage (MSC) for the USB connection. Disconnect the cable before changing this setting.
3. Disable automatic power-off and ensure sufficient battery charge.
4. Connect the cable last, with only one A6700 connected.

Check all four items and click **开始只读检查** (start read-only check).

![Camera preparation page](docs/images/preparation.png)

### Step 4: Read-only check

This step does **not write to the camera**. The results show whether the camera is compatible and whether each of six features is currently enabled.

![Feature management page](docs/images/home.png)

If the app says **内容或布局不匹配，已停止** (content or layout mismatch; stopped), its structural guard has blocked the operation because the camera contents do not match what it recognizes. In 0.3.8 the results list each difference, including offset, bytes, and category. Use **复制诊断信息** (copy diagnostics) or **导出诊断包** (export diagnostic bundle). Review and sanitize the bundle before posting necessary details in an issue. **Do not try repeated writes or switch versions to keep retrying.**

### Step 5: Enable or disable features

On **功能管理** (feature management), select the features to change and click **解锁所选功能** (enable selected features) or **关闭所选功能** (disable selected features). The write process checks the camera's in-memory contents, writes the change, and reads it back for comparison.

The result page reports one of four outcomes: success, already disabled, rejected, or rolled back. After success, complete the [power cycle](#before-you-start) and check each feature on the camera. For example, after restarting, the electronic shutter sound menu should have four options; select a non-silent option and check the sound by releasing the shutter.

> [!WARNING]
> If the connection drops, the software reports an error, or the camera goes black during an operation, **stop immediately and do not click again**. Disconnect the cable, then follow the five [power-cycle steps](#before-you-start), including removing the battery for at least one minute. If the camera starts normally, perform another read-only check. A persistent black screen, repeated restart, or a camera no longer recognized by the computer may require hardware recovery or repair. The upstream [hardware notes](https://github.com/xyzhangxin/sony-a6700-powerful/blob/main/硬件说明.md) describe a recovery route; do not keep retrying.

### Step 6: Backup and restore

- **备份当前功能状态** (back up current feature state) creates an `.a6700backup` file and shows its path and checksum.
- **恢复整份备份** (restore the full backup) writes the complete saved feature state and reads it back, regardless of the features previously selected.
- Backups are accepted only for the same camera model and firmware. A different model or firmware is rejected.

After restoring, follow the same [power cycle](#before-you-start). The backup location appears at the bottom of the interface; copy the file before changing computers.

## Individual features

The functions on this page can be used separately. Every write follows the sequence write, complete readback, then power cycle. If any step is interrupted, see the dropped-connection entry in [Troubleshooting](#troubleshooting).

### Four Creative Looks

The four menu slots can be changed to approximate Fuji and Ricoh looks:

| Menu slot | Approximation |
| --- | --- |
| PT (second item) | Classic Chrome |
| NT (third item) | Classic Negative |
| VV (fourth item) | Positive Film |
| VV2 (fifth item) | Negative Film |

![Four look slots and their target colors](docs/images/looks.png)

Using official camera JPEG output as a reference, the recorded per-hue correction rates for the four looks are 81.7%, 82.7%, 81.1%, and 67.0%, respectively. These numbers measure closeness by hue; they do not mean the result looks "80% similar" to the eye. Judge the result using your own photos. Positive Film and Negative Film are currently lighter, low-saturation versions.

Colors can be changed through the interface or the command line:

```powershell
python tools/looks_apply.py --confirm yes-write   # Set the camera to Mass Storage (MSC) first
```

Colors are changed in camera runtime memory and can be seen immediately. For them to persist, follow the [power cycle](#before-you-start). **还原本页外观** (restore looks on this page) restores factory colors.

### Menu text

Menu names are a separate operation on the same page. Two naming sets are available:

- English original names: Classic Chrome / Classic Neg. / Positive Film / Negative Film.
- Chinese abbreviations: 富士CC / 富士NC / 理光正片 / 理光负片.

The names persist once written. Before writing, the program backs up the full language file, about 142 KB. Restoration writes the full file back and checks its hash. Without a local backup, only the factory short names can be restored; the interface states that this is not a byte-for-byte restore.

### Combined color and name write

The **一次写入：颜色 + 名字** (write colors and names together) card writes colors first, disconnects, waits about one minute for the camera, then reconnects to write names. It takes about two minutes; you do not need to unplug the cable between stages. The two connections are used because too much work in one connection can cause a disconnect and leave a file partially written.

- If the first stage fails, the operation stops and does not change the names.
- If the second stage fails, the colors already written remain; the app indicates that they can be rolled back separately.

> [!WARNING]
> This operation changes a firmware-side partition containing the menu text package, not the SD card. Do not disconnect the cable, remove power, or turn off the camera between stages. An interruption during the menu-text write can leave it incomplete and cause a black screen or restart loop. The first button press requires acknowledgement of this risk; the operation locks again after completion. The combined restore action is not subject to that restriction.

The camera does not have a user-editable tone-curve layer for these looks, so the tool changes color tendencies rather than producing Fuji-style S-curves. It cannot directly import `.cube` or `.dcp` files, and it does not provide a full firmware backup. See [docs/LOOKS.md](docs/LOOKS.md) and [docs/ROADMAP.md](docs/ROADMAP.md).

## Troubleshooting

| Symptom | Response |
| --- | --- |
| Camera displays **请检查所连接的设备** (check the connected device) | This can be expected. Follow app progress and logs; do not disconnect or reinstall the driver solely because of the message. |
| Stuck at **正在等待相机进入服务模式** (waiting for service mode) | Older versions could leave the camera in that connection. The current app detects the device and installs its driver, and attempts to return the camera if it fails. If necessary, unplug and reconnect the cable once. |
| Device Manager reports driver installation failure, code 28 | The authenticated device may lack a driver. Use **驱动准备 → 扫描设备 → 绑定 WinUSB** (driver preparation → scan → bind WinUSB), or repeat the read-only check once so the app can install it. |
| Camera drive letter disappears after driver binding | Expected after binding: the camera no longer appears as a removable drive and is visible to the app. To restore the drive, uninstall that device in Device Manager and reconnect once. |
| Read-only check reports a content or layout mismatch | The structural guard stopped the operation without writing. Review the difference details and copy or export diagnostics. Sanitize them before posting an issue. Do not switch versions and keep retrying. |
| Results show **结果未知** (outcome unknown) or **需要核对** (verification required) | Do not retry the write. Export diagnostics first and check the camera. If it starts, power cycle and run a read-only check. If not, see the next row. |
| Disconnect, software error, or black screen during a write | Stop: disconnect the cable, remove the battery for one full minute, and start the camera on battery power. If it starts, follow the full power cycle and repeat the read-only check. If it cannot connect, remains black, or restarts repeatedly, hardware recovery or repair may be needed; see the upstream [hardware notes](https://github.com/xyzhangxin/sony-a6700-powerful/blob/main/硬件说明.md). Do not keep retrying. |
| Can a damaged camera be restored? | Software restore requires another supported connection and write. If the camera starts and is recognized as Mass Storage (MSC), software recovery may still be possible; if not, hardware recovery may be needed. Success is not guaranteed. |
| Settings did not take effect or colors reverted | The power cycle may not have been completed. Follow all five steps in [Before you start](#before-you-start). |
| **恢复整份备份** (restore full backup) is disabled | Run a read-only check first and provide a backup from the same model and firmware. |
| Why is there no full firmware backup? | The upstream project does not provide one, and this project has not implemented one. The current feature-state snapshot is not a full disk image and cannot be relied on to recover a bricked camera. |
| When will FL2/FL3 be available? | Those slots exist but are locked in A7C II generation firmware. The A6700 firmware lacks that layer, so it would need to be added. Work is experimental and no date is promised; see [FL2 and FL3](#fl2-and-fl3). |
| Is Python required? | Not for the packaged version, which includes its runtime. Running from source requires Python 3.10 or later. |

> [!NOTE]
> Diagnostic bundles contain device information, local paths, and recent logs. Review every file before posting publicly and remove usernames, paths, device identifiers, and other private information you do not want to disclose. Do not upload raw backups or device dumps.

## Validation status

| Scope | Status recorded in the Chinese README |
| --- | --- |
| Read-only check, feature enable/disable, feature-state backup and restore | Physical-camera writes, full readback, and restart checks completed. |
| Menu text names | Tested; full-file restoration matched the factory file byte for byte. |
| Four look colors | Tested; recorded per-hue correction rates against official camera JPEGs: 81.7% / 82.7% / 81.1% / 67.0%. |
| Offline self-test and interface rendering | Recorded as tested: automated tests passed, seven pages rendered, and nine packaged self-checks passed. |
| Diagnostic differences and bundle export | Added in 0.3.8; offline tests passed, but a real blocked-device case has not been reproduced. |
| Rollback on failure | Not validated; testing requires deliberately causing the camera-side verification to fail. |
| Rejection of another model or firmware | Not validated. |
| Fresh driver installation on a new computer | Not validated. |
| Writing to the settings partition | Not validated. |
| Combined color and name write | Two sessions; a disconnect can cause a black screen, restart loop, or a bricked camera. The button is disabled by default and enabled for an operation only after acknowledging the risk. |
| Version 0.3.8 itself | Not run on the author's physical camera, which is awaiting hardware repair. Changes concentrate on confirmations, failure pages, and messages; the write path is the same code as 0.3.7. Several users have reported successful use of this version. |

Offline tests and matching byte readback do not prove that a camera will work normally in all circumstances. See [docs/VALIDATION.md](docs/VALIDATION.md).

## Command line and development

The GUI covers ordinary use. These entry points are intended for development and troubleshooting:

| Command | Purpose |
| --- | --- |
| `Powerful6700.exe` | Open the interface; launching it does not connect to or write to a camera. |
| `Powerful6700.exe --offline-self-test` | Run nine offline checks; add `--json selftest.json` for machine-readable output. |
| `Powerful6700.exe --diagnose` | Print environment diagnostics as JSON. |
| `Powerful6700.exe --inspect-once --json inspect.json` | Connect to a camera and perform one read-only check; does not write to it. |
| `Powerful6700.exe --render-pages shots` | Render seven pages as screenshots to verify the packaged interface. |

For source development:

```powershell
.\.venv\Scripts\python.exe -m pip install --no-index --find-links wheelhouse -r requirements.txt
.\.venv\Scripts\python.exe -m pytest tests -q
.\.venv\Scripts\python.exe -m PyInstaller packaging\Powerful6700.spec --noconfirm
```

| Document | Contents |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Change locations, operation sequence, and result classifications |
| [docs/DIAGNOSTICS.md](docs/DIAGNOSTICS.md) | Blocked-operation details, diagnostic bundles, and unvalidated areas |
| [docs/FEATURES.md](docs/FEATURES.md) | Each feature's entry point, changes, validation, and limits |
| [docs/VALIDATION.md](docs/VALIDATION.md) | Validated and unvalidated items and reproduction steps |
| [docs/BUILD.md](docs/BUILD.md) | Offline environment setup, packaging, and release |
| [docs/UPSTREAM-NOTES.md](docs/UPSTREAM-NOTES.md) | Differences from upstream 0.2.0 |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Comparison with upstream plans and future directions |
| [docs/PUBLISHING.md](docs/PUBLISHING.md) | Release prerequisites |

## Older releases

- [v0.3.8-win.1](https://github.com/wanghm105/Powerful6700-Windows/releases/tag/v0.3.8-win.1): Pre-write partition, byte, and rollback details; recovery guidance on failure; differences and diagnostic bundle export when blocked.
- [v0.3.7-win.1](https://github.com/wanghm105/Powerful6700-Windows/releases/tag/v0.3.7-win.1): Fixed an error during the read-only check.
- [v0.3.4-win.1](https://github.com/wanghm105/Powerful6700-Windows/releases/tag/v0.3.4-win.1): Chinese or English original names for the four look menu entries.
- [v0.3.2-win.1](https://github.com/wanghm105/Powerful6700-Windows/releases/tag/v0.3.2-win.1): Fixed feature enable/disable writes.
- [v0.3.1-win.1](https://github.com/wanghm105/Powerful6700-Windows/releases/tag/v0.3.1-win.1): Four color looks and offline driver setup.
- [v0.2.0-win.1](https://github.com/wanghm105/Powerful6700-Windows/releases/tag/v0.2.0-win.1): First Windows release.
- [All releases](https://github.com/wanghm105/Powerful6700-Windows/releases).

For a camera used with an older version, disable the features or restore the full backup before upgrading so the newer version starts from a clean state.

## Sources and licensing

- Recovery reference: upstream [hardware notes](https://github.com/xyzhangxin/sony-a6700-powerful/blob/main/硬件说明.md). Hardware work also carries risks; check applicability and seek professional repair when needed.
- Upstream: [xyzhangxin/sony-a6700-powerful](https://github.com/xyzhangxin/sony-a6700-powerful) v0.2.0, GPL-3.0-only. A runtime copy is in `third_party/a6700_unlock/`, with its license and NOTICE retained. This project provides a Windows interface and adaptations on that basis; third-party copyrights and licenses remain with their respective owners.
- This project is also GPL-3.0-only. When distributing covered binaries, provide the exact corresponding source and necessary build materials as required by the license. A tag name alone does not establish that correspondence.
- This is free, open-source software with no paid version, activation code, or dongle. The source is on [GitHub](https://github.com/wanghm105/Powerful6700-Windows), under GPL-3.0-only. A third party charging for it does not imply the author's participation or approval.
- The tool is unofficial and is not affiliated with or endorsed by Sony or the upstream author. Camera modifications can brick the device or lose settings or data.
- Do not include credentials, device backups, calibration data, or unsanitized logs in public feedback. Third-party sources and licenses are listed in the notices above.

## Acknowledgements

- [xyzhangxin](https://github.com/xyzhangxin), for the upstream Powerful6700 project, its feature table, and the write, verification, and rollback risk controls.
- [QAQLeonard](https://github.com/QAQLeonard), for A7C II Tools, which informed this project's usability and the structure and style of its README.
- [pbatard](https://github.com/pbatard), for libwdi/Zadig and Windows driver binding.
- [PySide6](https://www.qt.io/qt-for-python), [PyUSB](https://github.com/pyusb/pyusb), [libusb](https://libusb.info/), [PyInstaller](https://pyinstaller.org/), and [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE).
- The testers who connected their cameras and shared feedback and logs.

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=wanghm105%2FPowerful6700-Windows&type=Date)](https://www.star-history.com/#wanghm105/Powerful6700-Windows&Date)
