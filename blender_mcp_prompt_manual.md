# 本项目实际使用的 Blender 协作规则

## 1. 执行方式与协作规范

- 通过 Blender Python（`bpy` / `bmesh`）、Blender MCP 和本地终端驱动建模与动画。
- 每个制作步骤保存为独立的 `.py` 脚本，保证可复现性。
- 使用 Blender 后台命令执行渲染和检查，自动读取结果。
- 无需用户手动在 Blender 视口中修改模型。
- 分阶段执行任务，等待用户 `APPROVE` 后进入下一阶段。

## 2. 文件管理与安全

- 保留原始工程，使用增量 `.blend` 文件保存不同制作阶段。
- 禁止在对话和脚本中写入 API Key。
- 使用 `RULES.md` 保存项目规范、制作进度和上下文。
- 统一管理项目资产、脚本与渲染结果。

## 3. 建模规范

- 使用米制单位，脚本中进行厘米与米的换算。
- 礼盒以底部中心为基准，正前方为 `-Y`。
- 使用 `bmesh` 按尺寸构建硬表面模型。
- 使用 Bevel、Subdivision Surface 和平滑着色改善模型表面。
- 将需要独立运动的零件拆分为独立对象或 Collection。
- 使用外部 GLB 资产辅助复杂场景搭建。

## 4. 建模工作流

- 建模前通过 `parts.json` 明确礼盒零件尺寸、坐标、材质及父子关系。
- 首次礼盒建模前等待用户确认尺寸。
- 按零件和功能拆分建模脚本。
- 根据参考图调整模型轮廓、材质和视觉比例。

## 5. 自动化检查与验收

- 制作前检查当前 Blender 场景对象名称、类型及尺寸，并截取视口图。
- 输出模型包围盒尺寸。
- 渲染主摄影机视图、3/4 视图和线框诊断图。
- 使用 BVH 检测指定几何体的相交与穿模情况。
- 对关键帧进行间距测量和视觉检查。
- 根据检查结果自动修正并重新渲染。
- 通过独立 AI（Gemini Carbon）进行交叉评审。

## 6. 渲染与动画规范

- 建模阶段先输出静帧，审批后再执行动画渲染。
- 使用 Cycles、Metal GPU 和 OpenImageDenoise。
- 使用独立 PNG 序列进行分批渲染。
- 渲染中断后检查已完成帧，执行断点续渲。
- 使用 FFmpeg 完成视频合成、编码及输出验证。

> [!IMPORTANT]
> **本地项目目录与素材清单（防止本地 Blender 找不到云端图片报错）**
> 1. 当前活跃本地项目目录：`/Users/zhangweihan/Desktop/Christmas`（若使用 `/Users/zhangweihan/Desktop/bobo_gift`，保持所有文件统一在同一活跃目录即可）。
> 2. 确保以下参考图已放入该本地目录，文件名保持一致：
>    - `asset_0a_ribbon_spec.png`（丝绸各向异性材质对标色卡）
>    - `asset_0b_box_clean.png` & `asset_0b_box_cutout.png`（提取蓝白碎花蕾丝布纹 UV 贴图 + 网页封面透明礼盒图）
>    - **第 8A 轮生成后存入**：`shot3_bloom_ref.png`（礼盒敞开双层花束盛放标准照 + 真实花瓣渐变采样源）
>    - **第 10 轮前确认放入（两段式雪林直达小屋参考图 + 现成 3D 道具）**：
>      - `shot4a_start.png`（起点：静谧蓝调雪林小径）
>      - `shot4a_end.png`（终点：林边鼠尾草绿横纹木板小屋 + 奶白法式多格玻璃双开门半开透出 2700K 暖光，替代旧版深棕木屋）
>      - **现成 `.glb` 道具库**（已实测就绪于 `/Users/zhangweihan/Desktop/Christmas/glb/`）：`christmas_tree.glb`、`christmas_tree_xmas_tree.glb`、`easter_door_wreath.glb`、`firewood_low_poly_副本.glb`、`lamp_lantern.glb`、`oil_lantern.glb`、`wooden_bench_swing.glb`
> 3. 到了**第 12 轮**把生日布置原图放进同目录（命名为 `room_source.jpg` 或直接发给它处理成 `room_real.jpg`），到了**第 14 轮**把背景音乐（命名为 `bgm.mp3` 或 `bgm.wav`）也放进同目录。
> 4. **当前恢复进度：直接从下方【第 8A 轮】接着发！**

> [!TIP]
> **本修订版已合并加固的 6 项核心防翻车补丁**
> 1. **本地路径直通**：显式绑定本地工作目录 `/Users/zhangweihan/Desktop/bobo_gift`，杜绝 ChatGPT 云端 `/mnt/data` 与你本地 Mac Blender/FFmpeg 的路径断层。
> 2. **Blender 4.x/5.x API 与 MCP 防超时护栏**：强制动态检查 `Principled BSDF` 新端口名（`Subsurface Weight`、`Sheen Weight` 等）、禁用已移除的 `use_auto_smooth`，并要求多帧动画走后台 CLI（`blender -b`）或小批次分帧渲染，彻底防止 MCP 工具调用超时卡死。
> 3. **礼盒顶面四片交叠包布拓扑伏笔**：第 4 轮明确要求 `02_Furoshiki_Floral_Wrap` 顶部做成 4 片真实交叠布角而非封死顶面，确保第 8 轮向四周花瓣式展开时不破面。
> 4. **`Curve_Love` + `Curve_You` 双曲线顺序书写**：解决单条 Curve 的 `bevel_factor_end` 会导致两词同时画出的底层限制，确保先写 `love`、停顿呼吸、再写 `you`。
> 5. **转场单次叠层 & 纯净混音保护**：明确 `shot2_wipe_out` 仅在第 14 轮合成一次；无真实拟音 `.wav` 素材时严禁用 `ffmpeg` 噪声发生器硬搓电流杂音。
> 6. **结尾房间 `scale(1.000)` 像素级零跳帧锁死**：消除原版第 12 轮（`1.000`）与第 13/15 轮（`1.035`）之间 3.5% 的斜扫错位，视频收尾与网页接管统一在 `scale(1.000)` 零误差交接后再缓慢推镜。

---

## 已完成阶段回顾（第 1–7 轮：✅ 已完成，当前从第 8A 轮继续）
- **第 1–3 轮产物**：`asset_0a_ribbon_spec.png`、`asset_0b_box_clean.png` & `asset_0b_box_cutout.png`；Shot 4 参考图已定稿为 `shot4a_start.png`（雪林）→ 新版 `shot4a_end.png`（鼠尾草绿法式玻璃门小屋）+ `/Users/zhangweihan/Desktop/Christmas/glb/` 7 件现成 `.glb` 软装道具。
- **第 4–7 轮产物**：`shot1_giftbox.blend` → `shot1_blender.mp4`；`shot2_curves_silk.blend` → `shot2_blender.mp4` + `shot2_wipe_out_01..09.png` RGBA 遮罩序列。

---

## 阶段二：Blender 真三维建模与拆解炫技制作
### 第 4 轮：切换至 Blender 直连管线 + 礼盒 4 分件三维建模 & 爆炸拆解静帧自检
- **发送时机**：确认前 3 轮的 5 张参考图已放入 `/Users/zhangweihan/Desktop/bobo_gift/` 后，**现在直接复制下方代码块发送**。

```text
PIPELINE OVERRIDE & BLENDER MCP CONSTITUTION (HIGHEST PRIORITY — READ CAREFULLY):
Stop the previous 2D image-to-video plan immediately. From this turn onward, we are producing ALL shots via REAL 3D modeling, animation, and rendering inside our connected local macOS Blender instance (`bpy` via Blender MCP), reusing the reference PNGs from Turns 1–3 strictly as UV texture sources and lighting/color reference plates.

LOCAL PROJECT WORKSPACE (MANDATORY PATH):
- Local directory on macOS: `/Users/zhangweihan/Desktop/bobo_gift`
- All Turn 1–3 reference assets (`asset_0a_ribbon_spec.png`, `asset_0b_box_clean.png`, `asset_0b_box_cutout.png`, `shot4a_start.png`, `shot4a_end.png`) are stored in this local directory. Save ALL `.blend` files, extracted textures, diagnostic/preview PNGs, RGBA passes, rendered `.mp4` clips, and the final `index.html` inside `/Users/zhangweihan/Desktop/bobo_gift`.

MANDATORY BLENDER MCP ANTI-GARBAGE & STABILITY RULES (Apply to EVERY Blender turn):
1. ZERO raw blocky primitives: Every mesh MUST use clean topology, `Bevel` + `Subdivision Surface (render_levels >= 2)`, and smooth shading. Never leave flat-shaded low-poly facets or overlapping z-fighting faces.
2. Render Engine & Color Management:
   - Resolution: `1920x1080` (16:9), `24 fps`.
   - Engine: Cycles with Apple Silicon GPU acceleration enabled (`METAL` on macOS) + OpenImageDenoise (`48–64` samples for animation with Adaptive Sampling `0.03`, `max_bounces = 6`, `use_persistent_data = True`; `96` samples for hero stills), paired with Workbench/Freestyle/Wireframe passes for our Blender Making-of breakdown overlays.
   - Color Management: `AgX` or `Filmic` (`Medium High Contrast`), exposure balanced cleanly.
   - Studio Lighting: Proper 3-point Area Light rig (large soft Key, cool soft Fill, warm Rim) — NEVER flat default grey world lighting.
3. Mandatory 3-View Self-Inspection Loop BEFORE showing me anything:
   - After executing `bpy` scripts, save an incremental `.blend` file in `/Users/zhangweihan/Desktop/bobo_gift`, render 3 diagnostic stills (`cam_render.png`, `diag_34_angle.png`, `diag_wireframe.png`), visually inspect them yourself to fix any floating gaps, mesh clipping, inverted normals, or bad UV stretching, and ONLY show me the requested polished preview stills.
   - NEVER render a multi-frame animation in a modeling turn. Always STOP and wait for my `"APPROVE"`.
4. Pure Visual Blender Breakdown Style (Zero tutorial text):
   - Showcase authentic Blender craftsmanship visually (exploded assembly guide lines, Bezier curve handles + 13-point bevel profile inset, staggered growth wireframe overlay, 3D camera rig + glowing frustum cone + PiP viewfinder, and Clay/Wireframe-to-Cycles diagonal wipe), while keeping text strictly limited to `love you` (Shot 2 ribbon) and Bobo's ending web blessing.
5. Blender 4.x/5.x API & MCP Timeout Guard:
   - Always check `bpy.app.version` first and inspect `bsdf.inputs.keys()` dynamically before assigning Principled BSDF sockets (use `"Subsurface Weight"`, `"Sheen Weight"`, `"Specular IOR Level"`, `"Transmission Weight"`, `"Coat Weight"`, `"Emission Color"` / `"Emission Strength"` in Blender 4.0+; NEVER hardcode deprecated Blender 3.x socket names or call `mesh.use_auto_smooth` which was removed in Blender 4.1+).
   - In animation turns, NEVER run an entire 86–144 frame Cycles render inside a single blocking `bpy.ops.render.render(animation=True)` MCP call (which will time out the MCP socket). Instead, render via background CLI subprocess (`blender -b <file.blend> -a`) or in small 15–20 frame batches per MCP call, verifying frame output cleanly before encoding with `ffmpeg`.

---
TURN 4 TASK — Build `shot1_giftbox.blend` (4-Part Separate 3D Floral Furoshiki Gift Box + Exploded View Check):

Model the floral fabric-wrapped rectangular gift box matching `/Users/zhangweihan/Desktop/bobo_gift/asset_0b_box_clean.png` (`width : height : depth = 2.2 : 1.0 : 1.3`) as **4 cleanly separated, independent 3D collections/objects** so they can animate from an exploded breakdown into a unified gift box:
1. `01_Inner_Box_Core`: Softly rounded rectangular inner cushion box (`Rounded Cube / Bevel + Subsurf`), warm matte ivory fabric base (`#F4F1EA`, `Roughness 0.75`, subtle cloth micro-bump).
2. `02_Furoshiki_Floral_Wrap`: Outer sculpted/cloth-draped fabric shell wrapping the box with diagonal folded lace bands + the small centered front oval woven emblem patch (clean minimal bow relief, zero text). Extract/project a clean seamless high-res pastel-blue-and-ivory floral lace texture directly from `asset_0b_box_clean.png` onto clean UVs with subtle fabric sheen & weave normal bump.
   - IMPORTANT FOR SHOT 3 CONTINUITY: Model the top surface of `02_Furoshiki_Floral_Wrap` as **4 overlapping diagonal furoshiki cloth flaps** (separate overlapping cloth layers folded neatly over the top, NOT a single welded solid box top) so those 4 flaps can smoothly part and unfold outward like petals in Turn 8 without polygon tearing!
3. `03_Top_Pastel_Blossoms`: 3D botanical cluster of delicate curved 4-and-5-petal pastel sky-blue (`#A8C8E0`) and soft lavender-lilac (`#B9A9CC`) hydrangea/delphinium blossoms with slender sage-green stems (`Subsurface Weight 0.35` for soft translucent petals — NEVER stiff spheres!).
4. `04_Cream_Champagne_Bow`: Modeled via smooth 3D Bezier/NURBS ribbon curves with a thin curved satin cross-section (`Solidify + Subsurf`): double bow loops, central knot, and two long supple draping ribbon tails (`#EFE2CA` Principled BSDF anisotropic satin shader matching `asset_0a_ribbon_spec.png`: `Roughness 0.24`, `Anisotropic 0.65`, `Sheen Weight 0.45`).

Set up soft powder-blue winter studio environment (`#AFC3D8` gradient backdrop + soft volumetric cloud planes below) and render **2 single-frame 1920x1080 preview stills** (NO video yet):
- `t4_exploded_breakdown.png`: Frame 12 look — the 4 components separated cleanly along the vertical Z-axis in an architectural Blender exploded view, with subtle crisp wireframe edge overlay (`Freestyle / Wireframe modifier` at 35% opacity) and thin technical vertical dashed alignment lines connecting the 4 parts.
- `t4_assembled_cycles.png`: Frame 45 look — all 4 parts snapped seamlessly together into the finished photorealistic Cycles 3D floral gift box, tilted gently 10 degrees in mid-air above soft powder-blue winter clouds.

HARD STOP:
Save `shot1_giftbox.blend` and show me `t4_exploded_breakdown.png` and `t4_assembled_cycles.png` ONLY. Do NOT render the video sequence yet. Wait for my "APPROVE".
```

- **你的验收清单**：
  1. 看 `t4_exploded_breakdown.png`：内盒、顶面带四片交叠折角的蓝白碎花包裹布、顶花簇、米白长尾蝴蝶结 4 个部件上下分层悬浮、带极简线框与对位虚线，不是廉价方块。
  2. 看 `t4_assembled_cycles.png`：拼合后和第 2 轮的礼盒造型、蓝白碎花布纹、长丝带尾高度一致，顶花是柔和花瓣而不是塑料圆球。
  - 满意回复 `APPROVE`，不满意把图发给我，我帮你写精确 `REROLL` 指令。

---

### 第 5 轮：Shot 1 Blender 动画渲染——爆炸拆解拼合 → 穿粉蓝云层下落（3.6s）
- **发送时机**：第 4 轮两张静帧回复 `APPROVE` 后。

```text
TURN 5 — Animate & Render Shot 1 in Blender (`shot1_blender.mp4`, 3.6s / 86 frames at 24fps):

Open `/Users/zhangweihan/Desktop/bobo_gift/shot1_giftbox.blend` and keyframe this exact 86-frame choreography:
1. Frames `1 – 26` (Exploded Blender Breakdown Hold & Orbit):
   - Hold the 4 separated components in clean vertical exploded formation while the camera performs a smooth 12-degree subtle orbital drift.
   - Display crisp subtle wireframe edge overlay + thin dashed vertical assembly axis lines between the 4 parts.
2. Frames `27 – 50` (Precision Snap Assembly & Shader Transition):
   - Animate the 4 components gliding smoothly together along Z with a gentle ease-out settle (Bezier F-curve overshoot <= 2%) into the unified gift box.
   - Smoothly fade wireframe & dashed guide lines to `0%` opacity by Frame 46 so full photorealistic Cycles fabric, translucent petals, and satin sheen take over.
3. Frames `51 – 86` (Cloud Descent & Bridge Mist):
   - The assembled gift box floats gracefully downward with a subtle 10-degree slow tilt while soft wave modifiers/hooks gently flutter the two long cream-champagne ribbon tails upward alongside 3–4 drifting 3D pastel petals.
   - From Frame `68 – 86`, soft powder-blue volumetric/alpha cloud planes (`#9BB0C7`–`#B7C8DC`) drift gently across the foreground camera lens, filling 100% of Frame 86 in smooth serene powder-blue winter cloud mist (also save Frame 86 as `shot1_last_frame.png`).

Enable Cycles Motion Blur (`Shutter = 0.5`), render all 86 frames at 1920x1080 (via background CLI `blender -b` or small frame batches to avoid MCP timeout), and encode `/Users/zhangweihan/Desktop/bobo_gift/shot1_blender.mp4` (`libx264`, `crf 16`, `yuv420p`, 24fps).

HARD STOP:
Show me `shot1_blender.mp4` ONLY and wait for my "APPROVE".
```

- **你的验收清单**：4 个分件从线框爆炸态丝滑吸合为实体碎花布艺礼盒、丝带尾轻柔飘动并自然落入粉蓝云雾 → 回复 `APPROVE` 进入第 6 轮。

---

### 第 6 轮：Shot 2 Blender 真贝塞尔双曲线 + 13 点截面写 `love you`——建模与双静帧自检
- **发送时机**：第 5 轮回复 `APPROVE` 后。

```text
TURN 6 — Build `shot2_curves_silk.blend` (Authentic Blender Dual Bezier Curves + 13-Point Ribbon Profile for `love you`):

Create a new clean Blender scene (`1920x1080`, `24fps`) matching the serene powder-blue winter cloud background (`#9BB0C7`–`#B7C8DC`) of `shot1_last_frame.png`, and build the exact Blender `"CURVES & SILK"` mechanism:

1. Master Handwriting Bezier Paths (`Curve_Love` & `Curve_You` — TWO Separate Sequential Curve Objects):
   - Construct **TWO separate smooth 3D Bezier Curve objects** (`bpy.data.curves`, `resolution_u = 36`, `bevel_factor_mapping_end = 'SPLINE'`): `Curve_Love` forming `"love"` and `Curve_You` forming `"you"`, so their `bevel_factor_end` can be animated strictly one after the other in Turn 7 (never simultaneously!).
   - Together they form elegant, flowing lowercase cursive calligraphy `love you` centered horizontally occupying ~58% of frame width, with graceful cursive loops on `l`, `o`, `v`, `e`, a natural gap before `you`, and a sweeping trailing tail off `u`.
   - Do NOT use a stiff extruded system font mesh — build true continuous Bezier curve paths!
2. 13-Point Wavy Silk Cross-Section (`Profile_13Pt_Ribbon`):
   - Create an open Bezier/Poly bevel profile curve consisting of **exactly 13 control points** arranged as a wide flat ribbon strip with micro-undulating sine waves across its width (`2–3` gentle micro-ridges across the flat profile) assigned as `bevel_object` on both `Curve_Love` and `Curve_You`, so the swept ribbon naturally catches multi-ridge silk fold highlights instead of looking like flat plastic tape!
3. Organic 3D Silk Twist & Creases (`Tilt` + `Radius` Modulation):
   - Programmatically vary per-control-point `tilt` (`-28°` to `+32°`) and `radius` (`0.65` on tight vertical loops to `1.15` on broad sweeping downstrokes) along `Curve_Love` and `Curve_You`, plus `Solidify (0.6mm)` + `Subdivision Surface`, ensuring zero ugly self-intersecting pinch artifacts on tight loops while giving every curve turn authentic 3D twisted silk depth!
4. Anisotropic Cream-Champagne Satin Shader & Rim Lighting:
   - Apply the exact warm cream-champagne satin shader matching `asset_0a_ribbon_spec.png` (`Base Color #EFE2CA`, warm taupe-gold sheen in shadow folds `#9E8460`, `Roughness 0.22`, `Anisotropic 0.7`, `Sheen Weight 0.45`) lit by a warm top-left key area light and subtle cool-blue shadow fill so the warm silk pops crisply against the powder-blue clouds.
5. Breakdown HUD Elements (Pure Visual, Zero Tutorial Text):
   - Build a toggleable/animatable `Breakdown_Overlay` collection showing:
     a. Crisp glowing orange-gold Blender Bezier curve centerline + tangent handle bars & control vertex dots along `Curve_Love` and `Curve_You`;
     b. A neat minimal top-right architectural wireframe inset frame displaying the **13-point wavy ribbon cross-section profile (`13 vertices highlighted`)**.

Run your 3-view self-check (confirming zero self-intersecting ribbon twists and 100% legible lowercase `love you`), then show me **2 single-frame 1920x1080 preview stills** (NO video yet):
- `t6_bezier_handles_preview.png`: Showing the glowing Bezier splines + control handles + top-right 13-point profile diagram while `Curve_Love` is swept into silk and `Curve_You` is mid-sweep.
- `t6_final_silk_preview.png`: Showing the completed 100% photorealistic Cycles 3D cream-champagne silk `love you` floating over the powder-blue clouds.

HARD STOP:
Save `/Users/zhangweihan/Desktop/bobo_gift/shot2_curves_silk.blend` and show me `t6_bezier_handles_preview.png` and `t6_final_silk_preview.png` ONLY. Wait for my "APPROVE".
```

- **你的验收清单**：
  1. 看 `t6_bezier_handles_preview.png`：有贝塞尔控制柄 + 右上角 13 个控制点的波浪丝带截面示意框，且能看出是从左往右依次铺开。
  2. 看 `t6_final_silk_preview.png`：`love you` 小写连笔优美清晰、拐弯处有真实的立体绸缎扭转折痕（无穿模死折），在粉蓝暮云上对比鲜明。
  - 满意回复 `APPROVE`，进入第 7 轮。

---

### 第 7 轮：Shot 2 Blender 动画渲染——画路径 → 依次铺成丝绸写字 → 3D 丝带贴镜头扫屏（3.8s）
- **发送时机**：第 6 轮回复 `APPROVE` 后。

```text
TURN 7 — Animate & Render Shot 2 in Blender (`shot2_blender.mp4`, 3.8s / 91 frames at 24fps):

Open `/Users/zhangweihan/Desktop/bobo_gift/shot2_curves_silk.blend` and animate this 91-frame sequence:
1. Frames `1 – 24` (Stage A — Drawing the Bezier Spine & 13-Point Profile):
   - Smoothly trace the glowing Bezier curve path + control handle dots sequentially across `Curve_Love` then `Curve_You`, while the minimal top-right 13-point wavy cross-section inset subtly pulses its 13 vertices into wave alignment.
2. Frames `14 – 62` (Stage B — Sequential Sweeping into 3D Twisted Silk):
   - Trailing ~12 frames behind the spine draw, animate `Curve_Love.data.bevel_factor_end` from `0.0 -> 1.0` during Frames `14 – 40` (keeping `Curve_You.data.bevel_factor_end = 0.0`), hold a natural 4-frame breath, then animate `Curve_You.data.bevel_factor_end` from `0.0 -> 1.0` during Frames `44 – 62`, while subtly easing each control point's `tilt` into its final silk fold angle so viewers watch `"love"` then `"you"` unfurl sequentially into lush 3D satin silk!
   - Smoothly fade out the Bezier helper handles and top-right profile inset between Frames `52 – 64`, while sweeping a warm key-light specular reflection across the finished silk words.
3. Frames `63 – 78` (Clean Reading Hold):
   - Hold the pure photorealistic 3D silk `love you` gently floating as the camera pushes subtly forward (`0.65s` clean reading hold).
4. Frames `79 – 91` (3D Foreground Ribbon Whip-Wipe):
   - Animate a wide, supple 3D cream-champagne satin ribbon curve sweeping diagonally right-to-left directly across the foreground camera plane (`5cm` in front of lens) so by Frame `88 – 91` the rich out-of-focus 3D satin surface fills 100% of the frame.
   - ALSO render a separate 9-frame transparent-background exit pass (`/Users/zhangweihan/Desktop/bobo_gift/shot2_wipe_out_%02d.png`, `RGBA` with `Film Transparent = True`) where that exact foreground 3D ribbon finishes sweeping off the left edge to reveal Shot 3 later in Turn 14.

Enable Cycles Motion Blur (`Shutter = 0.5`), render all 91 frames (via background CLI `blender -b` or small batches), and encode `/Users/zhangweihan/Desktop/bobo_gift/shot2_blender.mp4` (`libx264`, `crf 16`, `yuv420p`, 24fps).

HARD STOP:
Show me `shot2_blender.mp4` ONLY and confirm `shot2_wipe_out_01.png`–`shot2_wipe_out_09.png` RGBA frames are saved. Wait for my "APPROVE".
```

- **你的验收清单**：先出贝塞尔路径与 13 点截面，紧接着**先写 `love` 再写 `you`** 扭转成立体香槟丝绸，停留清晰可读后 3D 丝带带运动模糊扫满全屏 → 回复 `APPROVE` 进入第 8 轮。

---

### 第 8A 轮：Shot 3 盛放终态标准照图生图（结合第 4 轮真实 3D 礼盒 + 选定第 5 张花束例图）
- **当前进度锚点（恢复额度后直接从这里开始）**：第 1–7 轮已完成。
- **发送方式**：同时在 ChatGPT 上传 **【第 4 轮渲染出的 3D 礼盒图（Image 1）】+【选定的第 5 张花束例图（Image 2）】** 两张图，直接复制下方代码块发送：

```text
TURN 8A — Generate Shot 3 Target Keyframe Reference Plate (`shot3_bloom_ref.png`, 16:9 Image-to-Image from Our Exact 3D Box + Floral Reference):

Before building `shot3_growth.blend`, generate ONE `1920x1080` (16:9) photorealistic target keyframe image (`shot3_bloom_ref.png`) combining **Image 1 (our exact 3D floral fabric gift box from Turn 4)** and **Image 2 (the target garden-bouquet botanical reference)**:

1. Exact Gift Box Continuity (Lower Third of Frame — Medium Close-Up, ~15°–20° Gentle Three-Quarter High Angle):
   - Keep the **exact rectangular blue-and-ivory diagonal lace floral fabric box body from Image 1**, including its signature **centered front cream oval patch with the thin brown bow emblem** clearly visible and unobstructed!
   - Show the **4 top envelope-style triangular floral cloth flaps** cleanly folded/parted open outward over the top rim like soft fabric lapels (the front triangular flap drapes gently forward just ABOVE the oval brown-bow emblem without covering it), revealing a wide open interior mouth.
   - The slender (`~1.2 cm` narrow) warm ivory-cream satin ribbon (`#EFE2CA`) from Image 1 has untied and drifts gracefully upward near the upper frame edge.

2. Lush Two-Tier Botanical Bouquet Emerging from Inside the Opened Box (Mapped from Image 2 + Harmonized with Image 1):
   - **3 graceful arching upper flower spikes** rising from the box:
     a. Left tall arching **pastel sky-blue Delphinium (`飞燕草`) spike** (`#9EC2E6`–`#C4DCF2`, full 5-petal blooms lower down tapering to pale green-ivory buds at the tip);
     b. Center-back **icy-blue/ivory Stock (`紫罗兰`) & fresh slender sage-green shoots**;
     c. Right sweeping **soft lavender-lilac Stock spike** (`#C5B4D9`) with airy green leaves.
   - **Lush overflowing lower floral mound** nestling thickly over the opened box rim:
     - Periwinkle-sky-blue & soft lilac 4/5-petal **Hydrangea clusters** (`#A8C8E0` / `#B9A9CC`) + delicate **white pearl-bud sprigs** (echoing Image 1's original top flowers!), paired with **cupped warm cream-ivory Ranunculus (`洋牡丹`, `#F6EFE0`)**, an **open 6-petal cream-ivory Tulip** with soft buttery center, and **pale ice-blue/ivory Roses**.
   - STRICT CLEANUP: Replace any pink carnations from Image 2 with warm cream-ivory or pale ice-blue blooms (strictly zero pink, zero paper wrapping cone, zero florist paper card, zero text!).

3. Matched Powder-Blue Cloud Environment & Lighting:
   - Keep the **exact serene powder-blue winter sky with soft wispy white clouds (`#9CB5CE`–`#DCE5F0`)** from Image 1 (slightly brighter airy winter daylight with soft side-back rim light making petals softly translucent), with 8–10 loose pastel-blue and cream petals drifting upward in shallow depth of field.

HARD STOP:
Generate and show me `shot3_bloom_ref.png` ONLY. Do NOT touch Blender yet. Wait for my "APPROVE".
```

- **你的验收清单**：正面椭圆棕色蝴蝶结铭牌清晰未被遮挡、4 片三角包布自然外翻、无粉色康乃馨、无花店纸卡文字、上方 3 枝蓝/白/淡紫花穗 + 下方满溢花簇置身同款粉蓝白云背景 → 满意后**将该图下载保存到你当前本地项目目录（如 `/Users/zhangweihan/Desktop/Christmas/shot3_bloom_ref.png`）**，进入第 8B 轮。

---

### 第 8B 轮：Shot 3 布盒解结 + 采样花瓣贴图 + 3 根花枝错帧生长——Blender 建模与双静帧自检
- **发送时机**：第 8A 轮图片确认并已在本地保存为 `shot3_bloom_ref.png` 后。

```text
APPROVE `shot3_bloom_ref.png`! I have saved `shot3_bloom_ref.png` into our local project folder (`/Users/zhangweihan/Desktop/Christmas/`).

TURN 8B — Build `shot3_growth.blend` Matched to `shot1_giftbox.blend` + `shot3_bloom_ref.png`:

Open our existing `shot1_giftbox.blend` in our active local project folder and save as `shot3_growth.blend` (`1920x1080`, `24fps`), preserving the exact box textures, front cream oval brown-bow emblem, slender cream satin ribbon shader, white pearl-bud twigs, and serene powder-blue wispy-cloud environment (`#9CB5CE`–`#DCE5F0`). Load `shot3_bloom_ref.png` from our local project folder as both camera framing reference AND real petal gradient texture source:

1. Envelope-Flap Unfolding & Slender Bow Untying Rig (100% Continuous with `shot1_giftbox.blend`):
   - Keep the lower floral lace box walls and **front oval brown-bow emblem** intact and clearly visible in medium close-up (`~18°` gentle 3/4 high angle).
   - Rig the **4 top envelope-style triangular cloth flaps** of `02_Furoshiki_Floral_Wrap` via smooth Armature bones / Shape Keys so they peel and fold gracefully outward over the top rim (keeping the front flap neatly above the front oval bow emblem without covering or clipping into it!).
   - Animate/rig the slender (`~1.2 cm`) `04_Cream_Champagne_Bow` so its knot loosens and ribbon loops/tails glide smoothly upward out of the upper frame, while seamlessly integrating `03_Top_Pastel_Blossoms` (including the delicate white pearl-bud sprigs) into the expanding outer rim of the bouquet.

2. Real Texture-Sampled Non-Plastic 3D Blossoms (Anti-Pinecone Rule):
   - Extract/sample soft radial color-gradient petal textures from `shot3_bloom_ref.png` (warm buttery-cream core -> translucent ivory edge; creamy center -> sky-blue `#A8C8E0` edge; soft lavender-lilac `#C5B4D9` gradient) and apply them with `Principled BSDF` (`Subsurface Weight 0.38`, `Roughness 0.34`, subtle micro-vein bump) onto smooth subdivided curved 3D petals (`Subsurf >= 2`) — NEVER flat solid-color cones or stiff spheres!
   - Model clean multi-variety 3D botanical assets matching `shot3_bloom_ref.png`:
     a. **4/5-petal curved Hydrangea florets + dainty white pearl-bud sprigs** forming the lush overflowing lower rim cushions;
     b. **Cupped multi-layered Cream-Ivory Ranunculus, 6-petal open Cream Tulip (with warm golden-cream stamens), and pale Ice-Blue/Ivory Roses** nestled prominently in the lower-center foreground;
     c. **5-petal spurred Sky-Blue Delphinium florets + tapered tip buds** and **Icy-Ivory / Lavender-Lilac Stock florets** with fresh sage-green stems and slender leaves.

3. Staggered 3-Spike Growth & Root-to-Tip Unfurling Rig:
   - Inside the opened envelope flaps, rig the lower overflowing floral cushion + **3 primary arching upper spikes** matching `shot3_bloom_ref.png`:
     - `Stem_A` (Left tall arching Sky-Blue Delphinium spike — starts Frame 16);
     - `Stem_B` (Center-back Icy-Ivory Stock & slender sage-green shoots — starts Frame 18);
     - `Stem_C` (Right sweeping Lavender-Lilac Stock spike — starts Frame 20).
   - Drive stem extension (`Trim Curve` / `bevel_factor_end`) and instanced blossom/leaf local scale & petal-open angle smoothly from `0 -> 1` **from root outward to tip** (large lower blossoms open first while tip buds stay dainty and tapered).

4. Pure Visual Keyframe Breakdown HUD (Zero Text) & Drifting Petals:
   - Toggleable early-growth breakdown overlay: thin glowing internal spline curves inside `Stem_A/B/C` + a minimal sleek bottom timeline bar graphic with **3 staggered diamond keyframe markers** pulsing sequentially.
   - Turbulence-driven emitter releasing 35+ curved 3D pastel-blue, lilac, and cream petals drifting upward toward the lens (ready to dissolve into soft winter snow bokeh at the end of Turn 9).

Run your mandatory 3-view diagnostic self-check (verifying zero clipping around the 4 unfolded envelope flaps and front oval emblem, plus lush botanical fullness matching `shot3_bloom_ref.png`), then show me ONLY **2 single-frame 1920x1080 preview stills** (NO video yet):
- `t8_staggered_growth_hud.png`: Frame 28 preview — 4 top triangular envelope flaps folding open above the front oval emblem, `Stem_A/B/C` mid-growth with glowing spline highlight & bottom 3-diamond staggered keyframe bar graphic.
- `t8_full_bloom_cycles.png`: Frame 68 preview — pure photorealistic Cycles render matching the lush two-tier bouquet, translucent petal gradients, and powder-blue cloud daylight of `shot3_bloom_ref.png`.

HARD STOP:
Save `shot3_growth.blend` and show me `t8_staggered_growth_hud.png` and `t8_full_bloom_cycles.png` ONLY. Wait for my "APPROVE".
```

- **你的验收清单**：
  1. `t8_staggered_growth_hud.png`：四片信封式顶盖折页在椭圆蝴蝶结铭牌上方自然翻开，3 根主花穗错帧长出并带极简三菱形关键帧时间轴图形示意。
  2. `t8_full_bloom_cycles.png`：采样了真实花瓣渐变的浅天蓝飞燕草、淡紫紫罗兰、奶白洋牡丹/郁金香与绣球层次饱满通透（无塑料松果感）。
  - 满意回复 `APPROVE`，进入第 9 轮。

---

### 第 9 轮：Shot 3 Blender 动画渲染——错帧生长盛放 → 花瓣飞满镜头化作白雪（4.2s）
- **发送时机**：第 8B 轮回复 `APPROVE` 后。

```text
TURN 9 — Animate & Render Shot 3 in Blender (`shot3_blender.mp4`, 4.2s / 101 frames at 24fps):

Open `shot3_growth.blend` in our active local project folder and render the 101-frame sequence:
1. Frames `1 – 16`: Slender cream-champagne bow smoothly unties and floats upward while the 4 top envelope-style pastel-blue floral lace cloth flaps gently fold open above the front oval brown-bow emblem. Render `shot3_blender.mp4` with a **CLEAN unobstructed start** (do NOT bake `shot2_wipe_out` into `shot3_blender.mp4` here — `shot2_wipe_out` will be composited once during Turn 14 master editing).
2. Frames `16 – 56`: `Stem_A` (f16), `Stem_B` (f18), `Stem_C` (f20) and the overflowing lower floral mound extend upward with staggered momentum as leaves and texture-sampled blossoms unfurl smoothly from root to tip; show the sleek 3-diamond staggered keyframe timeline bar & spline highlight cleanly from Frames `16 – 40`, then fade the HUD cleanly to `0%` so pure Cycles petals fill the frame.
3. Frames `57 – 101`: Smooth forward camera push right into the overflowing bouquet as dozens of 3D pastel blue, lilac, and cream petals lift and swirl across the lens with shallow depth-of-field bokeh, smoothly cooling and dissolving into soft full-screen winter twilight snow bokeh (`#D4E0EE`–`#F2F6FA`) by Frame 101.

Enable Cycles Motion Blur (`Shutter = 0.5`) & Depth of Field (`f/2.2`), render 101 frames (via background CLI `blender -b` or small batches), and encode `shot3_blender.mp4` (`libx264`, `crf 16`, `yuv420p`, 24fps) in our active local project folder.

HARD STOP:
Show me `shot3_blender.mp4` ONLY and wait for my "APPROVE".
```

- **你的验收清单**：丝带解结 → 3 根花枝错帧生长、叶片花瓣从根向外舒展 → 镜头推进漫天花瓣自然化作柔焦冬雪 → 回复 `APPROVE` 进入第 10 轮。

---

### 第 10A 轮（中段验收点）：搭建鼠尾草绿法式小屋主建筑 + 导入落地 7 件 `.glb` 软装道具（双静帧自检）
- **发送时机**：第 9 轮回复 `APPROVE` 后。**发送前确认 `shot4a_end.png` 及 `/Users/zhangweihan/Desktop/Christmas/glb/` 下的 7 个 `.glb` 文件均已就位！**
- **为什么要拆成 10A + 10B**：先把最容易出现比例、朝向、穿模和透明通道问题的“小屋 + 7 件 `.glb` 道具”单独做稳验收，再铺雪林、丝带和双机位，每轮脚本精简一半，彻底防 MCP 超时和返工。

```text
TURN 10A — Build `shot4_forest_campath.blend` Part 1 (Hero Sage-Green French Cottage + Local `.glb` Prop Import, Normalization & Lighting Checkpoint):

Load `shot4a_end.png` from `/Users/zhangweihan/Desktop/bobo_gift` (our active local project folder) as our visual blueprint for the hero winter cottage. Do NOT build the long snow forest corridor, ribbon trail, or God-view camera rig yet — focus 100% on perfecting the hero cottage + all 7 local `.glb` props first!

1. True 3D Sage-Green French Cottage Architecture (`Hero_Sage_Cottage`, sitting on a clean snow clearing pad at world origin):
   - Muted sage-green horizontal clapboard siding (`#8F9B87`, clean beveled planks with subtle wood grain bump) and crisp cream-ivory corner/window/door trim (`#EFE8DA`).
   - Asymmetrical snow-covered pitched gable roof with thick overhanging snow blanket + warm `2700K` roofline fairy-light bulb curve + lush pine-and-fairy-light garland draped above the doorway.
   - Large left multi-pane cream-ivory window with glowing sheer warm curtains and `2700K` interior fairy lights + snow-dusted window box garland below.
   - Two low snow-dusted wooden porch steps leading up to **true 3D cream-ivory multi-pane French glass double doors**: left glass door closed, **right glass door swung ajar inward ~35°** spilling rich volumetric `2700K` golden-amber light (`#E8B872`) from a warm lit interior threshold box onto the porch steps and snow.
   - Blue-hour winter twilight lighting (`#1E324A`–`#2F4B69` cool sky fill contrasting with warm `2700K` cottage glow).

2. MANDATORY `.glb` EXTERIOR PROP IMPORT & AUTO-NORMALIZATION PIPELINE (Load directly from `/Users/zhangweihan/Desktop/Christmas/glb/`):
   Write a reusable helper `import_and_normalize_glb(filepath, target_height_m, location_xyz, rot_z_deg=0)` that imports via `bpy.ops.import_scene.gltf(filepath=filepath)`, parents all imported root nodes under a clean Empty, computes the **true world-space bounding box** across all child meshes (`matrix_world @ corner`), uniformly scales the root Empty to match `target_height_m`, shifts its bottom `min_z` flush onto `location_xyz[2]` (zero floating, zero sinking!), and preserves full PBR textures.
   - **Cycles Alpha & Instancing Guards (CRITICAL)**:
     - Set `scene.cycles.transparent_max_bounces = 32` (prevents black shadows inside overlapping `alphaMode: BLEND` pine-needle cards on the imported Christmas trees!).
     - Import each repeated `.glb` **ONCE** as a master asset and create **Linked Duplicates** (sharing mesh data blocks) for additional placements to keep VRAM lean.
     - Add a subtle upward-facing procedural snow-dusting shader mix (`Geometry.Normal.Z > 0.48` blended toward cool-white snow `#DCE6F2`) onto outdoor prop materials so imported assets blend organically into the snowy night.
   - **Exact 7 `.glb` Asset Placements matching `shot4a_end.png`**:
     1. `/Users/zhangweihan/Desktop/Christmas/glb/christmas_tree.glb` (`11.4 MB`, already has emissive lights): Place 2 linked instances flanking the doorway/porch (`target_height_m = 1.25 m` left of door, `1.15 m` right of door).
     2. `/Users/zhangweihan/Desktop/Christmas/glb/christmas_tree_xmas_tree.glb` (`6.7 MB`, non-emissive): Place 2 smaller linked instances flanking the porch steps (`target_height_m = 0.68 m` front-left, `0.62 m` front-right) and wrap a subtle spiral of tiny `2700K` emissive fairy-light micro-bulbs around each so they glow warmly like the reference.
     3. `/Users/zhangweihan/Desktop/Christmas/glb/easter_door_wreath.glb` (`6.9 MB`): Mount centered vertically on the closed **left cream-ivory French glass door** (`target_height_m = 0.56 m`, oriented flush against the outer glass/mullion face).
     4. `/Users/zhangweihan/Desktop/Christmas/glb/firewood_low_poly_副本.glb` (`3.1 MB` — preserve exact UTF-8 filename): Place neatly stacked on the snow against the **lower-left cottage wall** under the large lit window (`target_height_m = 0.55 m`).
     5. `/Users/zhangweihan/Desktop/Christmas/glb/lamp_lantern.glb` (`7.1 MB`): Place 2 linked instances as the **twin wall lanterns** flanking the French double doors (`target_height_m = 0.42 m`), embedding a real Blender `Point Light (2700K, 35W, radius 0.08m)` inside each lantern housing.
     6. `/Users/zhangweihan/Desktop/Christmas/glb/oil_lantern.glb` (`0.08 MB`): Place 3 linked instances as the **warm glowing porch/step candle lanterns** (`target_height_m = 0.30 m` left step, `0.30 m` right step, `0.24 m` ground right of step), embedding a real Blender `Point Light (2700K, 15W, radius 0.05m)` inside each.
     7. `/Users/zhangweihan/Desktop/Christmas/glb/wooden_bench_swing.glb` (`52.6 MB`, 117k tris — **SINGLE INSTANCE ONLY, NEVER duplicate**): Place on the snow at the **front-right of the cottage** (`target_height_m ~ 0.95 m` seat/backrest scale, angled gently toward the path). Inspect its sub-meshes after import: if it includes tall overhead swing chains/A-frame bars, hide/remove the swing frame so it reads cleanly as the cozy rustic porch bench from `shot4a_end.png`!

Run your diagnostic check on scale, grounding, orientation, and alpha rendering, then show me ONLY **2 single-frame 1920x1080 Cycles preview stills** (NO forest corridor, NO ribbon, NO animation yet):
- `t10a_cottage_front.png`: Eye-level front hero view of the sage-green cottage + all 7 `.glb` props matching `shot4a_end.png`.
- `t10a_cottage_detail.png`: Closer 3/4 view of the porch steps, ajar French glass door, door wreath, Christmas trees, glowing lanterns, and right-side bench to verify zero floating/clipping and clean pine-needle alpha transparency.

HARD STOP:
Save `shot4_forest_campath.blend` in `/Users/zhangweihan/Desktop/bobo_gift` and show me `t10a_cottage_front.png` and `t10a_cottage_detail.png` ONLY. Wait for my "APPROVE" before building the snow forest, ribbon, and camera path!
```

- **你的 10A 验收清单**：
  1. 看 `t10a_cottage_front.png`：鼠尾草绿木屋整体比例、屋顶积雪、左侧暖窗与右侧半开玻璃门还原 `shot4a_end.png`。
  2. 看 `t10a_cottage_detail.png`：7 件 `.glb` 道具全部稳稳落地不悬空、方向没反（尤其花环贴正左门、长椅朝前且没有多余大秋千架）、圣诞树松针无死黑块、壁灯与落地灯笼发出真实暖光。
  - 有任何穿模/偏大偏小直接让它微调；满意回复 `APPROVE` 进入第 10B 轮！

---

### 第 10B 轮：在验收小屋基础上搭建雪林走廊 + 贴地丝带 + 双机位上帝视角路径与画中画自检
- **发送时机**：第 10A 轮小屋与 `.glb` 道具回复 `APPROVE` 后。

```text
TURN 10B — Complete `shot4_forest_campath.blend` Part 2 (Snow Forest Corridor + Flat Snow-Draped Ribbon + Dual-Camera Path/Frustum & PiP Checkpoint):

Open our approved `/Users/zhangweihan/Desktop/bobo_gift/shot4_forest_campath.blend` and KEEP `Hero_Sage_Cottage` and all 7 approved `.glb` props 100% locked intact! Load `shot4a_start.png` as reference for the approaching forest trail, and now build the surrounding forest corridor, flat ribbon, and dual-camera rig leading directly into our approved cottage:

1. Snow Forest Terrain & Trees (`Snow_Terrain` & `Snow_Forest`):
   - Extend `Snow_Terrain` seamlessly forward from the cottage clearing into a continuous subdivided 3D S-curving snowy forest trail with rolling roadside snowdrifts (`Subsurface Weight 0.4`, cool twilight blue ambient `#1E324A`–`#2F4B69`, subtle powder-snow micro-sparkle) + drifting 3D snow particles and `Principled Volume` winter mist (`density 0.028`).
   - Frame the S-curving trail and surround the cottage clearing with snow-dusted white birch trunks and layered snow-capped evergreen spruce/pine trees matching `shot4a_start.png` and `shot4a_end.png`.

2. Snow-Draped Ribbon Physics (`Ribbon_Trail` — CRITICAL):
   - Model a wide, supple 3D NURBS/Bezier warm cream-champagne satin silk ribbon (`#EFE2CA`, anisotropic woven silk sheen catching cool sky fill + warm `2700K` doorway bounce, **ZERO self-emission LED glow**).
   - **STRICT FLAT SNOW-DRAPED POSTURE**: Using `Shrinkwrap` / surface-offset curve binding (`+0.4 cm` micro-clearance), keep the ribbon **lying flat, wide, and horizontally draped directly over the undulating powdery snow contours** in graceful S-curves (NEVER floating mid-air, NEVER standing vertically on its edge!), winding through the forest, **climbing smoothly up the two front porch steps, and slipping inside through the ajar right-hand French glass door**!

3. Authentic Blender `"CAMERA PATH"` Dual-Camera Setup:
   - `Cam_Main_Cinema` (`32–35mm`, `f/2.0`): Constrained via `Follow Path` along `Camera_Spline` (`~22–28 cm` low cinema angle above the snow), gliding smoothly behind the flat S-curving ribbon from the snow forest straight up the sage-green cottage porch steps and through the ajar right French glass door (hide all helper rig overlays from `Cam_Main_Cinema` so its lens feed stays 100% pure cinema!).
   - `Cam_GodView_Viewport`: Elevated 3/4 overhead architectural view overlooking the snowy forest corridor, rendering the Blender viewport breakdown showing:
     a. The glowing golden-orange **3D Camera Path Spline (`Camera_Spline`)** winding through the forest toward the cottage;
     b. The visible **3D Camera Rig Mesh + translucent glowing golden View Frustum Pyramid** attached to `Cam_Main_Cinema` moving along the spline!

Render and show me ONLY **2 single-frame 1920x1080 preview stills** (NO video yet):
- `t10b_campath_pip_preview.png`: Frame 24 composite preview — Main canvas shows `Cam_GodView_Viewport` (overhead 3D snowy forest + glowing camera spline + moving 3D camera icon & frustum cone), with a crisp bottom-right Picture-in-Picture (`PiP`) viewfinder (`36%` width, `1.5px` warm-ivory border) showing the live synchronized pure cinema view from `Cam_Main_Cinema`!
- `t10b_doorway_entry_preview.png`: Frame 118 fullscreen preview from `Cam_Main_Cinema` — approaching our approved sage-green cottage as the flat snow-draped ribbon climbs the two porch steps and slips through the ajar right cream-ivory French glass door into warm `2700K` golden light.

HARD STOP:
Save `shot4_forest_campath.blend` and show me `t10b_campath_pip_preview.png` and `t10b_doorway_entry_preview.png` ONLY. Wait for my "APPROVE".
```

- **你的 10B 验收清单**：
  1. `t10b_campath_pip_preview.png`：主画面俯瞰 3D 雪林路径与发光视锥体移动，右下角画中画实时同步纯净雪林第一视角（画中画内不穿帮显示摄影机线框）。
  2. `t10b_doorway_entry_preview.png`：香槟米白丝带**平铺贴地**顺着雪林蜿蜒爬上两级台阶、钻进半开的右侧玻璃门（不悬空、不竖立、不穿模门框）。
  - 满意回复 `APPROVE`，进入第 11 轮渲染 6.0s 完整动画！

---

### 第 11 轮：Shot 4 Blender 动画渲染——上帝视角画中画 → 放大全屏穿雪林直达鼠尾草绿小屋暖光玻璃门（6.0s）
- **发送时机**：第 10 轮回复 `APPROVE` 后。

```text
TURN 11 — Animate & Render Shot 4 Dual-Camera Sequence (`shot4ab_blender.mp4`, 6.0s / 144 frames at 24fps):

Open `shot4_forest_campath.blend` in our active local project folder and render/composite this 144-frame (`6.00s`) sequence (via background CLI `blender -b` or small frame batches):
1. Render both synchronized streams (`Cam_Main_Cinema` full 144-frame Cycles pass, and `Cam_GodView_Viewport` frames `1 – 54` showing the moving 3D camera rig + frustum cone along `Camera_Spline`).
2. Seamless PiP-to-Fullscreen Choreography:
   - **Frames `1 – 42` (`0.00s – 1.75s`)**: Display `Cam_GodView_Viewport` full-frame with the synchronized `Cam_Main_Cinema` Picture-in-Picture viewfinder anchored cleanly in the bottom-right (`36%` width) as the camera rig glides along the snowy birch & pine trail.
   - **Frames `43 – 54` (`1.75s – 2.25s`)**: Smoothly animate the bottom-right PiP viewfinder expanding (`easeInOutCubic`) to `100%` fullscreen (`1920x1080`) with zero jump, taking over as the full cinematic snow-forest tracking shot!
   - **Frames `55 – 144` (`2.25s – 6.00s`)**: Fullscreen low-angle `Cam_Main_Cinema` glides smoothly behind the flat snow-draped S-curving cream-champagne ribbon out of the winter forest clearing, past the `.glb`-dressed porch (lit Christmas trees, glowing candle & wall lanterns, bench, firewood, door wreath), up the two wooden porch steps and straight through the **ajar right cream-ivory multi-pane French glass door**; from **Frames `126 – 144`**, rich `2700K` golden volumetric light (`#FFF3D6` / `#E8B872`) blooms naturally across `100%` of the lens into a full-screen warm golden overexposure bridge frame (ensuring a completely seamless light-wash transition into Shot 5's interior birthday room!).

Enable Cycles Motion Blur (`Shutter = 0.5`), encode `shot4ab_blender.mp4` (`libx264`, `crf 16`, `yuv420p`, 24fps) in our active local project folder.

HARD STOP:
Show me `shot4ab_blender.mp4` ONLY and wait for my "APPROVE".
```

- **你的验收清单**：前 1.75 秒俯瞰摄影机沿雪林路径移动+画中画同步联动 → 画中画丝滑放大成全屏 → 贴着平铺丝带一路滑向**精致 `.glb` 软装的鼠尾草绿小屋**、爬上台阶钻进半开法式多格玻璃门并化作 100% 满屏 2700K 暖金光 → 回复 `APPROVE` 进入第 12 轮。

---
### 第 12A 轮（前置核心记忆资产）：照片回忆墙 & 手工立体相框——正交 UV 贴图预处理 + 独立 3D 建模

#### 12A-1：图生图生成 0° 正交 UV 纹理底图（分别上传照片墙原图、手工相框原图各跑一次）

```text
Edit this uploaded photo into a clean, perfectly flat, front-facing orthographic texture plate of the white-framed photo collage board ONLY, ready for 3D UV texture mapping in Blender:

1. Perspective & Geometry Correction (CRITICAL):
   - Straighten and de-skew the entire white-framed rectangular photo collage board so it faces directly forward (0-degree orthographic front view) with perfectly straight, parallel horizontal and vertical frame edges.
   - Remove all surrounding room clutter, floor, balloons, ribbons, or any objects overlapping or blocking the edges/corners of the frame; place the straightened rectangular board cleanly centered against a plain solid neutral light-grey background (`#E5E5E5`) with a thin even margin around the frame.

2. 100% STRICT PHOTO & FACE PRESERVATION (DO NOT ALTER MEMORIES):
   - Preserve EVERY single small photograph inside the collage grid, its exact grid position, colors, poses, and people's real faces as faithfully as possible to the uploaded image.
   - Do NOT invent new photos, do NOT replace or stylize faces, do NOT turn it into a cartoon/illustration, and do NOT add any text, watermarks, or borders that are not on the real board.

3. Even Studio Texture Lighting (For 3D Relighting):
   - Gently balance the lighting evenly across the entire board: remove harsh specular glare, uneven dark cast shadows from nearby balloons, and dim corner falloff, keeping natural warm photographic tones and crisp, sharp details on the white grid dividers and outer frame.
```

#### 12A-2：资产一「照片回忆墙」独立 Blender 建模 Prompt

```text
请在 Blender 中独立建模一个「照片回忆墙（铝框软木拍立得照片板）」高精度场景资产，要求干净规范，方便后续直接 Append / Link 到大场景的墙面上。

【参考贴图路径】
请使用已校正好的 0° 正交平视纹理底图作为正面照片墙贴图：
`/Users/zhangweihan/Desktop/bobo_gift/memory_wall_uv_texture_plate.jpg`

【1. 真实尺寸与坐标规范（便于大场景拼装）】
- 真实物理尺寸：按贴图画框比例制作，宽 0.90m × 高 0.66m × 厚 0.022m（长宽比严格对齐贴图内框比例，避免照片拉伸变形）。
- 朝向与原点（Pivot）：正面照片朝向 -Y（标准前视图），整个资产的根节点/原点设在「背板中心点（Y=0 贴墙面）」，方便放进大场景时一键吸附到墙面。
- 变换归零：所有子网格均 Apply Scale & Rotation，法线统一朝外，无重叠面。

【2. 3D 几何结构（避免做成一张薄纸片）】
- 外框（Aluminum_Frame）：使用真实 3D 铝型材边框（宽约 2.2cm，厚约 2.2cm），带微倒角（Bevel）和内侧凹槽（内缩约 4mm），不要把边框直接画在平面上。
- 四角护角（Corner_Caps）：独立建模 4 个圆润的白色塑料包角，精准包裹在铝框四个转角处，带柔和倒角与微接缝。
- 内嵌照片墙面板（Photo_Collage_Board）：置于边框内凹槽中，作为独立平整矩形面；可给予极轻微的法线/凹凸起伏（体现拍立得纸张边缘层次）。
- 背板与挂件（Back_Panel）：背面补全平整的木纹/密度板背板，并在顶部两侧加 2 个简约金属挂钩，保证侧面视角不穿帮。
- 不要加高反光玻璃罩（或仅做可选隐藏图层），避免大场景打光时反光遮挡照片内容。

【3. UV 映射与 PBR 材质（适配 Cycles / Eevee）】
- 照片墙主体 UV：严格精准裁切并映射到贴图中的「内框照片区域」（避开外围 #E5E5E5 灰底与贴图自带的边框，使 3D 实体边框与内嵌照片严丝合缝）。
- 照片材质（Mat_PhotoCollage）：Principled BSDF，Base Color 连接该贴图，Roughness 约 0.35，轻度接入微弱 Bump（Strength 0.03~0.05）；不要加自发光，让它自然接受大场景灯光。
- 银白铝框材质（Mat_AluminumFrame）：浅银灰拉丝金属，Metallic 0.85，Roughness 0.30，带极细微拉丝粗糙度变化。
- 白色塑料护角材质（Mat_PlasticCorner）：暖白哑光塑料，Metallic 0.0，Roughness 0.45。

【4. 资产整理与交付检查】
- 将所有部件统一放进独立 Collection：`Asset_MemoryPhotoWall`，并统一父级绑定到一个名为 `CTRL_MemoryPhotoWall` 的 Empty 控制空物体（位于背板中心）。
- 打包贴图资源（Pack Resources）并保存为独立 `.blend` 文件。
- 完成后输出「正视图 + 45° 斜侧近景」两张渲染预览图，重点确认：照片无变形、无灰边穿帮、实体边框与圆角护角贴合自然。
```

#### 12A-3：资产二「手工立体拱窗相框」独立 Blender 建模 Prompt

```text
请在 Blender 中独立建模一个「手工立体拱窗相框（麻绳叶藤 + 拱形窗格 + 粉色花簇 + 苔藓手工板）」高精度场景资产，要求层次丰富、干净规范，方便后续直接 Append / Link 到大场景的书桌、置物架或墙面上。

【参考贴图路径】
请使用已校正好的 0° 正交平视纹理底图作为主贴图与精准对位参考：
`/Users/zhangweihan/Desktop/bobo_gift/craft_frame_uv_texture_plate.jpg`

【1. 真实尺寸与坐标规范（便于大场景摆放）】
- 真实物理尺寸：按贴图竖版比例制作，宽 0.24m × 高 0.34m × 总厚约 0.025m（含立体凸起部分；长宽比严格对齐贴图内板比例，避免拉伸）。
- 朝向与原点（Pivot）：正面朝向 -Y（标准前视图），资产根节点/原点设在「底部背板中心（Z=0 贴桌面，Y=0 贴背面）」，方便在大场景中既可直接立于桌面/搁板，也可贴墙挂放。
- 变换归零：所有子网格均 Apply Scale & Rotation，法线朝外，彻底剔除贴图外围 #E5E5E5 灰底，不允许出现灰边穿帮。

【2. 2.5D + 3D 分层结构（兼顾立体感与人物面部 100% 还原）】
1) 白色手工底板（Craft_Backboard）：厚约 1.0cm 的哑光白色厚卡纸/泡沫底板，正面精准 UV 映射贴图主体，完整保留右上角花环小兔手绘、左下角小角色以及整体背景排版。
2) 窗内人物合影层（Couple_Photo_Plane）：位于拱形窗格后方略微内凹的位置，直接精准映射原贴图中的双人合影区域，严格保持两人真实面部、姿态与色彩，不重绘、不遮挡、不变形。
3) 3D 立体拱形木色窗框（Window_Arch_Frame，重点细节）：按贴图位置精准建模真正凸起约 5~6mm 的牛皮纸/浅木色拱形法式窗框（含顶部 5 格放射状半圆扇形窗棂 + 下方左右各 6 格矩形窗格），边缘带细微倒角，使其在大场景灯光下能在人物照片上投下真实的细微阴影。
4) 3D 麻绳与绿叶藤边框（Border_JuteVine）：沿底板四周边框使用 Curve + 编织凹凸法线建模真实立体的双股/多股麻绳，并在麻绳上点缀弯曲自然的 3D 绿色丝带小叶片，还原手工缠绕的轻微有机起伏感。
5) 3D 立体装饰件：
   - 左上角粉色波点蝴蝶结（Ribbon_Bow）：用薄面片 + 细分曲面建出立体蝴蝶结环与自然垂落飘带，底部垫一小簇立体苔藓与浅蓝波点丝带一角。
   - 拱窗四周粉色花簇（Blossom_Clusters）：在拱窗左、上、右及扇形窗格内，用柔和起伏的 3D 立体凹凸团块/微颗粒散落（采样原贴图粉/蓝/黄花色）做出蓬松的手工花粒厚度。
   - 底部绿色苔藓带（Moss_Strip）：底部边缘做立体隆起（右下角略高）的毛绒苔藓块，表面点缀细小粉白花粒。
   - 左下角白色毛绒与立体字（Plush_And_GlitterText）：左下角建出柔和圆润的白色立体毛绒团与小红心/纸板光环；右侧与底部的五个手写闪粉字（「我」「们」「的」「最」「好」）保留原字形和颜色，并通过高度置换/强法线或微凸起做出 3D 闪粉胶立体反光感。
6) 背面结构（Back_Stand）：背面补全平整白色/牛皮纸背板，并附加一个可独立隐藏/显示的简约折叠相框支架，方便桌面立放或挂墙两用。

【3. PBR 材质设定（适配 Cycles / Eevee 真实重打光）】
- 白色底板（Mat_WhiteBoard）：粗糙哑光卡纸，Roughness 0.78，带极细微纸张纹理凹凸。
- 窗内照片（Mat_CouplePhoto）：微光泽相纸，Base Color 取自原贴图，Roughness 0.28，无自发光，自然接受环境光。
- 牛皮纸拱窗（Mat_KraftWindow）：暖米黄哑光硬纸板，Roughness 0.82，轻微纸浆颗粒 Bump。
- 麻绳与绿叶（Mat_JuteRope / Mat_SatinLeaf）：麻绳高粗糙（Roughness 0.92）配强编织纹理凹凸；绿叶丝带微光泽（Roughness 0.35，Sheen 0.4）。
- 粉色波点丝带（Mat_PinkRibbon）：柔和缎面布料，Roughness 0.38，Sheen 0.5。
- 苔藓与花簇（Mat_Moss / Mat_Blossoms）：高粗糙植绒/泡沫质感（Roughness 0.95，轻微 Sheen）。
- 闪粉立体字（Mat_GlitterText）：高光泽清漆闪粉感（Roughness 0.18，Coat 0.8，带细微颗粒 Metallic 闪点），保留原字多色梯度。

【4. 资产整理与交付检查】
- 所有部件统一归入独立 Collection：`Asset_HandmadeCraftFrame`，并全部父级绑定至控制空物体 `CTRL_HandmadeCraftFrame`（位于底板底部背心）。
- 打包外部贴图资源（Pack Resources）并保存为独立 `.blend` 文件。
- 完成后输出「正视图 + 45° 斜侧近景（重点特写拱形窗格立体阴影、麻绳边框与粉色花簇厚度）」两张渲染预览图，确认无灰边穿帮、人物面部清晰还原、五个中文闪粉字完整无错字。
```
### 第 12 B 轮：Shot 5（结尾生日房间）——Blender 摄像机透视投影 + 真 3D 气球/灯串建模与三通道自检
- **发送时机**：第 11 轮回复 `APPROVE` 后。**先把你的【生日布置真实照片】放进本地活跃项目目录并命名为 `room_source.jpg`（同时也可以在对话框上传一张方便它直接看构图）！**

text
PARALLEL PIPELINE TASK — Build Shot 5 Birthday Room (`shot5_room_projection.blend`) in Blender (1920x1080, 24fps, Cycles Metal GPU):

IMPORTANT PARALLEL SAFETY RULE:
Another process is currently rendering Shot 4 in the background. Do NOT kill, close, or interfere with any running `shot4` Blender processes or `shot4_*` files. Build this scene cleanly in an isolated Blender script/headless run (`blender -b`) and save ONLY to `/Users/zhangweihan/Desktop/bobo_gift/shot5_room_projection.blend`.

INPUT ASSETS (ALL VERIFIED LOCALLY):
1. Master real room photo: `/Users/zhangweihan/Desktop/bobo_gift/room_real.jpg` (also attached to this message — verify/normalize it to exact `1920x1080` 16:9 without cropping key elements).
2. Pre-built packed 3D Asset #1 (Memory Photo Wall): `/Users/zhangweihan/Desktop/pandababe3/assets/memory_photo_wall/memory_photo_wall.blend`
   - Collection: `Asset_MemoryPhotoWall` | Root Empty: `CTRL_MemoryPhotoWall`
3. Pre-built packed 3D Asset #2 (Handmade Craft Frame): `/Users/zhangweihan/Desktop/pandababe3/assets/handmade_craft_frame/handmade_craft_frame.blend`
   - Collection: `Asset_HandmadeCraftFrame` | Root Empty: `CTRL_HandmadeCraftFrame`

SCENE GOAL:
Build a hybrid **Camera-Projected 3D Room + True 3D Hero Balloons/Lights + Appended 3D Memory Props** scene matching `room_real.jpg` so it delivers genuine 3D wireframe/clay parallax during Frames `1 – 71` and locks pixel-accurately (`scale = 1.000`, `<= 1.0%` drift) to `room_real.jpg` during Frames `72 – 86` for a seamless diagonal wipe handoff!

1. Dual Matched Cameras (`Cam_Project_Anchor` & `Cam_Animated`):
   - `Cam_Project_Anchor` (`~28–32mm`, `16:9`, `1920x1080`): Match the exact floor/wall/curtain perspective of `room_real.jpg` at `1.000` full-frame alignment.
   - `Cam_Animated`: Starts ~4% pulled back along the view Z-axis at Frame 1 and eases smoothly (`Bezier`) into **100% exact transform lock with `Cam_Project_Anchor` from Frame 72 through Frame 86** (`scale = 1.000`).

2. 3D Room Architecture & Midground Proxies (`UVPROJECT` Modifier from `Cam_Project_Anchor` using `room_real.jpg`):
   - Model clean perspective-aligned 3D geometry (beveled + smooth shading, Blender 4.x/5.x safe BSDF sockets, NO removed `use_auto_smooth`) for:
     - Dark warm wooden floor plane + white lacy floor runner cloth plane;
     - Left foreground dark wooden door-jamb edge;
     - Back wall & white-sheeted bed volume in the upper-left background;
     - Tall vertical wave-pleated black-and-cream striped curtain mesh along the right edge;
     - Small brown kraft gift bags resting on the floor behind the white runner.
   - Project `room_real.jpg` onto these room proxies via `UVPROJECT` from `Cam_Project_Anchor` with subtle warm Principled BSDF roughness/specular response.

3. Append & Place Our 2 Pre-Built Packed 3D Assets (Directly on the Floor):
   - **Memory Photo Wall (`Asset_MemoryPhotoWall`)**: Append from `/Users/zhangweihan/Desktop/pandababe3/assets/memory_photo_wall/memory_photo_wall.blend` (keep its packed photo texture intact — do NOT overwrite its UV with room projection!). Position, tilt, and scale `CTRL_MemoryPhotoWall` so its 4 frame corners align **pixel-accurately** with the tilted white-framed photo collage board leaning against the `0` balloon in `room_real.jpg`, grounded cleanly on the floor.
   - **Handmade Craft Frame (`Asset_HandmadeCraftFrame`)**: Append from `/Users/zhangweihan/Desktop/pandababe3/assets/handmade_craft_frame/handmade_craft_frame.blend` (keep its packed texture & materials intact). Place `CTRL_HandmadeCraftFrame` grounded cleanly on the floor right next to the photo wall / brown kraft gift bags on the white lace runner (natural cozy scale matching the room, zero floating, zero clipping into nearby balloons or the photo wall).

4. True 3D Smooth-Modeled Hero Balloons & `2700K` Fairy Lights (Aligned to `room_real.jpg` Silhouettes from `Cam_Project_Anchor`):
   - **Foreground & floor pastel latex balloons**: Smooth subdivided (`Subsurf level 2–3`) teardrop/ovoid 3D meshes matching the positions & sizes of the white, lavender, pink, yellow, peach, and polka-dot balloons in `room_real.jpg` (camera-projected / matched pastel latex shading with realistic 3D specular highlights & clean spherical wireframes).
   - **Left sage-green metallic foil number balloons & center-back sage-green bow foil balloon**: Smooth inflated 3D meshes aligned to the exact silhouettes in `room_real.jpg` with subtle metallic foil sheen (`Metallic 0.35`, `Roughness 0.28`, camera-projected color/creases).
   - **Right-center 3-tier green-and-yellow wavy-frosting Birthday Cake Foil Balloon with golden crown** (plus the floating white/blue balloon cluster right above it): 3 stacked smooth pillowed tiers + crown silhouette aligned cleanly to `room_real.jpg` via `UVPROJECT` + soft satin foil reflection.
   - **Real 3D `2700K` Fairy Lights**: Smooth draped Bezier wire curves + tiny glowing `2700K` (`#FFE0A3`) emissive bulb spheres + real warm `Point Lights` matching the glowing fairy-light clusters on the right floor (in front of the striped curtain) and under the foreground lace runner, casting warm golden pools onto the 3D balloons and wooden floor.

5. Render 3 Single-Frame `1920x1080` Verification Stills at Frame 86 (`Cam_Project_Anchor`, `scale = 1.000`, saved in `/Users/zhangweihan/Desktop/bobo_gift/`, NO video yet):
   - `t12_clay_wire_pass.png`: Pure Blender **Warm Architectural Clay + Crisp Wireframe Pass** (matte warm ivory clay `#EAE4DC` + subtle dark-taupe wireframe edges + warm glowing `2700K` fairy-light bulbs — proving authentic 3D room, curtain pleats, appended photo wall & craft frame, and 3D balloons!).
   - `t12_cycles_3d_pass.png`: Full **Cycles 3D Lit Camera-Projected + 3D Balloon/Prop/Light Render** (dreamy polished 3D film glow, OpenImageDenoise, `64–96` samples).
   - `t12_align_overlay.png`: 50% blend of `t12_cycles_3d_pass.png` over `room_real.jpg` (`scale 1.000`) proving pixel-accurate alignment at the handoff frame (`<= 1.0%` drift).

HARD STOP:
Save `/Users/zhangweihan/Desktop/bobo_gift/shot5_room_projection.blend` (do NOT pack huge duplicates unnecessarily, keep linked/packed prop textures clean) and show me `t12_clay_wire_pass.png`, `t12_cycles_3d_pass.png`, and `t12_align_overlay.png` ONLY. Do NOT render the 86-frame animation yet. Wait for my "APPROVE".
- **你的验收清单**：
  1. 看 `t12_clay_wire_pass.png`：真正的 Blender 3D 白模+线框（地面、门框、窗帘褶皱、照片墙外框、立体圆气球和三层蛋糕气球网格清晰立体）。
  2. 看 `t12_cycles_3d_pass.png` & `t12_align_overlay.png`：既有立体气球高光和暖串灯光晕，又和 `room_real.jpg` 在 `1.000` 原尺寸下严丝合缝无重影错位。
  - 满意回复 `APPROVE`，进入第 13 轮。

---

### 第 13 轮：Shot 5（结尾生日房间）动画渲染——白模线框 → 3D 渲染 → 丝带斜扫出真实照片（3.6s）
- **发送时机**：第 12 轮回复 `APPROVE` 后。

```text
TURN 13 — Render Shot 5 Multi-Layer LookDev Wipe Sequence (`shot4c_blender.mp4`, 3.6s / 86 frames at 24fps):

Open `shot5_room_projection.blend` in our active local project folder and render/composite this 86-frame (`3.60s`) finale honoring the multi-layer `"LOOK DEVELOPMENT"` diagonal wipe style while landing pixel-locked on the 100% crisp real photo (`scale 1.000`):

1. Render two synchronized 86-frame 3D camera dolly-in passes from `Cam_Animated` (gentle 3D push-in during Frames `1 – 71`, easing smoothly into **100% exact stationary lock with `Cam_Project_Anchor` during Frames `72 – 86`**):
   - `Pass_A_ClayWire`: 3D warm clay + crisp wireframe + glowing 2700K fairy-light bulbs.
   - `Pass_B_Cycles3D`: Full Cycles 3D lit camera-projected + 3D balloon specular/bloom render.
2. Composite the 2-Stage Diagonal Wipe (Zero ghosting, zero scale jump — always use clean diagonal split masks, NEVER alpha-crossfade rooms on top of each other!):
   - `0.00s – 0.40s` (f1–f10): Start from `100%` full-screen warm `2700K` golden doorway overexposure bloom (`#FFF3D6` / `#E8B872` — bridging seamlessly from the cottage's glowing French glass door threshold into the inner room without any exterior/interior door-frame jump!) clearing smoothly to reveal `Pass_A_ClayWire` (the 3D modeled wireframe/clay birthday room moving in real 3D parallax!).
   - `0.55s – 1.55s` (f13–f37) — **Wipe #1 (Blender LookDev Wipe: Clay/Wireframe -> Cycles 3D Room)**:
     - A crisp `2px` glowing golden-ivory architectural blueprint line tilted `12°` clockwise sweeps smoothly left-to-right across the frame (`cubic-bezier(0.45, 0.05, 0.25, 1.0)`), wiping cleanly from `Pass_A_ClayWire` (right) to `Pass_B_Cycles3D` (left)!
   - `1.55s – 2.05s` (f37–f49): Brief dreamy hold on the glowing Cycles 3D birthday room as `Cam_Animated` nears projection lock.
   - `2.05s – 3.00s` (f49–f72) — **Wipe #2 (Hero Silk Ribbon Wipe: Cycles 3D Room -> Crisp Real Photo `room_real.jpg`)**:
     - A flowing 3D warm cream-champagne satin silk ribbon (`95px` screen width, rendered with realistic satin folds + soft `180px` `2700K` golden fairy-light glow + 180-degree shutter motion blur) sweeps diagonally at `12°` from left to right, wiping cleanly from `Pass_B_Cycles3D` into the **100% crisp unscaled `room_real.jpg` (`scale = 1.000`)** so features align seamlessly across the ribbon edge with zero jump!
   - `3.00s – 3.60s` (f72–f86): Ribbon exits right; crisp `room_real.jpg` holds completely steady at exact `1.000` full-frame alignment on Frame 86 for a zero-pixel-shift handoff to `index.html`!

Encode `shot4c_blender.mp4` (`libx264`, `crf 16`, `yuv420p`, 24fps) in our active local project folder.

HARD STOP:
Show me `shot4c_blender.mp4` ONLY and wait for my "APPROVE".
```

- **你的验收清单**：暖光散开先看到**真 3D 白模线框房间带立体视差推进** → 第一道细光线斜扫升级成 **Cycles 3D 暖光房间** → 第二道 **3D 香槟米白丝带斜扫零跳帧擦出 100% 高清真实生日照片** → 回复 `APPROVE` 进入第 14 轮。

---

## 阶段三：全片总剪辑混音与单页礼物网站（第 14–15 轮）

### 第 14 轮：全片剪辑、色调统一、配乐混音与双码率压制
- **发送时机**：第 13 轮回复 `APPROVE` 后。**先把你的【背景纯音乐文件】放到本地活跃项目目录下的 `bgm.mp3`（或 `.wav`，若文件名不同改一下下面第一句即可）！**

```text
TURN 14 — Master Edit, Audio Mix & Dual Web-Optimized Encoding:

Assemble our 5 approved Blender clips (`shot1_blender.mp4`, `shot2_blender.mp4` + `shot2_wipe_out_%02d.png` RGBA pass, `shot3_blender.mp4`, `shot4ab_blender.mp4`, `shot4c_blender.mp4`) with `bgm.mp3` (check `.mp3`/`.wav`/`.m4a` in our active local project folder) into the ~20.6s master film using local `ffmpeg`:

1. Timeline & Seamless Transitions (1920x1080, 24fps, BT.709, `yuv420p`):
   - `00.00s – 03.60s`: `shot1_blender.mp4` (Exploded box assembly -> powder-blue cloud descent)
   - `03.40s – 07.20s`: `shot2_blender.mp4` (0.20s smooth powder-blue cloud crossfade -> Bezier handles & 13-pt profile -> sequential `love you` silk -> 3D ribbon whip-wipe filling frame at `07.20s`)
   - `07.20s – 11.40s`: `shot3_blender.mp4` (composite `shot2_wipe_out_01.png`–`09.png` RGBA frames ONCE over the first `0.38s` [`07.20s – 07.58s`] so the 3D silk ribbon sweeps cleanly off left to reveal the unwrapping box -> 3-stem staggered growth -> petals to snow bokeh)
   - `11.20s – 17.20s`: `shot4ab_blender.mp4` (0.20s snow-flurry crossfade -> God-view camera path + PiP in snow forest -> PiP expands fullscreen -> flat snow-draped ribbon glides through snow forest straight up the `.glb`-dressed sage-green cottage porch steps through ajar cream-ivory French glass door into 100% full-screen 2700K golden overexposure bloom)
   - `17.00s – 20.60s`: `shot4c_blender.mp4` (0.20s full-screen warm 2700K golden overexposure bloom crossfade -> 3D Clay/Wireframe room -> LookDev wipe to Cycles 3D room -> Silk ribbon wipe to crisp `1.000` `room_real.jpg`; align the `17.00s` doorway reveal to a natural musical lift in the uploaded music)

2. Strict Text & Final-Frame Verification:
   - Confirm ZERO unwanted subtitles, logos, or watermarks exist anywhere in the video (ONLY the lowercase `love you` 3D silk ribbon in Shot 2).
   - Confirm the final video frame (`20.60s`) matches `room_real.jpg` (`scale 1.000`) cleanly with zero fade-to-black at the tail!

3. Audio Mastering (Clean Music Priority — Zero Synthetic Static):
   - Music bed: 0.4s gentle fade-in at start, soft natural tail fade on last 1.0s.
   - Emotional breathing beat: Gently dip music by `-6 dB` (with soft `1400 Hz` low-pass warmth) during the final `0.35s` of `shot4ab_blender.mp4` (`16.65s – 17.00s`) right inside the golden French-doorway bloom, opening smoothly back to `0 dB` at `17.00s` as the birthday room appears.
   - Foley safety rule: ONLY mix subtle organic foley (`<= -18 dB`) if real recorded cloth/silk `.wav` assets exist locally; **NEVER synthesize artificial white/pink noise bursts (`anoisesrc`)** — keep the pure mastered music bed 100% clean rather than adding synthetic noise!
   - Master to `-16 LUFS` integrated, true peak `<= -3.5 dBTP`, AAC 128 kbps 48kHz stereo.

4. Dual 2-Pass H.264 Web Exports (saved in our active local project folder):
   - `gift-1080p.mp4`: 1920x1080, 24fps, 2-pass `libx264`, `-b:v 2500k -maxrate 3300k -bufsize 6000k -pix_fmt yuv420p -profile:v high -level 4.1 -movflags +faststart` (`~7.1 MB`, strictly `<= 8 MB`).
   - `gift-720p.mp4`: 1280x720, 24fps, 2-pass `libx264`, `-b:v 1300k -maxrate 1750k -bufsize 3200k -pix_fmt yuv420p -profile:v main -level 3.1 -movflags +faststart` (`~3.7 MB`, strictly `<= 4 MB`).
   - Report `ffprobe` stats (resolution, duration, bitrate, file size) for both files.

HARD STOP:
Deliver `gift-1080p.mp4`, `gift-720p.mp4`, and `ffprobe` verification ONLY. Wait for my "APPROVE".
```

- **你的验收清单**：戴耳机完整看一遍 `gift-1080p.mp4`，确认 5 个镜头的拆解炫技过渡到真实照片一气呵成、最后一帧不黑屏、配乐干净无杂音且进门瞬间有温柔起伏 → 回复 `APPROVE` 进入收官轮。

---

### 第 15 轮（收官轮）：生成个人礼物单页网站 `index.html`
- **发送时机**：第 14 轮回复 `APPROVE` 后。

```text
TURN 15 — Build the Final Personal Christmas Gift Web Page (`index.html`, Plan A):

Build a standalone, zero-build-step single-page gift website (`index.html`, clean vanilla HTML/CSS/JS) inside our active local project folder directly alongside `asset_0b_box_cutout.png`, `gift-1080p.mp4`, `gift-720p.mp4`, and `room_real.jpg`. Must work smoothly in iOS WeChat, Android WeChat, iOS Safari, and Desktop Chrome/Safari.

1. Visual Design System:
   - Palette:
     - `--bg-cinema: #121010` (deep warm charcoal — NEVER cold #000000)
     - `--surface-warm: #1C1714` (mobile lower letter reading surface)
     - `--ink-cream: #F3ECE1` (primary blessing text)
     - `--ink-muted: #A89B8C` (quiet secondary controls)
     - `--ribbon-champagne: #EAD9BE` (2px preload ribbon progress bar)
     - `--fairy-amber: #E8B872` (subtle warm radial glow behind the gift box cutout)
   - Typography:
     - Blessing text: Google Fonts `'Cormorant Garamond'` (400, 500) with fallback `'Georgia', 'Times New Roman', serif`, `line-height: 1.72`, `letter-spacing: 0.01em`, max measure `44ch`, natural sentence case.
     - UI buttons: clean understated system sans (`-apple-system, BlinkMacSystemFont, 'PingFang SC', sans-serif`), `14px`, quiet hairline pill or subtle text link.
   - Strict Anti-Cliché Rules:
     - NEVER put cards, borders, or drop-shadow boxes around the blessing text.
     - NEVER italicize or color-highlight single words inside the blessing.
     - NEVER add ALL-CAPS labels, badges, dividers, arrows, or DOM snow particles over the page.

2. State 1 — Cover & Audio-Unlock Preload Gate:
   - Full-viewport `100dvh` `--bg-cinema` with a soft centered warm radial halo (`rgba(232,184,114,0.12)`).
   - Display `asset_0b_box_cutout.png` (`max-width: min(320px, 70vw)`, `filter: drop-shadow(0 18px 32px rgba(0,0,0,0.45))`).
   - Preload `gift-720p.mp4` on `< 768px` and `gift-1080p.mp4` on `>= 768px` (`preload="auto"`), plus preload `room_real.jpg` (`img.decode()` if supported) via `new Image()`.
   - Thin `2px` `#EAD9BE` buffer progress bar; button shows `"正在准备礼物…"` (`opacity: 0.35`, disabled) until `canplaythrough` fires (5s fallback if `readyState >= 3`), then enables `"打开礼物"`.
   - Clicking `"打开礼物"` calls `video.play()` synchronously inside the click handler, fades out the cover (`450ms`), and reveals the stage.

3. State 2 — Responsive Video Stage (Plan A):
   - `<video>` attributes MUST include: `playsinline webkit-playsinline x5-video-player-type="h5" x5-playsinline disablePictureInPicture controlsList="nodownload noplaybackrate"`.
   - Desktop (`>= 768px`): Centered 16:9 cinema frame (`max-width: min(92vw, 1280px)`, `aspect-ratio: 16 / 9`, `overflow: hidden`), zero native controls, tiny subtle mute toggle in top-right (`opacity: 0.45`).
   - Mobile (`< 768px`): `100dvh` vertical flex layout — upper area displays the FULL UNCROPPED `16:9` video (`width: 100%`, `aspect-ratio: 16 / 9`, `overflow: hidden`); lower area is quiet empty `--surface-warm` reserved for the blessing text.

4. State 3 — Pixel-Locked High-Res Photo Swap & Staggered Blessing (`video.ended`):
   - Layer `<img id="final-photo" src="room_real.jpg">` inside the exact same `overflow: hidden` 16:9 container over `<video>` at `opacity: 0`, initially set to `transform: scale(1.000)` (matching the final frame of `shot4c_blender.mp4` / `gift-1080p.mp4` 1:1 pixel-for-pixel!).
   - On `video.ended`: instantaneously set `#final-photo` to `opacity: 1` (zero black flash, zero pixel jump!) and smoothly transition `transform: scale(1.000) -> scale(1.028)` over `8s` (`cubic-bezier(0.22, 1, 0.36, 1)`).
   - Hold the crisp photo completely undisturbed for **2.0 seconds**.
   - Reveal ONLY this exact blessing in 3 staggered beats (`+2.00s`, `+3.15s`, `+4.30s` after `ended`, each `900ms cubic-bezier(0.22, 1, 0.36, 1)` from `opacity: 0, translateY(8px)`):
     - Beat 1: `Merry Christmas, Bobo!`
     - Beat 2: `Having you is the best Christmas gift I could ask for.`
     - Beat 3: `May we never get hurt, never get sick, and never be separated from the ones we love.`
   - Desktop (`>= 768px`): Fade in a warm-dark bottom gradient scrim (`linear-gradient(to top, rgba(18,16,16,0.92) 0%, rgba(18,16,16,0.58) 48%, transparent 100%)`) over the lower 42% of the 16:9 photo and place the 3 sentences cleanly inside it.
   - Mobile (`< 768px`): Keep the upper 16:9 photo 100% bright with ZERO overlay; reveal the 3 sentences cleanly in the lower `--surface-warm` reading space (`padding: 28px 24px 36px`).
   - At `+5.60s` after `ended`, gently fade in two quiet buttons:
     - `看完整照片`: Full-screen dark lightbox showing unobstructed `room_real.jpg` with pinch/click zoom and `关闭` button.
     - `再看一遍`: Cleanly resets `#final-photo` (`opacity: 0`, `scale(1.000)`), hides text/buttons, and replays the video with audio from `0.00s`.
   - Honor `@media (prefers-reduced-motion: reduce)`.

Verify all local asset filenames in our active local project folder (`asset_0b_box_cutout.png`, `gift-1080p.mp4`, `gift-720p.mp4`, `room_real.jpg`, `index.html`) match 100% with zero console errors.
```
