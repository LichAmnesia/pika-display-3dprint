# Pika Display 3D Print (Bambu Lab P1S)

精灵球造型桌面展示架 3D 打印工程，适配 **Bambu Lab P1S**（0.4 mm 喷嘴、PLA Matte、单色分盘打印），共 15 个展示托盘（托盘尺寸 **40.8 × 39.2 mm**），适合收纳展示麦当劳宝可梦联名小方盒等桌面小摆件。

<p align="center">
  <img src="images/preview.png" alt="精灵球展示架预览图" width="520" />
</p>

## 打印规格

- **适配机型**：Bambu Lab P1S
- **喷嘴与耗材**：0.4 mm 喷嘴 · Bambu PLA Matte（红 / 白 / 黑）
- **托盘尺寸**：40.8 × 39.2 mm（保留白色灰边优化）
- **结构特点**：全程榫卯与穿销/楔紧装配，无需胶水或五金螺丝，支持先打印试装件确认松紧度后再整套打印

---

## V6：三段穿销榫版本（推荐最新）

V6 在红环、黑横梁与白环的左右三段接头处采用**长榫 + 横销 + 双楔芯**结构，进一步防止黑横梁单独滑出，并提供 2.8 mm / 3.0 mm 横销及宽松/标准两套楔芯便于按实际打印公差选配。

### V6 打印文件

| 文件 | 盘数 | 说明 |
| --- | :---: | --- |
| [01_P1S_V6_Joint_Test.3mf](V6/01_P1S_V6_Joint_Test.3mf) | 1 盘 | **建议先打印**：右侧三段接头试装盘（含 2.8 / 3.0 mm 横销及两套楔芯） |
| [02_P1S_V6_Beam_Arc_Plates.3mf](V6/02_P1S_V6_Beam_Arc_Plates.3mf) | 5 盘 | 红环 A/B（含托盘）、白环 A/B（含中心圆/托盘）、黑横梁与 V6 穿销榫配件 |
| [03_P1S_V6_Beam_Arcs_Only.3mf](V6/03_P1S_V6_Beam_Arcs_Only.3mf) | 5 盘 | 仅红环、白环、黑横梁与 V6 穿销榫配件（不含托盘） |
| [04_P1S_V6_Beam_Upgrade.3mf](V6/04_P1S_V6_Beam_Upgrade.3mf) | 1 盘 | 黑横梁及 V6 长榫、横销、楔芯单独升级盘 |
| [05_P1S_V6_Full_40p8x39p2.3mf](V6/05_P1S_V6_Full_40p8x39p2.3mf) | 7 盘 | **完整展示架 V6**：红环 A/B、白环 A/B、白色底座、黑横梁、黑托盘与 V6 全套连接件 |

### V6 组装与试装图解

![V6 三段穿销榫试装图解](images/V6_Joint_Guide.png)

- **装配顺序**：① 正面朝下压入长榫 → ② 从外侧穿入横销（先试尾部两道槽的 2.8 mm，晃动再换一道槽的 3.0 mm）→ ③ 薄端朝下装入两枚楔芯（先试帽沿有缺口的宽松版，若易滑出再换光边标准版）。
- **注意事项**：请勿混用 V5 与 V6 的长榫和楔芯；遇到明显阻力或塑料发白时停下复查，避免敲击。拆卸时先拔楔芯，再捏住销尾沿原路抽出横销，最后取长榫。

<details>
<summary>查看横梁穿销剖面原理图（V5 剖面参考）</summary>

![V5 三段穿销榫剖面图](images/V5_Cross_Pin_Guide.png)

</details>

---

## V3：楔紧式榫卯结构

V3 重新设计为楔紧式榫卯结构，**保留原有槽口**，之前打印好的圆弧、横梁和底座都可以继续使用。三个工程均已通过 Bambu Studio 切片验证。

### V3 打印文件

| 文件 | 预计打印时间 | 预计耗材 | 说明 |
| --- | :---: | :---: | --- |
| [① Pika_P1S_V3_Joint_Test.3mf](V3/Pika_P1S_V3_Joint_Test.3mf) | 1 小时 38 分 | 48g | **建议先打印**：三种榫卯试装盘 |
| [② Pika_P1S_V3_Replacement_Kit.3mf](V3/Pika_P1S_V3_Replacement_Kit.3mf) | 1 小时 42 分 | 30g | 全套连接件替换盘（兼容既有圆弧/横梁/底座） |
| [③ Pika_Display_P1S_V3_40p8x39p2_PLA_Matte.3mf](V3/Pika_Display_P1S_V3_40p8x39p2_PLA_Matte.3mf) | 21 小时 49 分 | 821g | 完整展示架 V3 |

### V3 连接结构说明

- **短蝴蝶榫（整套 5 组）**：两端独立楔芯撑紧，减少接缝松动（红环 2 组、黑横梁 2 组、白环 1 组）。
- **长蝴蝶榫（整套 2 组）**：同时连接红环、黑横梁和白环，两端分别锁紧（左右两侧各 1 组）。
- **底座楔榫（整套 2 枚）**：增加楔块厚度，通过渐进压入消除间隙（压入底座后侧两个小槽）。

> **试装提示**：楔芯压到稳固就停，不需要强行压到底（楔芯帽留出几毫米属于正常现象）。实际紧固程度请以试装盘实测为准。

![V3 展示架榫卯试装图解](images/V3_Joint_Guide.png)

---

## 目录结构

```text
pika-display-3dprint/
├── README.md
├── images/
│   ├── preview.png                  # 展示架成品渲染预览
│   ├── V6_Joint_Guide.png           # V6 三段穿销榫试装图解
│   ├── V5_Cross_Pin_Guide.png       # 穿销结构横梁剖面参考图
│   └── V3_Joint_Guide.png           # V3 榫卯试装图解
├── V6/
│   ├── 01_P1S_V6_Joint_Test.3mf
│   ├── 02_P1S_V6_Beam_Arc_Plates.3mf
│   ├── 03_P1S_V6_Beam_Arcs_Only.3mf
│   ├── 04_P1S_V6_Beam_Upgrade.3mf
│   └── 05_P1S_V6_Full_40p8x39p2.3mf
└── V3/
    ├── Pika_P1S_V3_Joint_Test.3mf
    ├── Pika_P1S_V3_Replacement_Kit.3mf
    └── Pika_Display_P1S_V3_40p8x39p2_PLA_Matte.3mf
```
