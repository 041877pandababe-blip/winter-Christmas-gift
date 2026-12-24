# 前 4 轮视觉锚点与图生图（Image-to-Image）独立提示词手册（衔接 Blender 建模管线版）

> [!NOTE]
> **各轮需上传的参考原图清单**
> - **第 1 轮**：无需传图（立全局规范，明确仅做图生图与 Blender 建模参考资产，禁用图生视频）。
> - **第 2 轮**：上传 **【蓝白碎花布艺礼盒原图】**。
> - **第 3 轮**：上传 **【北海道蓝调雪林参考图】** + **【雪山童话小镇例图】** + **【法式鼠尾草绿玻璃门小屋例图】**。
> - **第 4 轮**：上传 **【生日布置房间真实照片】**。

> [!IMPORTANT]
> **本版相对原 19 轮手册的 3 处关键调整**
> 1. **彻底移除图生视频（Image-to-Video）环节**：删除原第 4 轮图生视频抽卡任务，所有静帧资产与材质锚点均面向后续 **Blender 三维建模与动画管线** 交付。
> 2. **原第 5 轮顺延为第 4 轮**：完整覆盖前期 4 轮纯静帧/图生图任务（全局总纲 → 礼盒与丝带 PBR 锚点 → 雪景归家三连图生图 → 3D 建模风生日房间图生图）。
> 3. **融入最新定稿视觉设定**：第 3 轮直接整合打磨后的 **「北海道蓝调雪林 → 雪山童话小镇 → 法式鼠尾草绿多格玻璃门小屋」** 三段式图生图与 **平铺无针孔真丝缎带** 物理规范。

---

## 第 1 轮：立全局视觉总纲 + 衔接 Blender 建模管线硬锁（无图生视频）

- **发送时机**：新建对话后的第一条消息（无需传图）。
- **本轮只复制下方代码块发送**：

```text
EXECUTION GATE (STRICT — HIGHEST PRIORITY):
You are operating in a strict human-in-the-loop stage-gated visual lookdev & Image-to-Image pre-production pipeline.
1. NEVER execute steps ahead of what I send in the current turn.
2. ZERO IMAGE-TO-VIDEO GENERATION: Do NOT invoke any AI video generation (Image-to-Video) tools or write video compositing code. All downstream 3D scenes, floral box opening animations, and camera movements will be built separately in a dedicated **Blender 3D modeling & animation pipeline**. Your sole role across Turns 1–4 is to generate perspective-locked, PBR-consistent Image-to-Image keyframes and material reference sheets for Blender modeling and lookdev.
3. At the end of EVERY turn, STOP IMMEDIATELY, present only the requested static image outputs for that turn, and wait for my exact reply "APPROVE" before proceeding.

PROJECT MASTER VISUAL BIBLE (Apply across ALL turns without deviation):
Target downstream specs: 16:9 (1920x1080), BT.709 color space, Blender Cycles PBR material & lighting consistency.

1. Hero Gift Box & Single Recurring Visual Thread:
   - Hero Gift Box: A low-profile wide rectangular furoshiki-style fabric-wrapped gift package (`width : height : depth ≈ 2.2 : 1 : 1.3`) wrapped in creamy-ivory lace & delicate pastel baby-blue floral fabric, topped with a small sprig bouquet of pastel sky-blue and soft lavender-lilac blossoms with muted sage-green stems, tied with a warm cream-champagne satin bow with two long trailing ribbon tails.
   - Recurring Thread — ONE Warm Cream-Champagne Satin Silk Ribbon:
     - Core warm ivory-champagne: #EFE2CA
     - Satin shadow folds: #9E8460
     - Pearlescent warm specular highlight: #FFFDF8
     - Material & Physics: Smooth, seamless, softly lustrous woven satin silk ribbon with clean selvedge edges (ZERO leather stitch holes, NEVER stiff plastic, NEVER standing vertically on its edge like a fence, NEVER self-glowing like an LED strip). Lies flat and supple horizontally over surfaces.
   - Once Asset 0A & Asset 0B are approved in Turn 2, use Asset 0A as the strict ribbon shader/material reference for every subsequent Image-to-Image generation.

2. Environment & Color Contrast Progression (Blender Lookdev Targets):
   - Gift Box Anchors: Clean studio PBR reference (#758696 neutral slate-grey for ribbon shader spec; #F4F1EA warm plaster backdrop for floral fabric gift box).
   - Snow Journey Keyframes (3-Stage Progression):
     a. Hokkaido Blue-Hour Forest Trail (`shot4a_start.png`): Deep slate-blue twilight snow (#1E324A to #2F4B69) so the flat warm cream-champagne silk ribbon (#EFE2CA) reads with crisp warm-vs-cool contrast.
     b. Snowy Alpine Fairytale Town (`shot4a_mid_town.png`): Quiet blue-shadowed snowy village lane lined with snow-laden chalets glowing softly with 2700K amber window lights beneath blue-hour mountain peaks.
     c. French Winter Garden Cottage (`shot4a_end.png`): Muted sage-green clapboard & cream-ivory trim cottage with ajar multi-pane French glass double doors spilling warm 2700K fairy light onto low snowy steps.
   - Birthday Room 3D Modeling Reference (`room_3d.png`): Position-locked Blender Cycles 3D render transformed strictly from the real birthday room photo (`room_real.jpg`) at 2700K warm fairy-light ambiance.

3. Strict Zero-Text Rule on Generated Images:
   - ZERO captions, wooden sign plaques, shop letters, logos, timestamps, or watermarks on any generated keyframe in Turns 1–4.

HARD STOP FOR TURN 1:
Do NOT generate any images yet. Confirm you have locked in these Image-to-Image & Blender-handoff rules by replying ONLY:
"READY — Master visual rules and Blender pre-production gates locked (Zero Image-to-Video). Waiting for Turn 2."
```

---

## 第 2 轮：礼盒图生图标准资产 + 米白香槟丝带 PBR 材质卡 & 透明抠图

- **发送时附带上传**：`【蓝白碎花布艺礼盒原图】`
- **本轮只复制下方代码块发送**：

```text
TURN 2 — Generate Global PBR Material & Modeling Anchors from My Gift Box Photo (Asset 0A, Asset 0B & Cutout):

Task 2A — Silk Ribbon PBR Material Reference [Text-to-Image / Reference: uploaded gift box ribbon | Output: asset_0a_ribbon_spec.png | Size: 1920x1080 (16:9)]:
Prompt:
Commercial 3D PBR fabric material reference sheet on a clean muted slate-blue-grey studio background (#758696, chosen so pale silk highlights read clearly for Blender shader matching): a single gracefully curving, supple ribbon matching the warm creamy-ivory champagne satin ribbon of my uploaded gift box (core warm cream-ivory #EFE2CA, rich warm taupe-champagne shadow folds #9E8460, soft pearlescent specular edge sheen #FFFDF8). Medium slender width matching the bow tails on the gift box, clean smooth woven selvedge edges (ZERO stitch holes), natural gentle twists and soft silk creases showing realistic woven satin thickness and warm pearl reflections, soft top-left studio lighting, photorealistic Blender Cycles fabric shader lookdev, minimalist presentation.
Negative prompt:
harsh yellow gold metallic foil, stitched leather perforations, pure bleached #FFFFFF flat white with no shading, dull dirty grey, frayed burlap, stiff plastic, multiple tangled ribbons, text, letters, watermark.

Task 2B — Clean Floral Fabric Gift Box Reference [Image-to-Image | Input: uploaded floral gift box photo + Reference: asset_0a_ribbon_spec.png | Denoise: 0.30–0.38 | Output: asset_0b_box_clean.png | Size: 1920x1080 (16:9)]:
Prompt:
Ultra-clean high-end 3D studio product render faithfully preserving this exact low-profile wide rectangular fabric-wrapped gift box centered on a clean, seamless warm off-white plaster studio backdrop (#F4F1EA) as a clean modeling & texture reference for Blender. Strictly preserve:
1. The exact wide rectangular softly-rounded furoshiki box proportions wrapped in ivory sheer lace and delicate pastel baby-blue floral print fabric with diagonal white lace trim bands.
2. The delicate floral garnish tucked on top: pastel sky-blue and soft lavender-lilac hydrangea/delphinium blossoms with muted sage-green stems and leaves, plus the 4 tiny fallen pastel petals/leaves resting delicately beside the box.
3. The exact warm cream-champagne satin double-loop bow (#EFE2CA) tied at top center with its two long graceful ribbon tails draping down the front left and front right onto the surface.
4. On the small centered oval cream woven patch on the lower front face: keep the exact thin dark-brown oval border and tiny minimal decorative bow motif, rendered clean and crisp with NO blurry illegible letters.
5. Completely clean bottom margin (remove any tiny cropped black timestamp pixels along the bottom-left edge of the source photo).
Soft diffused natural studio lighting, delicate grounded contact shadow, 50mm macro studio lens, photorealistic Blender Cycles render.
Negative prompt:
hard square cardboard box, rigid sharp paper corners, red ribbon, bright saturated neon blue, oversized flowers hiding the bow, garbled text on front label, date stamp or black marks at bottom-left edge, clutter, watermark.

Task 2C — Transparent Alpha Cutout [Alpha Extraction | Input: asset_0b_box_clean.png | Output: asset_0b_box_cutout.png]:
Extract a clean high-resolution transparent-background PNG (`asset_0b_box_cutout.png`) of the gift box + top flowers + both full draping cream ribbon tails (clean anti-aliased edges, zero white halo).

HARD STOP:
Show me `asset_0a_ribbon_spec.png`, `asset_0b_box_clean.png`, and `asset_0b_box_cutout.png` ONLY. Wait for my "APPROVE".
```

---

## 第 3 轮：雪景归家三连静帧图生图（蓝调雪林 → 雪山童话小镇 → 法式鼠尾草绿小屋）

- **发送时附带上传 3 张例图**：
  1. `Ref_Forest`：【北海道蓝调时刻雪林实拍参考图】
  2. `Ref_Town`：【雪山童话小镇街道例图】
  3. `Ref_Cottage`：【法式鼠尾草绿多格玻璃门小屋例图】
- **本轮只复制下方代码块发送**：

```text
TURN 3 — Generate 3-Stage Snow Journey Keyframes via Image-to-Image (Static Environment & Lighting Anchors ONLY — NO Video Generation):

GLOBAL CONTINUITY RULES ACROSS ALL 3 FRAMES:
- Consistent live-action 35mm winter cinema photography & deep blue-hour twilight palette (#1E324A–#2F4B69 cool slate-blue snow shadows paired with soft 2700K warm amber architectural glow).
- Consistent Silk Ribbon Physics (matching `asset_0a_ribbon_spec.png`): Smooth, seamless woven warm cream-champagne satin silk (#EFE2CA body, #9E8460 soft folds, #FFFDF8 pearlescent sheen) with clean smooth edges (ZERO stitch holes), lying **FLAT, supple, and softly draped horizontally** over the powdery blue-shadowed snow contours — NEVER standing vertically on edge like a fence/belt, and NEVER self-glowing like an LED strip.

Task 3A — Stage 1: Blue-Hour Forest Trail [Image-to-Image | Inputs: `Ref_Forest` (Hokkaido blue-hour forest reference) + `asset_0a_ribbon_spec.png` | Denoise: 0.48–0.56 | Output: shot4a_start.png | Size: 1920x1080 (16:9)]:
Prompt:
Low-angle 35mm cinema frame positioned 20cm above an untouched, quiet powdery blue-hour forest snow trail matching the authentic tall snow-dusted birch and evergreen spruce trees, real powder snow crystal texture, and deep slate-blue twilight atmosphere (#1E324A) of `Ref_Forest` (completely remove any boardwalk fence posts, ground string lights, cabins, streetlamps, or people). Gliding smoothly forward across the cool blue-shadowed powdery snow from bottom-center toward the misty distance is the single flat, supple warm cream-champagne satin silk ribbon (#EFE2CA). Far ahead in the misty center trees, a faint, soft out-of-focus 2700K warm amber window glow glimmers gently. Sparse delicate out-of-focus snowflakes, shallow depth of field.
Negative prompt:
wooden fence posts, rope lights, people, footprints, harsh white streetlamps, mirror-symmetric fake branches, plastic clay snow, ribbon standing vertically on edge, stitched leather belt, LED self-glowing ribbon, text, watermark.

Task 3B — Stage 2: Snowy Alpine Fairytale Town [Image-to-Image | Inputs: `shot4a_start.png` (color/ribbon/camera texture anchor) + `Ref_Town` (snowy alpine village layout reference) + `asset_0a_ribbon_spec.png` | Denoise: 0.48–0.56 | Output: shot4a_mid_town.png | Size: 1920x1080 (16:9)]:
Prompt:
Reframe `Ref_Town` into an expansive 1920x1080 (16:9) photorealistic 35mm winter cinema frame matching the exact real camera texture, snow quality, and deep blue-hour twilight grading (#1E324A) of `shot4a_start.png` (upgrading any 2D painted texture in `Ref_Town` into 100% photographic realism). Where snow-dusted forest trees on the outer edges open onto a quiet fairytale alpine village nestled beneath majestic blue-hour snow-covered mountain peaks and a distant slender stone spire, snow-laden timber chalets line both sides of a gently winding village lane with warm 2700K golden-amber window glow and tiny eaves fairy lights. Keep the powdery snow across the center street in cool slate-blue twilight shadow (#1E324A–#2F4B69, NOT washed out yellow/white) so the exact same flat, supple warm cream-champagne satin silk ribbon (#EFE2CA) gliding continuously from bottom-center down the winding snowy lane pops clearly. Gentle falling snow, zero people, zero cars, zero shop signs/text.
Negative prompt:
2D illustration, watercolor, oil painting, vertical crop, bright yellow/white overexposed street snow hiding the ribbon, vertical stiff ribbon, stitched belt, crowds, people, cars, shop text, watermark.

Task 3C — Stage 3: French Winter Garden Cottage [Image-to-Image | Inputs: `shot4a_start.png` (blue-hour forest & snow anchor) + `Ref_Cottage` (sage-green French glass-door cottage reference) + `asset_0a_ribbon_spec.png` | Denoise: 0.45–0.54 | Output: shot4a_end.png | Size: 1920x1080 (16:9)]:
Prompt:
1920x1080 (16:9) photorealistic 35mm blue-hour winter cinema frame set in a quiet clearing of the exact same deep blue-hour birch/spruce forest and cool slate-blue powdery snow (#1E324A) as `shot4a_start.png`, featuring the charming French winter garden cottage from `Ref_Cottage` naturally relit into blue-hour twilight:
1. Architecture: Soft muted sage-grey-green horizontal clapboard wood siding with crisp warm cream-ivory painted trim, snow-blanketed gabled roof lined with delicate glowing 2700K warm eaves fairy lights, warm multi-pane side windows, and black iron wall lanterns glowing beside the door.
2. STRICT TEXT REMOVAL: Completely REMOVE the `"She Shed"` wooden text plaque above the door — leave clean painted sage clapboard (or a text-free frost-dusted pine & fairy-light swag) with ZERO letters or words anywhere.
3. Ajar French Doors: Cream-ivory multi-pane French glass double doors glowing from within with cozy 2700K golden fairy-light bokeh; the right door leaf stands gently ajar (~25–30 degrees inward) spilling warm golden light onto the snow-dusted steps, with the delicate pastel-cream & evergreen wreath hung cleanly on the closed left door leaf.
4. Exterior Vignette & Flat Ribbon: Keep the frosted mini spruce trees, warm brass-and-glass floor candle lanterns flanking the steps, and snow-dusted wooden bench with neutral plaid cushion & cream knit throw tucked to the side, while keeping the center approach covered in clean cool blue-hour snow (no exposed red brick path). The flat, supple warm cream-champagne satin silk ribbon (#EFE2CA) glides smoothly across the cool blue snow, flat up the low steps, and slips through the ajar French doorway gap. Soft falling snowflakes.
Negative prompt:
"She Shed", sign plaque, any text or letters, bright daytime white sky, exposed red brick path, rough dark-brown CG log shed, arched hobbit door, vertical stiff ribbon, stitched belt, people, watermark.

HARD STOP:
Show me `shot4a_start.png`, `shot4a_mid_town.png`, and `shot4a_end.png` ONLY. Do NOT generate any video clips. Wait for my "APPROVE".
```

---

## 第 4 轮：锁机位 3D 建模风生日房间图生图 + 50% 叠图对齐校验

- **发送时附带上传**：`【生日布置房间真实照片】`
- **本轮只复制下方代码块发送**：

```text
TURN 4 — Generate Position-Locked Blender-3D-Style Birthday Room via Image-to-Image & Alignment Proof:

Step 1 — Prepare Master Real Photo (`room_real.jpg`):
Crop/resize my uploaded real birthday room photo cleanly to exact 1920x1080 (16:9), keeping the left dark wooden doorway frame, the central photo collage board, the sage-green number balloons, the three-tier cake balloon tower, and the right black-and-white striped curtain fully intact. Apply only a very gentle warm white-balance polish without blurring any small photos on the collage board. Save at JPEG quality 92 as `room_real.jpg`.

Step 2 — Generate `room_3d.png` [Image-to-Image | Input: room_real.jpg | Denoise: 0.45–0.50 (enable Depth/Canny/Structural control at weight 0.75 if available) | Size: 1920x1080]:
Prompt:
STRICTLY preserve the exact camera angle, focal length, viewpoint, cropping, and pixel positions/sizes of EVERY object in `room_real.jpg` (so it matches 1:1 with Blender camera projection / real-photo wipe alignment): the dark wooden doorway frame on the left edge, the black-and-white striped vertical curtain and wooden bedside cabinet on the right edge, the white bed in the upper-left background, the hanging string fairy lights, the cursive "happy birthday" wall banner, the sage-green metallic foil number balloons on the left, the blue-and-yellow three-tier cake balloon tower on the right, the brown kraft gift bags, the framed rectangular photo collage board in the center, and every pastel pink, butter-yellow, ivory-white, lavender, and polka-dot balloon resting on the floor.
ONLY transform the materials, lighting, and surface shading into a clean, polished, high-end Blender Cycles 3D render: smooth soft-matte and softly translucent illuminated balloons, silky metallic foil sheen on the number balloons, lush volumetric 2700K warm amber fairy-light glow pooling across the floor, clean noise-free soft raytraced shadows, subtle cinematic shallow depth of field, cozy dreamy memory atmosphere. Zero smartphone sensor noise, zero compression artifacts.
Negative prompt:
moving or shifting balloons, removing or resizing the photo collage board, changing the cake balloon tower shape, removing the left door frame, removing the right striped curtain, misspelling or replacing "happy birthday" with other words, adding people, adding Christmas trees inside the room, bright white overhead room light, harsh contrast, heavy film grain, muddy oil painting brushstrokes.

Step 3 — Mandatory 50% Overlay Alignment Verification (`room_align_check.png`):
Blend `room_3d.png` at 50% opacity directly over `room_real.jpg` -> save as `room_align_check.png`.
Verify that positional drift on (a) left door frame edge, (b) three-tier cake balloon tower, (c) sage-green number balloons, and (d) central photo collage board border is <= 3% of image width. If drift > 3%, lower denoise by 0.05 and regenerate (max 5 attempts) before showing me.

HARD STOP:
Show me `room_real.jpg`, `room_3d.png`, and `room_align_check.png` ONLY. All 4 Image-to-Image anchor turns are complete upon my "APPROVE" for handoff to the Blender 3D modeling conversation.
```
