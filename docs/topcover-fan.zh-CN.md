# 顶盖排风扇仓温控制（可选组件）

给装了官方顶盖的 U1 用，不需要 ACE。可以单独安装，也可以和 ACE 适配一起装。

**没有做过实际打印测试。** 只通过了离线测试，并在一台 U1 上做过模拟测试。
排风扇没有转速反馈，30% 最低转速能否可靠起转没有实测确认。

## 改了什么

| 原来 | 装上以后 |
| --- | --- |
| 切片或净化器按固定转速开排风扇。 | 转速跟随仓温（`temperature_sensor cavity`），每 10 秒检查一次。 |
| 打印结束后风扇可能一直转（切片在结束 G-code 之后又发了 `M106 P3`）。 | 打印一结束风扇就停。打印中带转速的 `M106 P3` 被忽略。 |
| 保温模式下固件强制关闭排风扇。 | 仓温超过保温阈值才开排风扇。 |

默认阈值：

| 模式 | 起转 | 全速 | 关闭 |
| --- | --- | --- | --- |
| 冷却（净化器模式 1） | 40 °C | 46 °C | 低于 38 °C |
| 保温（净化器模式 3） | 45 °C | 51 °C | 低于 43 °C |

起转到全速之间，转速从 30% 线性升到 100%。

### 保温模式下的限制

为了让排风扇能转，本组件用固件的冷却模式来跑保温。内循环风扇仍按设定转速运行，但以下固件功能在保温模式下不再生效：

- 等待仓温预热到目标温度。
- 内循环风扇故障检测。
- 滤芯使用时长累计。
- 打印结束后内循环风扇继续转 600 秒。

需要其中任何一项，就不要装这个组件。

## 安装

**向导。** 运行 `START-HERE.cmd`，选菜单 1，然后选择：

| 选项 | 安装内容 |
| --- | --- |
| 1 | 只装 ACE 适配 |
| 2 | ACE 适配 + 顶盖排风扇仓温控制 |
| 3 | 只装顶盖排风扇仓温控制。不问 ACE 相关问题，也不进入 ACE 固件阶段。 |

**手动。** 先按[手动安装](installation.zh-CN.md)第 1 到 4 节上传文件，然后指定组件：

```powershell
ssh.exe $PrinterTarget "cd '$RemoteDir' && python3 installer.py check --components topcover"
```

```powershell
ssh.exe $PrinterTarget "cd '$RemoteDir' && python3 installer.py install --components topcover"
```

两个都装时用 `--components ace,topcover`，并按手册加上 `--settings config/settings.local.json`。
不写 `--components` 时和以前一样，只安装或更新 ACE 适配。

安装器只写一个文件：`/home/lava/printer_data/config/extended/klipper/topcover_fan_auto.cfg`。
它会先备份，再重启 Klipper；Klipper 没有恢复就绪时自动还原。
固件里的 `purifier.py`、`fan.py`、`fan_generic.py` 不是已审查的版本，或者别的配置文件已经定义了同名宏时，安装器会停止。

## 参数说明

所有参数都写在设置文件的 `topcover` 对象里，都可以不写。

- 文件里有 `topcover` 对象时，没写的参数会被设成默认值，所以想保留的值都要写上。
- 文件里没有 `topcover` 对象时（向导，或只写 `--components topcover`），更新会保留当前生效的值。
- 卸载后重新安装，从默认值开始。

| 参数 | 默认值 | 范围 | 含义 |
| --- | --- | --- | --- |
| `cool_temp_on` | 40 | 20 到 70 °C | 冷却模式：仓温到这个温度时起转，转速为 `min_speed`。 |
| `cool_temp_full` | 46 | 20 到 70 °C | 冷却模式：仓温到这个温度时全速。 |
| `cool_temp_off` | 38 | 20 到 70 °C | 冷却模式：已经在转的风扇，仓温低于这个温度才停。 |
| `hot_temp_on` | 45 | 20 到 70 °C | 保温模式：仓温到这个温度时起转，转速为 `min_speed`。 |
| `hot_temp_full` | 51 | 20 到 70 °C | 保温模式：仓温到这个温度时全速。 |
| `hot_temp_off` | 43 | 20 到 70 °C | 保温模式：已经在转的风扇，仓温低于这个温度才停。 |
| `min_speed` | 0.3 | 0.1 到 1 | 起转时的转速，0.3 就是 30%。 |

安装器会检查这些规则：

- 每种模式都要满足 `off` < `on` < `full`。
- 只写数字，不加引号和单位。写了不认识的参数名，安装会停止。

这些值怎么起作用：

- 仓温在 `on` 和 `full` 之间时，转速从 `min_speed` 线性升到 100%。
- `off` 和 `on` 之间的差值用来防止风扇频繁启停，建议至少留 2 °C。
- 风扇低速起转不可靠时，把 `min_speed` 调高。
- 用哪一组值由切片或屏幕上选的模式决定：冷却模式用 `cool_` 开头的值，保温模式用 `hot_` 开头的值。

## 手动设置参数

这个操作会改写打印机上的一个文件并重启 Klipper。请在打印机空闲、冷却时做，不要在打印中做。

### 1. 在项目文件夹打开 PowerShell 并上传

打开解压后包含 `installer.py` 的文件夹，在资源管理器地址栏输入 `powershell` 回车。
下面所有命令都在这个窗口里执行。任何一条报错就停下。

```powershell
if (-not (Test-Path -LiteralPath .\installer.py)) { throw "请先进入包含 installer.py 的文件夹。" }
$PrinterAddress = Read-Host "打印机 Wi-Fi 页面显示的 IP"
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
if ($LASTEXITCODE -ne 0) { throw "上传失败，到此停止。" }
```

提示输入密码时输入 Root 密码。输入时屏幕不显示字符，这是正常的。

### 2. 查看当前生效的值

```powershell
ssh $PrinterTarget "cd '$RemoteDir' && python3 installer.py status"
```

`topcover_settings` 就是当前生效的值。显示 `null` 表示这个组件不是由安装器装上的。

### 3. 写设置文件

用记事本在项目文件夹里新建 `config\topcover.local.json`。七个值都写上，不管改没改：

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

这个文件里没有 ACE 参数。写了 `"components": ["topcover"]`，安装器就不会动 ACE 适配。

### 4. 检查、应用、验证

```powershell
scp -O .\config\topcover.local.json "${PrinterTarget}:$RemoteDir/config/topcover.local.json"
if ($LASTEXITCODE -ne 0) { throw "设置文件上传失败，到此停止。" }
ssh $PrinterTarget "cd '$RemoteDir' && python3 installer.py check --settings config/topcover.local.json"
if ($LASTEXITCODE -ne 0) { throw "检查未通过，不要安装。" }
```

检查是只读的。在输出的 `topcover` / `settings` 里确认是你写的值，然后应用：

```powershell
ssh $PrinterTarget "cd '$RemoteDir' && python3 installer.py install --settings config/topcover.local.json"
if ($LASTEXITCODE -ne 0) { throw "安装失败。记下回退结果和备份编号，到此停止。" }
ssh $PrinterTarget "cd '$RemoteDir' && python3 installer.py status"
```

应当看到 `installed: true`，随后 `topcover_settings` 里是你的值。
出现 `Automatic rollback VERIFIED` 表示修改失败，原来的文件已经恢复。

想撤销刚才的修改，在同一个文件夹执行 `python3 installer.py rollback`，它会恢复到上一次安装之前的状态。如果它停在 `Ready verification failed`，等打印机屏幕恢复就绪后再执行一次。

### 不安装，临时试一个值

想在某一次打印里试效果，可以在 Fluidd 或 Mainsail 的控制台输入下面的命令。Klipper 重启后这个值就失效。

```text
SET_GCODE_VARIABLE MACRO=_TOPCOVER_FAN_AUTO VARIABLE=temp_on VALUE=42
```

| 设置文件里的名字 | 控制台里的变量名 |
| --- | --- |
| `cool_temp_on`、`cool_temp_full`、`cool_temp_off` | `temp_on`、`temp_full`、`temp_off` |
| `hot_temp_on`、`hot_temp_full`、`hot_temp_off` | `hot_temp_on`、`hot_temp_full`、`hot_temp_off` |
| `min_speed` | `speed_min` |

控制台不会检查上面的规则，自己保证 `off` < `on` < `full`。

### 不要直接改打印机上的文件

不要手动编辑 `topcover_fan_auto.cfg`。安装器靠文件哈希识别它，内容不认识时，下次更新或卸载会停止。

### 手动开关风扇

- 不在打印时，`M106 P3 S255` 开排风扇，`M106 P3 S0` 关，和原来一样。
- 打印中，组件每 10 秒设一次转速，带转速的手动 `M106 P3` 会被忽略。

## 卸载

向导：菜单 5，再选 1。两个组件都装了时，向导会问卸载哪一个。

手动：

```powershell
ssh.exe $PrinterTarget "cd '$RemoteDir' && python3 installer.py remove-check --components topcover"
```

```powershell
ssh.exe $PrinterTarget "cd '$RemoteDir' && python3 installer.py remove --components topcover"
```

卸载只删除 `topcover_fan_auto.cfg`，ACE 适配保持不变。
`remove` 不写 `--components` 时卸载全部已安装的组件。
