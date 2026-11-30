# A13 整栋楼外观完整性 —— 复核记录（2026-11-30）

> 基准：main `0dc547ea`（已含 #115 骨架、#116 长跑、s07 预裁、D014 签字）
> 复核人：A ｜ 判据来源：`docs/ACCEPTANCE.md` v0.3.10 §2.2 + A13 行
> 本文件是**复核过程记录**，不修改 ACCEPTANCE 主表任何状态。A13 主表状态由 A 在下一次版本更新时按本记录结论回填。

## 复核结论（分级）

| 判据 | 结论 | 层级 | 依据 |
|---|---|---|---|
| A13-1 四面墙闭合 | **代码层通过；浏览器层未复核** | 源码 + C 截图 | `shell.js:130-151` 对 `MASSING[].footprint` 每条边 `buildWall`，环闭合 |
| A13-2 屋顶全覆盖 | **代码层通过；浏览器层未复核** | 源码 + C 截图 | `shell.js:154-165` 用整块 `poly` 的 `ShapeGeometry` 盖顶 + 女儿墙 |
| A13-3 无穿透 | **代码层通过；浏览器层未复核** | 源码 | 墙 `DoubleSide`、屋顶整块，无背面剔除缺口；贴墙走动态复核未做 |
| A13-4 入口可进 | **代码层通过；浏览器层未复核** | 源码 + C 截图 | `entrance-btn` 从门外→门洞→大堂→扶梯核逐层上行（`guide.js`）；连续走位过程未独立跑 |
| A13-5 1–5F 背景铺位合规 | **通过（数据层 + 代码层）** | 实库 | 见下 §A13-5 逐条 |

**为什么没有浏览器层**：本机沙箱无法创建 WebGL 上下文，六种启动配置全部失败——
`--disable-gpu` / headless swiftshader / xvfb+mesa GL / `--ignore-gpu-blocklist` / xvfb+swiftshader 均报 `EGL_NOT_INITIALIZED` 或 `WebGL blocklisted`，`canvas.getContext('webgl2')` 返回 null。
这与 11-28 复核时用的核显 `ANGLE Intel UHD` 是不同环境。**按验收规程，环境测不了记 SKIP，不记 PASS，也不记 FAIL。**
C 提供的 6 张截图（`docs/evidence/model-20261130/`）可作参考，但不是 A 独立复核产物，不据此判通过。

## A13-5 逐条（数据层可判，已判）

| 子项 | 判据 | 实测 | 结论 |
|---|---|---|---|
| 不可点击 | 点 1–5F 铺位无店卡、无导航 | `building.js:27-31` 五层 `selectable:false`；`SELECTABLE_LEVELS` 仅 f6/f7/f8；楼层条由它生成 | 代码层通过；点击行为浏览器层未复核 |
| 不挂点位 | `stores.json` 无 1–5F 记录 | 10 点位：`f8=6 / f7=3 / f6=1`，1–5F 为 **0** | **通过（实库）** |
| 不加 textureManifest 槽位 | 仍为 s01–s10 | `src/textureManifest.js` 键 = s01…s10 共 10 个，无 1–5F 新增 | **通过（源码）** |
| 楼层选择器只列 6/7/8F | 三层按钮 | `SELECTABLE_LEVELS = LEVELS.filter(l => l.selectable)` → 仅 f6/f7/f8 | **通过（源码）** |

## 复现命令（A13-5 数据层）

```bash
cd <repo>
python3 - <<'PY'
import json, re
d = json.load(open('data/stores.json', encoding='utf-8'))
arr = d if isinstance(d, list) else d['stores']
from collections import Counter
print('floors', dict(Counter(s['floor'] for s in arr)))   # {'f8':6,'f7':3,'f6':1}
print('1-5F', [s['id'] for s in arr if s['floor'] in ('f1','f2','f3','f4','f5')])  # []
src = open('src/textureManifest.js', encoding='utf-8').read()
print('slots', re.findall(r'\n  (s\d+):', src))  # s01..s10
PY
```

## 待完成（浏览器层，需有 WebGL 的环境）

1. 绕模型 4 方位各截图，确认无透空缺口（A13-1）
2. 俯视截图确认屋顶无露天（A13-2）
3. 第一人称贴墙走确认无穿模（A13-3）
4. 从入口不切层连续走进 6F+ 的过程录屏/截图（A13-4）
5. 点 1–5F 任一铺位确认无店卡、无导航（A13-5 行为层）

## 与 #117 的关系

D 的几何断言（#117）依赖被 #115 删除的旧 `floorPlan.js` 接口（`BACKDROP`/`ringSlots`/`makeSlotAt`/`nearestSlot`），已在 #117 评论 7271500269 说明适配路径，暂不合。A13-5 的数据层判定不依赖 #117。
