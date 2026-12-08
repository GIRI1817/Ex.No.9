# Ex.No.9 Exploration of Prompting Techniques for Video Generation

**Date:** 08-12-2026  
**Reg. No.:** 212224060080  

---

## Aim
To demonstrate the ability of text-to-video generation tools to reproduce an existing video by crafting precise prompts, and to explore how different prompt structures (simple vs. detailed prompts) affect the quality, temporal coherence, motion stability, and artistic style of generated videos.

---

## Tools / LLMs for Video Generation
* **DALL·E / Sora (by OpenAI):** OpenAI's generative media models for creating detailed visual scenes and coherent text-to-video clips from natural-language prompts.
* **Stable Diffusion / Stable Video Diffusion:** Open-source generative models known for flexibility, customizable pipelines, and frame-to-frame control.
* **MidJourney (and Runway / Google Veo / Luma / Pika):** Popular AI visual and video generation tools for producing cinematic lighting, smooth camera motion, and realistic or stylized video outputs.

---

## Procedure
1. **Analyze the Reference Video:** Examine the video carefully, noting key visual and motion elements:
   - **Objects / Subjects** (people, animals, buildings, or objects)
   - **Colors** (dominant hues, contrasts, color grading)
   - **Textures** (smooth, rough, glossy, natural)
   - **Lighting** (bright, dim, dusk, shadows)
   - **Background** (outdoor, indoor, skyline, detailed)
   - **Composition & Camera Motion** (focal points, perspective, static vs. moving camera)
   - **Style** (realistic, cinematic, animation)
2. **Create the Basic Prompt:** Write a short, simple description of the primary subject and setting.
3. **Refine the Prompt with More Detail:** Add colors, mood, environment, and time of day.
4. **Identify Style and Artistic Influences:** Specify the visual style (e.g., realistic twilight video, cinematic footage).
5. **Adjust and Fine-Tune:** Add motion cues, lighting details, textures, and camera stability instructions to improve temporal coherence.
6. **Generate the Video:** Run the crafted prompts in a text-to-video generation tool.
7. **Compare the Generated Video with the Original:** Evaluate how closely the generated video matches the original in colors, composition, subject, motion, and style, and refine the prompt if needed.

---

## Experiment: Reproducing a Reference Video & Comparing Prompt Structures

### Reference Scene: Harbor Lighthouse & Rocky Breakwater at Dusk (Vertical 9:16 Clip)

### 1. Video Analysis
* **Objects / Subjects:** A dark stone harbor lighthouse with glowing upper gallery lights, a long rocky breakwater/jetty, a row of warm streetlamps along the jetty, a tall slender pole on the left end of the breakwater, and small birds near the lighthouse.
* **Colors:** Soft pastel peach and warm orange sunset glow, muted blue-grey clouds, dark silhouettes along the jetty, warm amber pinpoint lights, and cool silvery-blue harbor water.
* **Textures:** Rough dark boulders along the breakwater, gentle small ripples across the water surface, and soft hazy cloud bands.
* **Lighting:** Late dusk / twilight ambient light with warm sunset glow behind low horizon clouds and illuminated streetlamps and lighthouse lantern lights.
* **Background:** Distant city/harbor skyline with cranes along the left horizon beneath a fading twilight sky.
* **Composition & Motion:** Static, tripod-steady vertical (9:16) framing; the breakwater extends diagonally from the lower right toward the middle-left; water ripples move gently and continuously while the camera remains completely still.
* **Style:** Realistic outdoor twilight smartphone/tripod video.

---

### 2. Prompt Progression (Simple vs. Detailed)

#### Stage 1: Basic Prompt (Simple)
**Prompt:**
```text
A lighthouse on rocks by the sea at sunset.
```
* **Generated Video Behavior:** Produced a generic lighthouse with shifting camera angles, overly bright daylight colors, and flickering waves that did not match the calm dusk harbor.

#### Stage 2: Refined Prompt (Details Added)
**Prompt:**
```text
A dark stone lighthouse on a rocky breakwater lined with glowing streetlamps at dusk, calm rippling harbor water in the foreground, and a pastel peach and grey-blue sunset sky.
```
* **Generated Video Behavior:** Captured the dusk mood, rocky jetty, and streetlamps well, though the camera drifted slowly sideways and omitted the distant skyline and left-side pole.

#### Stage 3: Style & Artistic Influence Added
**Prompt:**
```text
Realistic 9:16 vertical twilight video of a dark stone lighthouse on a rocky harbor breakwater with warm glowing streetlamps, distant city skyline on the left, gentle rippling grey-blue water, and soft peach sunset clouds.
```
* **Generated Video Behavior:** Looked like genuine vertical smartphone/tripod footage with accurate twilight colors and natural water ripples.

#### Stage 4: Final Fine-Tuned Prompt (Motion, Lighting & Coherence)
**Prompt:**
```text
Static tripod-mounted 9:16 vertical realistic dusk video of a calm harbor. A dark stone lighthouse with warm glowing amber lights around its upper gallery stands on a long, rough dark rocky breakwater extending diagonally from the lower right toward the left. Warm glowing streetlamps line the breakwater, with a tall slender mast near its left end and a distant city skyline with cranes on the far left horizon. Gentle, small ripples move continuously across the cool silvery-blue water in the foreground. Soft pastel peach and golden sunset glow behind low grey-blue clouds. High temporal coherence, steady static camera, natural twilight lighting.
```
* **Generated Video Behavior:** Maintained a rock-steady static frame, consistent lighthouse and streetlamp geometry across all 5 seconds, realistic gentle water ripples, and accurate dusk lighting.

---

## 3. Deliverables (Videos)

### Original Reference Video

<video src="https://github.com/user-attachments/assets/10023b73-8203-4f82-99bc-65793cd24f8f" controls width="100%"></video>

### Final AI-Generated Video

<video src="https://github.com/user-attachments/assets/a1bf082b-355e-4289-84f9-20f3fbc43602" controls width="100%"></video>

---

### 4. Comparison Report

#### A. Simple vs. Detailed Prompt Comparison (Quality, Coherence & Style)

| Prompt Type | Visual Quality | Temporal Coherence (Frame Stability) | Motion & Camera Control | Style Accuracy |
| :--- | :--- | :--- | :--- | :--- |
| **Simple (Basic) Prompt** | Moderate; generic rocky coast and bright colors | Low; flickering water and shifting lighthouse proportions | Unwanted camera panning/drifting | Inconsistent; looked overly stylized/CGI |
| **Detailed (Fine-Tuned) Prompt** | High; sharp dark boulders, glowing lamps, and realistic water reflections | High; steady lighthouse, mast, and streetlamp positions across all frames | Locked static tripod framing with smooth, gentle water ripples | Consistent realistic 9:16 twilight video |

#### B. Original Video vs. Final Generated Video

| Evaluation Aspect | Similarities | Differences & Adjustments Made |
| :--- | :--- | :--- |
| **Objects / Subjects** | Both feature the dark stone lighthouse on a diagonal rocky breakwater, warm streetlamps, tall left-side mast, and distant skyline on the left. | The generated lighthouse appears slightly taller/closer in frame, the distant left skyline shows buildings rather than harbor cranes, and no birds appear near the tower. |
| **Colors & Lighting** | Both capture the peach-gold sunset glow behind grey-blue clouds, cool silvery-blue water, and warm amber lights. | The generated clip has slightly warmer, more saturated golden-orange sky tones and stronger golden reflections on the water surface. |
| **Composition & Motion** | Both use a 9:16 vertical static frame with gentle, continuous water ripples in the foreground. | Adding *"static tripod-mounted"* successfully eliminated AI camera drift; the generated clip is 5 seconds long compared to the 10-second original. |
| **Style** | Both appear as realistic outdoor twilight footage. | Minor natural variations remain in cloud shapes, rock placement, and exact water ripple patterns. |

---

## Key Observations
1. **Camera Stability Must Be Specified:** Without *"static tripod-mounted,"* video models default to adding pans or zooms, which breaks alignment with a still reference video.
2. **Lighting & Time of Day Control Mood:** Switching from *"sunset"* to *"dusk/twilight with glowing streetlamps"* was essential to match the balance between ambient sky light and artificial lamps.
3. **Iterative Refinement Works Best:** Moving step by step—from **Basic $\rightarrow$ Refined $\rightarrow$ Style $\rightarrow$ Fine-Tuned**—makes it easy to spot missing details (like the jetty streetlamps and diagonal layout) and correct them cleanly.

---

## Conclusion
By using detailed and well-crafted prompts, text-to-video generation models can be effective in reproducing a reference video closely. The quality, coherence, and style of the generated video depend directly on how accurately the prompt describes key elements—subjects, colors, textures, lighting direction, camera motion, and artistic style. This experiment demonstrates the importance of iterative prompt refinement when working with generative video tools to achieve stable, realistic outcomes.

---

## Result
The exploration of prompting techniques for video generation was completed successfully. Simple and detailed prompts were tested and compared on quality, coherence, and style, and the reference harbor lighthouse video was analyzed, iteratively reproduced, and evaluated through a complete comparison report.
