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

## 修改阈值

在设置文件里加一个 `topcover` 对象，再安装一次。没写的键保持默认值。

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

规则：每种模式都要满足 `off` < `on` < `full`，温度范围 20 到 70 °C，`min_speed` 范围 0.1 到 1。
`python3 installer.py status` 的 `topcover_settings` 显示当前生效的值。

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
