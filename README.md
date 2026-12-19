# Pika Display 3D Print (Bambu Lab P1S)

精灵球造型桌面展示架 3D 打印工程（**V6 最终版 · 三段穿销榫结构**），适配 **Bambu Lab P1S**（0.4 mm 喷嘴、PLA Matte、单色分盘打印），共 15 个展示托盘（托盘尺寸 **40.8 × 39.2 mm**），适合收纳展示麦当劳宝可梦联名小方盒等桌面小摆件。

<p align="center">
  <img src="images/preview.png" alt="精灵球展示架预览图" width="520" />
</p>

## 最终版直接下载（V6）

- **完整展示架 V6（7 盘整套，推荐直接打印）**：[05_P1S_V6_Full_40p8x39p2.3mf](https://github.com/LichAmnesia/pika-display-3dprint/raw/main/V6/05_P1S_V6_Full_40p8x39p2.3mf)（[查看文件](V6/05_P1S_V6_Full_40p8x39p2.3mf)）
- **单盘试装件（建议先打，确认松紧度）**：[01_P1S_V6_Joint_Test.3mf](https://github.com/LichAmnesia/pika-display-3dprint/raw/main/V6/01_P1S_V6_Joint_Test.3mf)（[查看文件](V6/01_P1S_V6_Joint_Test.3mf)）

## 打印规格

- **适配机型**：Bambu Lab P1S
- **喷嘴与耗材**：0.4 mm 喷嘴 · Bambu PLA Matte（红 / 白 / 黑）
- **托盘尺寸**：40.8 × 39.2 mm（保留白色灰边优化）
- **连接方式**：全程三段穿销榫 + 双楔芯装配，无需胶水或五金螺丝

## 全部 V6 打印文件

| 文件 | 盘数 | 说明 | 下载 |
| --- | :---: | --- | :---: |
| [05_P1S_V6_Full_40p8x39p2.3mf](V6/05_P1S_V6_Full_40p8x39p2.3mf) | 7 盘 | **完整展示架 V6**：红环 A/B、白环 A/B、白色底座、黑横梁、黑托盘与 V6 全套连接件 | [⬇️ 下载](https://github.com/LichAmnesia/pika-display-3dprint/raw/main/V6/05_P1S_V6_Full_40p8x39p2.3mf) |
| [01_P1S_V6_Joint_Test.3mf](V6/01_P1S_V6_Joint_Test.3mf) | 1 盘 | **试装盘（建议先打）**：右侧三段接头试装件，含 2.8 / 3.0 mm 横销及两套楔芯 | [⬇️ 下载](https://github.com/LichAmnesia/pika-display-3dprint/raw/main/V6/01_P1S_V6_Joint_Test.3mf) |
| [02_P1S_V6_Beam_Arc_Plates.3mf](V6/02_P1S_V6_Beam_Arc_Plates.3mf) | 5 盘 | 红环 A/B（含托盘）、白环 A/B（含中心圆/托盘）、黑横梁与 V6 穿销榫配件 | [⬇️ 下载](https://github.com/LichAmnesia/pika-display-3dprint/raw/main/V6/02_P1S_V6_Beam_Arc_Plates.3mf) |
| [03_P1S_V6_Beam_Arcs_Only.3mf](V6/03_P1S_V6_Beam_Arcs_Only.3mf) | 5 盘 | 仅红环、白环、黑横梁与 V6 穿销榫配件（不含托盘） | [⬇️ 下载](https://github.com/LichAmnesia/pika-display-3dprint/raw/main/V6/03_P1S_V6_Beam_Arcs_Only.3mf) |
| [04_P1S_V6_Beam_Upgrade.3mf](V6/04_P1S_V6_Beam_Upgrade.3mf) | 1 盘 | 黑横梁及 V6 长榫、横销、楔芯单独升级盘 | [⬇️ 下载](https://github.com/LichAmnesia/pika-display-3dprint/raw/main/V6/04_P1S_V6_Beam_Upgrade.3mf) |

## V6 组装与试装图解

![V6 三段穿销榫试装图解](images/V6_Joint_Guide.png)

- **装配顺序**：① 正面朝下压入长榫 → ② 从外侧穿入横销（先试尾部两道槽的 2.8 mm，若有晃动换一道槽的 3.0 mm）→ ③ 薄端朝下装入两枚楔芯（先试帽沿有缺口的宽松版，若易滑出再换光边标准版），轻压至稳固即可。
- **注意事项**：请勿混用旧版长榫和楔芯；遇到明显阻力或塑料发白时停下复查，避免敲击。拆卸时先拔两枚楔芯，再捏住销尾沿原路抽出横销，最后取长榫。

<details>
<summary>查看横梁穿销剖面原理图</summary>

![三段穿销榫横梁剖面图](images/V5_Cross_Pin_Guide.png)

</details>

## 整套榫卯连接结构示意

除左右两侧三段接头采用上方 V6 穿销长榫外，整套展示架其余连接部位均采用楔紧式榫卯（短蝴蝶榫 5 组：红环 2 组、黑横梁 2 组、白环 1 组；底座楔榫 2 枚）。楔芯压到稳固就停，不需要强行压到底。

![展示架榫卯连接结构示意](images/Joint_Overview_Guide.png)

## 目录结构

```text
pika-display-3dprint/
├── README.md
├── images/
│   ├── preview.png                  # 展示架成品渲染预览
│   ├── V6_Joint_Guide.png           # V6 三段穿销榫试装图解
│   ├── V5_Cross_Pin_Guide.png       # 穿销结构横梁剖面参考图
│   └── Joint_Overview_Guide.png     # 整套榫卯连接结构示意
└── V6/
    ├── 01_P1S_V6_Joint_Test.3mf
    ├── 02_P1S_V6_Beam_Arc_Plates.3mf
    ├── 03_P1S_V6_Beam_Arcs_Only.3mf
    ├── 04_P1S_V6_Beam_Upgrade.3mf
    └── 05_P1S_V6_Full_40p8x39p2.3mf
```
