## 1. Purpose
This handover document provides all materials, insights, and guidance necessary for clients and incoming teams to continue development, testing, and application of the *In Situ Root Image Segmentation* project.

---

## 2. Handover Package Contents

### 2.1 Client Notes
#### 2.1.1 Overview of project objectives, scope, and key milestones achieved.  
This semester, we worked on delivering 2 trained ONNX models based on the RPT Toolbox. As part of this process, we undertook Manual labelling of over 100+ images using various methods and provided the labelled images as a deliverable item. Additionally, we developed several manual labelling methods and also have provided documentation for all steps of the project, including how to train the models.

* Our final report can be found here: [Final Report](https://drive.google.com/file/d/1kS1rZbWruHAGt-8QDbwBgxXZd-ElVogf/view?usp=drive_link)
* A full list of deliverables and milestones achieved can be found here: [Sprint Roadmap](https://github.com/squashking/Root-Segmentation/wiki/Sprint-Roadmap-and-Review)

#### 2.1.2 Summary of communications, client feedback, and decisions.  
_This can be found through the following:_
* [Meeting Minutes](https://github.com/squashking/Root-Segmentation/wiki/Meeting-Minutes)
* [Feedback Register](https://github.com/squashking/Root-Segmentation/wiki/Feedback-Register)

#### 2.1.3 Links to datasets, trained models, and documentation repositories.
* [Dataset #1 + labelled images](https://drive.google.com/drive/folders/1guGYkHtim8e8x2MDuBWJA2HlGukNhqCD?usp=sharing)
* [Dataset #2 + labelled images](https://anu365.sharepoint.com/:f:/s/APPF/El3HkWgX5H9NvSQSVA-rL5QBJK737LMPp3iLLoIzutW3_Q?e=QMkUu1)
* Trained models can be found in this repository

### 2.2 Key Information for New Team Members
#### 2.2.1 Summary of current progress and remaining tasks.

  **Current Progress:**
  We have successfully completed all tasks for the project including the new dataset labeling phase, ensuring higher-quality and more diverse    annotations to   improve model robustness. Based on the RPT (Root Phenotyping Toolbox) model, we have trained two versions of our root segmentation model, each designed to capture different structural and visual characteristics from the dataset. Preliminary evaluations show that both models perform well on the newly labeled samples, indicating a solid foundation for further improvement in future projects.

  **Future Project Tasks:**
Our next steps can focus on two main areas:
  1. Expanding the Dataset:
Continue labeling additional images to increase dataset size and diversity. This will help the model generalize better to unseen samples and reduce overfitting.

  2. Model Optimization and Retraining:
Retrain and fine-tune the RPT-based models using the extended dataset. This includes adjusting hyperparameters, experimenting with augmentation techniques, and conducting quantitative evaluations to identify the best-performing configuration.

  **Goal:**
The final goal is to achieve a more accurate, stable, and efficient segmentation model capable of handling various root image conditions across datasets.
  
#### 2.2.2 Known technical dependencies and environment setup details
Details can be found here: [Environment details](https://github.com/squashking/Root-Segmentation/blob/main/RPT/README.md). 
 
#### 2.2.3 Key contacts and roles (e.g., client liaison, lead researcher, technical advisor).

  **Project Manager / Client Liaison:**  
  **David**  
  Responsible for maintaining consistent communication with the client, organizing regular meetings, gathering feedback, and ensuring that all project deliverables align with the client’s expectations and overall goals. Managed and coordinated the delivery plan and handover.

  **Lead Researcher:**  
  **Yihui Sun**  
  Leads the overall research direction, including literature review, research methodology design, and evaluation of segmentation models based on the RPT framework. Oversees experiment planning, documentation, and analysis.

  **Technical Lead / Machine Learning Engineer:**  
  **Songshen Xie**  
  Responsible for implementing and optimizing the model architecture, training pipelines, and evaluation metrics using PyTorch. Handles debugging, code integration, and overall system performance enhancement.

  **Data Annotation Coordinators:**  
  **Grace**, **Yang Li**, **Yangyi Li**, **Cimeng Chen**  
  Manage the dataset labeling workflow and quality control. Coordinate the use of SegMATE and Photoshop to create high-quality binary masks and maintain consistency across datasets from multiple sources.

  **Technical developer:**  
  **Zhizhao Sun**  
  Worked on some labelling and development/training of the model.

  **Spokespersons:**
  **Grace** and **David**  
  Serve as the official spokespersons for the project. They are responsible for presenting project progress during meetings, communicating key updates to the client and tutor, and representing the team in formal reviews or presentations.  
  Their duties include summarizing development outcomes, coordinating feedback from stakeholders, and ensuring that all external communications accurately reflect the team’s work and goals.

---

## 3. User Guides

### 3.1 Labeling Tools
#### 3.1.1 SegMATE
_Overview, labeling workflow, and important notes._

1. **Drawing a Box**
- Hold **Ctrl**  
- Drag the mouse and release  
- *(Optional)* Hold **Shift** to add multiple boxes  

2. **Clicking a Point**
- Hold **Ctrl**  
- Left-click for **positive points**  
- Right-click for **negative points**  
- *(Optional)* Hold **Shift** to add multiple points  

3. **Drawing Multiple Boxes in a Region of Interest Automatically**
- Hold **Alt**  
- Drag the mouse to draw a loop enclosing the region of interest  
- Release the mouse  

4. **Important Notes**
- Always switch on **“split” mode** for root segmentation.  
  - To check if you are in split mode, press **Ctrl + Space** (this also toggles the prompt type between *point* and *box*).  
- Always **export both the prompts and the mask** when you finish.  
  - The prompt file is essential if you want to modify the segmentation later.  

#### 3.1.2 Photoshop
_Binary mask creation, layer management, and consistency tips._

1. Open the raw image with Photoshop
2. Create a new layer and focus on it (avoiding drawing on the raw image layer)
3. Fill the new layer with pure black (rgb(0,0,0))
4. Adjust the opacity of the new layer to 35%
5. Use the Pencil tool to draw the roots with pure white (rgb(255,255,255))
6. Export the new layer in PNG format

**Useful shortcuts**
- Ctrl + Scroll wheel to scroll horizontally
- Alt + Scroll wheel to zoom in or out
- Ctrl + C to undo and Ctrl + Shift + C to redo

#### 3.1.3 Songshen Method
_Description of our preprocessing and labelling pipeline._

**Step 1: Image Preprocessing**
- Go to <https://liblib.art/sd> and sign in or sign up using WeChat.
- Scroll down and click **ControlNet**, then upload the original image.
- Tick **Enable**, **Perfect Pixel**, and **Allow Preview**.
- Under **Control Type**, select **Lineart**.
- For **Preprocessor**, select **Invert**.
- For **Ending Control Step**, set **1**.
- Click **Run & Preview** on the right side of the Preprocessor section.
- Return to **ControlNet** and save the image from **Preprocessor Preview** (flip vertically if needed).
- If you don’t use WeChat, use <https://www.shakker.ai/sd>, which achieves the same effect.

**Step 2: Adjustments in Photoshop (PS)**
1. Open the preprocessed image in Photoshop. Press **Ctrl+J** to duplicate the layer, then hide **Layer 0** (the original).
2. Go to **Image → Adjustments → Brightness/Contrast**, set **Contrast = 100**.
3. Open the **Channels** panel. Identify the channel with best contrast (e.g., **Green**), right-click it, and **Duplicate Channel**.
4. With the duplicated channel selected: **Ctrl+A** (Select All), **Ctrl+C** (Copy). Switch back to **Layers**, **Paste**, and hide the original duplicate layer so you only work on the pasted channel copy.
5. Go to **Image → Adjustments → Levels**:
   - Right slider ≈ **237**
   - Left slider ≈ **55**
   - Mid slider ≈ **0.85**
   - Use **Preview** to check results.
6. Go to **Filter → Sharpen → Smart Sharpen**. Set **Radius ≈ 7.5** (range 5–10). Zoom in to inspect both thick and thin roots.
7. Go to **Filter → Other → High Pass**. Set **Radius ≈ 50** (range 40–60).
8. Go to **Image → Adjustments → Invert** (roots become white).
9. Go to **Image → Adjustments → Threshold**. Increase threshold (e.g., **162**) while zoomed in to validate details.
10. Compare with the original in another layer; tweak via **History** if needed.
11. Save as **PNG (no compression)**.

**Step 3: Noise Filtering in Colab**
- Copy code from **noiseRemover.ipynb** (GitHub) into **Google Colab**.
- Upload the PNG from the previous step.
- Update the filename in code and set `min_area ≈ 125`.
- Run to remove noise while preserving details.
- Save the output as **root_mask_filtered.png**; optionally do a final clean-up in Photoshop.

**Step 4: Updated Adjustments in Photoshop (PS) (Photopea)**
For similar adjustments without PS: <https://www.photopea.com/>
- **Select → Focus Area**
- **Image → Adjustments → Desaturate**
- **Filter → Sharpen → Smart Sharpen** (Amount = 250, Radius = 3)
- **Image → Adjustments → Brightness/Contrast**
- **Image → Adjustments → Levels**
- **Image → Adjustments → Invert**
- **Image → Adjustments → Threshold**

#### 3.1.4 Manual Drawing Tools
_Based on the result from **Songshen Method, Step 2**, the mask is further refined as follows_

**Drawing using Photoshop and Huashijie Pro on Pad**

**Step 1: Create a distinguishable colour difference between the roots and the mask**
- Open the original image and the mask in the same document.
- Place the original image on the lower layer and the mask on the upper layer.
- Select the mask layer.
- Go to **Menu → Select → Color Range**. Use the Eyedropper tool to click the white area and adjust **Fuzziness** until the white area is fully selected.
- Confirm to get a marching ants selection (the white area is selected).
- Create a new layer and fill it with red or blue (**Shift+F5 → Use: Foreground Colour**).
- Deselect the selection (**Ctrl+D**).

Now the white mask becomes a colored mask (e.g., blue) for easier refinement.

**Step 2: Add missing fine roots manually**
- Merge the blue mask and the original image into one layer and set the blue layer’s transparency to **50%** so the roots are visible.
- Add the missing fine roots by hand-drawing blue lines using the **Huashijie Pro** app on an Android pad.
- Save the refined blue mask and use Photoshop to resize it back to **3456×5184** to avoid mismatch problems.
- Use the script **convert_colored_mask_to_binary.ipynb** to convert the blue mask back into a binary mask. This completes the refinement.

**Step 3: Confirm the labelling result**
- Open the final binary mask in **SegMATE** to verify that all roots are detected and no unwanted regions are included.
- If unwanted strokes are present, open the mask in Photoshop, set the pen color to black, and draw over the unwanted areas to remove them.

#### 3.1.5 GIMP
_Here is steps of using Gimp to visualize your segmentation results (segmentation quality check), Very Very simple, detailed steps:_
 
1. File → Open original RGB image
2. File → "Open as layers" and select the binary mask image
3. Click “Select” → “By color”, click the white area (roots) in the mask image
4. Click “Edit” → File with FG (Foreground) color (e.g., blue), you need to set the foreground color beforehand
5. Ctrl + C (copy)
6. Ctrl + V (paste), a new layer will be created on the top with the roots in foreground color, you can change the transparency of this layer to semi-transparent
7. Remove the mask layer below
8. Click “Select (menu)” → None, now you should see the original RGB image with the roots enhanced in foreground color

#### 3.1.6 Unified Labeling Workflow (General Method)

_This end-to-end method combines ControlNet preprocessing → code-based noise reduction → tablet/PS manual touch-up → temporary coloured-mask comparison → SegMATE/GIMP final QA. It is robust for dense/complex in-situ root images._

**Inputs**
- Original RGB image(s)

**Outputs**
- Final binary mask(s) (white = root, black = background), PNG format
- (Optional) Prompt files from SegMATE for later edits

##### Step 0: Project Setup & Conventions
- **Folder layout**  
- **Naming**: keep base names consistent, e.g., `IMG_0001.jpg → IMG_0001_mask.png`.
- **Bit depth**: keep masks as 8-bit PNG.
- **Colour space**: sRGB for images; binary masks strictly 0 or 255.

##### Step 1: ControlNet Preprocessing (Lineart extraction)
_Option A (WeChat users):_ <https://liblib.art/sd> → **ControlNet**
1. Tick **Enable**, **Perfect Pixel**, **Allow Preview**.
2. **Control Type**: **Lineart**.
3. **Preprocessor**: **Invert**.
4. **Ending Control Step**: **1**.
5. **Run & Preview**, then save the **Preprocessor Preview** image (flip vertically if needed).

_Option B (No WeChat):_ <https://www.shakker.ai/sd> with equivalent ControlNet settings.

**Result**: a high-contrast “lineart-like” image (`masks_raw/IMG_0001_lineart.png`) to boost root–soil separability.

##### Step 2: Photoshop (or Photopea) Contrast Shaping → Initial Binary
_Aim: push roots toward white, background toward black, without losing fine details._

In **Photoshop**:
1. Open the preprocessed image → **Ctrl+J** to duplicate; hide the original.
2. **Image → Adjustments → Brightness/Contrast** → set **Contrast = 100**.
3. **Channels**: identify the best-contrast channel (often **Green**); right-click → **Duplicate Channel**.  
 - **Ctrl+A**, **Ctrl+C**, switch back to **Layers**, **Paste**.
4. **Image → Adjustments → Levels** (typical starting values):
 - **Left (black)** ≈ **55**, **Mid** ≈ **0.85**, **Right (white)** ≈ **237**
5. **Filter → Sharpen → Smart Sharpen** (Radius ≈ **5–10**, try **7.5**).
6. **Filter → Other → High Pass** (Radius ≈ **40–60**, try **50**).
7. **Image → Adjustments → Invert** (roots become white).
8. **Image → Adjustments → Threshold** (start around **162**, adjust while zoomed in).
9. **Export** as PNG → `masks_raw/IMG_0001_thresh.png`.

_In **Photopea** (browser alternative):_
- Use: **Select → Focus Area**, **Desaturate**, **Smart Sharpen** (Amount 250, Radius 3), **Brightness/Contrast**, **Levels**, **Invert**, **Threshold**.

##### Step 3: Code-Based Noise Reduction (Colab)
_Use your `noiseRemover.ipynb` to remove small speckles while preserving fine roots._

1. Upload `masks_raw/IMG_0001_thresh.png`.
2. Set a minimum component area (start with **min_area ≈ 125**; adjust per dataset).
3. Run the notebook to produce:
 - `masks_filtered/IMG_0001_mask_filtered.png`

> Tip: If thin roots get eroded, lower `min_area` slightly; if noise persists, increase it gradually.

##### Step 4: Manual Refinement (Tablet/PS)
_Aim: restore missed fine roots and remove residual artifacts, with high precision._

**Make the mask easy to see while editing:**
1. Open original RGB and filtered mask in one PS document.
2. Ensure mask layer is selected:
 - **Select → Color Range** → click white mask → adjust **Fuzziness** until all mask is selected.
 - **Shift+F5 → Fill** selection with a strong colour (e.g., blue).
3. Set the coloured mask layer’s **Opacity ≈ 50%** above the RGB image.

**Manual touch-up (e.g., Huashijie Pro on tablet or PS Pencil):**
- Trace **missing fine roots** with the coloured stroke.
- Erase **false positives** (non-root strokes).
- Keep zooming to validate thin structures.
- When done, resize back to the **original resolution** (e.g., **3456×5184**) to prevent mismatch.

**Convert coloured mask back to binary:**
- Use your `convert_colored_mask_to_binary.ipynb` (or simple PS threshold) to produce  
`masks_final/IMG_0001_mask.png` (white roots on black background).

##### Step 5: Final Quality Assurance (SegMATE / GIMP)
**SegMATE check**
- Load `masks_final/IMG_0001_mask.png` with the original image.
- Verify full root coverage and absence of spurious regions.
- If using SegMATE prompts, **export both mask and prompts** for future edits.

**GIMP overlay (quick visual QA)**
1. File → Open original RGB.
2. File → **Open as layers** → select final mask.
3. **Select → By Color** on the white mask → **Edit → Fill with FG** (e.g., blue).
4. **Copy → Paste** (new top layer); adjust transparency to semi-transparent.
5. Remove the old mask layer; **Select → None**.
6. Save overlay to `overlays/IMG_0001_overlay.png` for records.

##### Step 6: Packaging & Handover
- **Binary masks**: `masks_final/*.png` (8-bit, white roots, black background).
- **Overlays**: `overlays/*.png` (for reviewers/users to quickly assess quality).
- **Prompts (optional)**: `prompts/*.json` from SegMATE to allow iterative edits.
- **README** in the dataset folder:
- Tool versions (SegMATE build, PS/Photopea date), key thresholds, `min_area`, and any deviations.

##### Quick Tips & Pitfalls
- Always keep a **non-destructive workflow** (work on duplicates, keep originals).
- Verify resolution **before** saving final masks to avoid training-time mismatches.
- If ControlNet output is flipped, **fix orientation immediately** to avoid later confusion.
- Thin-root preservation depends on **Levels/Threshold** tuning (_Step 2_) and **min_area** (_Step 3_).  
Iterate lightly—**small changes** can have large effects.
- Keep an **example gallery** (3–5 overlays) to calibrate team acceptance criteria.

##### Keyboard Shortcuts (PS)
- **Ctrl + Scroll** = horizontal scroll  
- **Alt + Scroll** = zoom in/out  
- **Ctrl + Z / Ctrl + Shift + Z** = undo/redo



### 3.2 Model User Guide (RPT)
_The following details the overview of the Root Phenotyping Toolbox (RPT) setup and configuration. It will detail the Model structure and dependencies (UNet + CBAM + subpixel convolution), and provide instructions to train, test, and evaluate the model._

#### 3.2.1 Preparing the Dataset
- Place the **original images** and **masks** into the two designated folders (they must match as shown in the reference example).  
- Ensure that the **image filenames** and **mask filenames** are the same.  
<img width="381" height="156" alt="image" src="https://github.com/user-attachments/assets/fdbe6216-afe1-4fbd-8aa2-1454ebb1ca94" />

- Run `check_dataset_en.py` to validate the dataset.  
  - If all data formats are correct, you will see a confirmation message.
<img width="865" height="344" alt="image" src="https://github.com/user-attachments/assets/424f9a35-0c0f-4fa3-8d97-9a1529edcfd5" />

#### 3.2.2 Training
- Open the **GUI** and switch to the **training interface**.  
- Note: Only **GPU training** is supported.  
- Choose appropriate parameters.  
- Start training.
<img width="865" height="513" alt="image" src="https://github.com/user-attachments/assets/50bd7d92-3be8-4918-b5fe-fa277bdd7b2a" />
  
#### 3.2.3 Output
- The training produces a file in **`.pdparams` format**.  
- This output file can be used directly for **prediction**.
<img width="967" height="2296" alt="image" src="https://github.com/user-attachments/assets/f471cb3d-0588-4e73-af9b-b1e8ea0f0131" />
  
#### 3.2.4 Result
*Example result screenshot*  
<img width="611" height="407" alt="image" src="https://github.com/user-attachments/assets/03dc77b9-ebad-471f-b012-6bf0141e3b87" />
<img width="616" height="411" alt="image" src="https://github.com/user-attachments/assets/9aa239a7-b857-4f50-848e-64fbc5e20580" />

#### 3.2.5 ONNX Conversion

After completing model training in PaddlePaddle, the RPT (Root Phenotyping Toolbox) models were exported into the ONNX (Open Neural Network Exchange) format to enable general-purpose deployment across frameworks.

##### Exporter and Format

* The conversion was carried out using the official Paddle2ONNX tool via terminal commands.
* The original model checkpoints were stored in the .pdparams format, which was then converted to .onnx for cross-platform compatibility.

##### Code Implementation

* The first functional export script was credited to Yihui, after which the code was simplified to improve readability and maintainability.

##### Strict Input Parity Requirement

* For successful inference, the preprocessing pipeline (resize, crop, data type, channel order, and normalization) had to exactly match that used during RPT prediction.
* Any mismatch silently degraded accuracy, highlighting the need for consistent preprocessing between training and inference.

##### Conversion Challenges and Fixes

* A Paddle uniform-random operator—used only during training—initially caused conversion errors.
* Removing such stochastic, training-only operations resolved the issue.
* This step followed best practices outlined in the Paddle2ONNX documentation.

##### Deployment Note

* The ONNX model enables faster and more flexible inference in different environments (e.g., PyTorch, TensorRT, ONNXRuntime).
* Ensuring complete replication of input preprocessing and network structure is essential for preserving segmentation performance.

---

## 4. Project Risks
- **Technical Risks:** Environment mismatch, GPU dependency.  
- **Data Quality Risks:** Inconsistent labelling, soil noise interference.  
- **Continuity Risks:** Knowledge transfer gaps, incomplete documentation.  

**Mitigation Recommendations:**  
Document setup steps, maintain dataset versioning, and validate model checkpoints regularly.

Complete list of risks can be found in our risk register here: [Risk Register](https://github.com/squashking/Root-Segmentation/wiki/Risk-Register)

---

## 5. Project Backlog
- All completed. 
Working on the Sprint Grade Case now which is due on 2nd Nov.
---

## 6. Project Advice

### 6.1 Labelling tool choice

During our Sprint 5 work, we experimented with several approaches to labelling in-situ root images and identified three practical methods. The first is **manual labelling in Photoshop or similar software**, which delivers the highest accuracy and full control over fine-root details but is the most time-consuming. The second is an **integrated semi-automatic workflow** that combines ControlNet preprocessing for line-art extraction, Colab-based noise reduction, and manual refinement on tablets or in Photoshop, followed by temporary coloured-mask comparison and final verification in SegMATE or GIMP. This approach proved to be the most balanced in terms of efficiency and precision, though it can still generate minor noise artefacts on low-quality images. The third is the **SegMATE tool** developed by our client, which enables rapid interactive labelling but was less robust for dense or complex root systems during testing. However, once our trained models are integrated into SegMATE, SegMATE’s performance and generalisability are expected to improve significantly. We recommend evaluating these three options and choosing the workflow that best matches your dataset quality, available computing resources, and required accuracy.

### 6.2 Stakeholder Engagement

Our clients from APPN have been really helpful and supportive. They do have high expectations for the TechLauncher team, but they also understand the challenges we face as students. If you run into any problems or have questions, just reach out to them directly. They’re friendly, approachable, and always willing to help where they can.

Additionally, just a general note, please make sure that very early in the project you have sufficient acceptance criteria for your deliverables so that you have a concise defintion of what success looks like for each itemised deliverable. This ensures that the client can QA and approve your work without need of many revisions.

---

## 7. Appendices
- Shi J, Xie S, Li W, Wang X, Wang J, Chen Y, Chang Y, Lou Q, Yang W. RPT: An integrated root phenotyping toolbox for segmenting and quantifying root system architecture. Plant Biotechnol J. 2025 Jun;23(6):2095-2109. doi: 10.1111/pbi.70040. Epub 2025 Mar 12. PMID: 40074292; PMCID: PMC12120892.

---
