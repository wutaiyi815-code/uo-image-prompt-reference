# Single Step Prompt Catalog

This catalog contains atomic tasks only. Apply one entry at a time. The user defines how multiple entries should be combined or ordered.

## Shared Prompt Rules

Use the visually identified specific product name in generation prompts, such as `zip hoodie`, `denim shorts`, `jeans`, `denim jacket` or `knit top`. Do not use `garment`/`garments`, `upper garment`, `lower garment`, or an unresolved alternative such as `pants or shorts` as the target name. Do not replace these with equally vague target labels such as `item`, `product` or `clothing`. Record the verified name in `product_name`; the broad `garment_type` field remains for routing only. Name each component of a set. If the name is unknown, re-inspect the references and complete classification before generation; do not guess or use a generic fallback. Fill all product-name placeholders before submission. General preservation wording such as "all other clothing unchanged" may still refer to untargeted styling.

- Inspect the image content before writing the prompt.
- State only the requested visual change and the details that must remain unchanged.
- Use visible evidence for model identity, garment type, color, material, accessories, pose, composition, and background.
- For garment replacement and recolor, identify the product silhouette with a concise fit term when visible, such as `regular`, `fitted`, `boxy`, `oversized`, `baggy`, or `jorts`.
- For front and three-quarter model images, normally use the product front image. For a back-view model image, use the product back image. Override this only when visual inspection proves another reference is the accurate product side.
- Do not include workflow commentary or execution constraints in the text sent to the image model.
- A requested apparel `半身图` is product-relative: upper-body products require an upper-body view; pants, skirts, shorts, and other lower-body products require a lower-body view. Do not use the ambiguous phrase `half-body` by itself.

## Add Three Quarter Side View

**Task ID:** `missing-side-view`

**Use when:** A front-facing or near-front model image exists and a side view is requested. Always use a three-quarter side view and retain the requested full-body, upper-body or lower-body scope.

**References:**

- Figure 1: front-facing or near-front model image.

**Prompt template:**

```text
保持原图模特的身份、发型、身材比例、服装、背景、光线和原有景别不变。将身体转为自然的3/4侧视，相对正对镜头侧转约45–60度，让镜头同时看到身体正面与一侧，肩部和胯部朝向协调。不要变成完全90度的纯侧面。动作自然，不遮挡产品关键细节。
```

**Output role:** Three-quarter side-view model image within the requested product-relative scope.

**Processor compatibility template:**

**Task ID:** `missing-side-view-processor-legacy`

```text
Adjust the model to a three-quarter side view in a full-body shot, with both arms hanging naturally by the sides and the head facing directly forward. Maintain the original head-to-body ratio and framing while ensuring the overall pose is natural and harmonious.
```

This compatibility entry records the processor's former built-in wording. Prefer `missing-side-view` unless the user explicitly requests the legacy template.

## Add Front View

**Task ID:** `missing-front-view`

**Use when:** A product-accurate model image exists in another angle and the requested result is a full-body front view.

**References:**

- Figure 1: product-accurate model image used as the identity, garment, and styling source.

**Prompt template:**

```text
Adjust the character's pose to a full-body front view, with weight on one leg and a natural standing posture.
```

**Output role:** Full-body front-view model image.

## Add Back View

**Task ID:** `missing-back-view`

**Use when:** A front-facing or near-front product-accurate model image exists and the requested result is a model back view.

**References:**

- Figure 1: front-facing or near-front product-accurate model image.
- Figure 2: product back image.

**Prompt template:**

```text
Generate a back view of the model. The Product design worn by the model in the rear view matches the back view of the product. Do not alter the cut or fit (looseness) of the tops and bottoms. Do not change the background, angle, or shot size of the original image. Avoid fine noise, high-frequency textures, gritty grain, or cluttered, intricate details.
```

This is the updated back-view prompt supplied in `Temp.docx`.

**Output role:** Model back-view image.

### Processor Back View Compatibility

Use exactly these references:

- Figure 1: verified product-accurate front model image.
- Figure 2: product back flat lay.

Do not include the product front flat lay in a back-view generation step.

**Task ID:** `missing-back-view-gpt-simple`

```text
生成背视图，人物重心放在其中一条腿上。
```

**Task ID:** `missing-back-view-gemini-simple`

```text
生成全身景别的背视图，人物重心放在其中一条腿上。
```

## Add Model Pose

**Task ID:** `adding-pose`

**Use when:** An existing model image should retain its person, styling, product, and setting while changing to a newly specified pose.

**References:**

- Figure 1: model image to edit.

**Writing method:** Analyze Figure 1 and explicitly retain its visible identity, hairstyle, garment, accessories, framing, and setting. Describe one concrete, anatomically feasible pose, including weight distribution, leg position, hand placement, head direction, and expression only where relevant.

**Example:**

```text
Keep the same female model, facial identity, long dark hair, white-and-black cap, black graphic cropped T-shirt, faded baggy jeans, brown belt, tan boots, necklace, and blue handbag. Preserve the original full-body vertical street-fashion composition and urban cafe entrance setting. Create a new calm pose: stand upright with weight resting on the left leg, right knee softly relaxed and toe angled slightly outward; place the right hand naturally inside the front jeans pocket while the left hand holds the blue handbag low by her side. Turn her head gently toward the camera with a composed neutral expression.
```

Adapt every visible attribute and pose instruction to the actual image. Do not copy the example's clothing, accessories, setting, or pose unless they match the task.

**Output role:** Model image with the requested new pose.

### Arms Down Standing Pose

**Task ID:** `adding-pose-arms-down`

**References:**

- Figure 1: model image to edit.

```text
将图中人物动作更改为双手放下，自然垂于身体两侧，并调整为立正站姿。
```

## Product Try On

**Task ID:** `product-wear`

**Use when:** A product image must replace the corresponding garment worn by a model.

**References:**

- Figure 1: model image.
- Figure 2: correct product image for the model's visible side.

**Prompt template:**

```text
Replace the {identified source product and color} worn by the {person} in Figure 1 with the {identified target product and color} from Figure 2, maintaining the {fit term} fit and silhouette shown in Figure 2, while keeping the model's pose, posture, other clothing, and overall composition from Figure 1 unchanged.
```

Visually determine the garment noun and fit term. Mention specific structure only when it helps preserve the product, such as length, waistband, sleeve shape, hem, or leg width.

**Processor compatibility template:**

```text
Replace the {product_name} worn by the person in Figure 1 with the {product_name} from Figure 2, preserving the Figure 2 {fit_notes} fit, keeping the person's pose and all other clothing from Figure 1 unchanged.
```

**Output role:** Model image wearing the product from Figure 2.

### Pants Try On Without Original Waist Accessories

**Task ID:** `product-wear-pants-remove-waist-accessories`

**Use when:** Figure 1 has a belt, waist chain, exposed underwear waistband, sash, or another waist accessory that is not part of the pants in Figure 2.

**References:**

- Figure 1: model image.
- Figure 2: pants product image for the visible side.

**Prompt template:**

```text
Replace the pants worn by the model in Figure 1 with the {fit term} pants from Figure 2. Remove the belt and all original waist accessories from Figure 1; do not retain any belt, waist chain, sash, or exposed underwear waistband over or under the pants from Figure 2. Keep the model's pose and remaining clothing unchanged.
```

Name only the waist accessories that are actually visible.

### Full-Length Pants With Boots Or High-Top Shoes

**Task ID:** `product-wear-full-length-pants-footwear-clearance`

**Use when:** The target product is full-length pants and Figure 1 wears boots or high-top shoes.

**References:**

- Figure 1: model image with the footwear to preserve.
- Figure 2: full-length pants product image for the visible side.

**Prompt template:**

```text
Replace the pants worn by the model in Figure 1 with the full-length {fit term} pants from Figure 2. Keep the original shoes unchanged. Let the pant legs fall naturally outside the shoes; do not tuck the pant legs into the shoe shafts or stack the hems on top of the shafts.
```

**Output role:** Model wearing the full-length pants with the original footwear preserved and unobstructed pant-leg drape.

## Product-Specific Half-Body Composition

For missing half-body images, crop the model base before trying on the product. Select the crop from visible anatomy and garment boundaries, keeping the complete target garment and useful margin; do not use a universal fixed percentage. Upper-body products use upper_body; pants, shorts and skirts use lower_body.

If the same model also needs a full-body image, make a slight natural pose change on the cropped base before try-on. Keep identity consistent and document the pose change. A final crop of a completed full-body try-on does not satisfy this workflow. Pure crop-only spreadsheet requests remain non-generation edits.

### Upper-Body Product View

**Task ID:** `upper-body-product-view`

**References:** Figure 1: verified cropped upper-body model base, with the selected pose. Figure 2: matching product reference.

```text
Put the {upper_product_name} from Figure 2 on the cropped model in Figure 1. Preserve the product silhouette, fit, shoulder construction, cuffs and hem. Keep the model identity, selected pose and upper-body framing unchanged.
```

### Lower-Body Front Product View

**Task ID:** `lower-body-front-product-view`

**References:** Figure 1: verified cropped lower-body front model base. Figure 2: front product reference, or a user-designated accurate worn product reference.

```text
Put the pants from Figure 2 on the cropped lower-body model in Figure 1. Preserve the product length, waistband, pocket placement, seams, graphics, trims and realistic fabric drape. Keep the model proportions, selected pose and footwear unchanged.
```

Adapt pants to shorts or skirts when shown; never convert full-length pants into shorts.

### Lower-Body Back Product View

**Task ID:** `lower-body-back-product-view`

**References:** Figure 1: verified accurate half-body front from crop-first try-on. Figure 2: back product reference.

```text
Generate the back view of the same model within the existing lower-body framing. Use Figure 2 for the back waistband, pockets, seams, labels, hardware and trims. Preserve the product fit, length and natural drape; do not copy front-only graphics to the back.
```

## Back View With Explicit Back Mapping

**Task ID:** `missing-back-view-explicit-mapping`

**Use when:** A back model view must be generated from a verified product-accurate front model and the product back image.

**References:**

- Figure 1: product-accurate front model image.
- Figure 2: product back image.

**Prompt template:**

```text
Figure 1 is the verified product-accurate model reference and Figure 2 is the product back reference. Generate the model's back view. Use Figure 2 as the authoritative reference for all back details, including pockets, seams, graphics, labels, hardware, and trims. Keep the product fit and length unchanged.
```

Add only the visible distinguishing details needed for the specific product, such as `The back has two welt pockets and no decorative button rows.`

## Preserve Fine Or Asymmetric Product Details

**Task ID:** `preserve-fine-asymmetric-details`

**Use when:** The product has fine stripes, rhinestones, appliques, drawstrings, asymmetric hems, or another detail pattern prone to distortion.

**References:**

- Figure 1: accurate model view for the requested direction.
- Figure 2: matching product image.

**Prompt template:**

```text
Keep the {product_name} in Figure 1 consistent with Figure 2, preserving the exact stripe direction and spacing, decorative placement, drawstring position, asymmetric hem shape, seams, and silhouette. Do not add, remove, mirror, or relocate product details.
```

Mention only the detail types actually visible in the references.

## Change Product Color

**Task ID:** `change-color`

**Use when:** The model already wears the same product style but in a different color.

**References:**

- Figure 1: model image to recolor.
- Figure 2: same product in the correct color and matching visible side.

**Prompt template:**

```text
图1模特穿的{具体产品名称}与图2的款式一致，但是颜色不同。请将图1的{具体产品名称}配色改为与图2一致。
```

When the product has multiple colors, stripes, panels, cords, trims, or contrasting details, name only the color relationships needed to reproduce Figure 2 accurately. Do not turn a color-only task into garment replacement unless visual inspection shows that the products are not actually the same style.

**Processor compatibility template:**

```text
Change the color of the {product_name} worn by the person in Figure 1 to match the {product_name} in Figure 2, preserving the Figure 2 {fit_notes} fit, while keeping the silhouette, pattern placement, trims, and decorative details consistent with Figure 2.
```

**Output role:** Model image with product colors matching Figure 2.

## Replace Model Identity

**Task ID:** `same-person`

**Use when:** Multiple model images should use the same person's identity while retaining each target image's pose.

**References:**

- Figure 1: target image whose pose and composition must be retained.
- Figure 2: identity reference model.

**Prompt template:**

```text
将图1的模特替换为图2的模特，并保持图1的动作不变。
```

**Output role:** Figure 1 with the identity from Figure 2 and the original Figure 1 pose.

## Remove Arm Tattoo

**Task ID:** `remove-arm-tattoo`

**Use when:** The requested edit is limited to removing a visible tattoo from the model's arm.

**References:**

- Figure 1: model image containing the arm tattoo.

**Prompt template:**

```text
去除图中模特手臂上的纹身，其他内容保持不变。
```

**Output role:** Model image with the arm tattoo removed.
