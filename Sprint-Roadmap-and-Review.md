# Sprint 4 Plan

## Weekly tasks

### Week 1
- Meet Client
- Meet new team members
- Develop Product Vision
- Develop Project goals
- Read Research papers
- Create User Scenarios

### Week 2
- Synthesise User stories
- Create milestones
- Cont. Read Research papers
- Conduct further research 

### Week 3
- Cont. Read Research papers
- Start labelling datasets
- Cont. Condcut further research

## Project Execution & Quality

### Paper1 Group
_RPT Group (Zhizhao, Simon, Grace)_

**Research Paper:** RPT: An integrated root phenotyping toolbox for segmenting and quantifying root system architecture
**Research Github:** https://github.com/shijiawei124/RPT

**Findings**
1. Handles soil-background noise effectively
2. Advanced segmentation model: ESegFormer
3. GAN-based inpainting for broken or occluded roots
4. Validated on time-series, non-destructive data
5. Open-source and adaptable
6. We can run this code in our local laptop with CPU/GPU
7. Needs more time to Run using CPU (Around 1hr 20 minutes)
8. Using GPU (1 minute)

### Paper2 Group
_Enlighten Group (Yangyi, Yihui, Yang)_

**Research Paper:** [Application of Improved UNet and EnglightenGAN for Segmentation and Reconstruction of In Situ Roots](https://www.sciencedirect.com/science/article/pii/S2643651524001638)
**Research Github:** https://github.com/jiwd123/improved_unet

**Findings**
1. Root function: roots are essential plant organs for water and nutrient absorption
2. Research importance: accurately capturing root phenotypic information is crucial for root phenomics studies
3. The model works with images provided by the paper
4. But it doesn’t work with images provided by our client
5. Problem and Risk: The code contains only the first UNet model, but the EnlightenGAN and the second UNet are missing, which might be why it doesn’t work with our images.
6. Next step: Switch to use the RPT model instead.

### Paper3 Group
_Further Research Group (Songshen)_

**Research Summary:**(https://drive.google.com/file/d/1qejUiGR3d73AsEM71IRtws-SCqzZa0Ho/view?usp=sharing)

**Findings**
1. If required, we can switch to using the Chen (2024) research paper, as it is good with accuracy, speed and occlusion.

## Sprint 4 Retrospective
**What went well**
* Team bonding and icebreaker went well. - New team everyone working perfectly harmonized. Wonderful team.
* Scheduled meetings and communication platform is good. - Client is very supportive.
* Team has a positive attitude and willing to learn.
* Good communication platforms used.
* Good and clear workload allocation and division of tasks and instructions.

**What can be improved**
* Better estimation of tasks. This could be improved. - Allocated tasks went overtime.
* Better hardware, would be helpful for ANU to help-out.

# Sprint 5 Plan
## Weekly tasks

### Week 4
- Continue image labelling using **SegMATE**, **Photoshop**, and **manual drawing tools**  
- Explore alternative auto-labelling tools (YOLO, RootPainter, iPad apps)  
- Meet client to review labelling progress and tool usability  
- Evaluate labelling accuracy and time efficiency across methods  

### Week 5
- Continue dataset labelling (focus on Rhizobox dataset)  
- Begin **noise reduction** and **cropping** of labelled images  
- Test SegMATE’s new version (updated mid-sprint) and compare results  
- Collaborate with Songshen to test his new labelling workflow  
- Prepare for model training in next sprint  

### Week 6
- Finalise labelled dataset (~100 images total)  
- Refine masks for quality and consistency  
- Document labelling workflow steps for handover  
- Prepare slides for Sprint 5 Review presentation  

## Project Execution & Quality

### Image Labelling Progress
**Team contribution:** Entire team participated in manual and semi-automatic labelling.  
**Output:** Around 100 images labelled and cleaned.  
**Tools used:**
- **SegMATE** – primary labelling tool (later version improved usability)  
- **Photoshop** – manual refinement and clean-up of masks  
- **RootPainter / YOLO / iPad drawing apps** – tested but not adopted for main workflow  
- **Songshen’s workflow** – custom pipeline that improved mask quality and consistency  

**Process Overview:**
1. Label images using SegMATE.  
2. Export and refine masks in Photoshop.  
3. Apply noise reduction and cropping for uniformity.  
4. Compare results with other tools for verification.  

### What went wrong / blockers
1. Early SegMATE version inaccurate for complex roots.  
2. Auto-labelling tools produced poor masks.  
3. Manual Photoshop labelling was time-consuming.  
4. Updated SegMATE version improved accuracy but didn’t fix all issues.  
5. GPU hardware constraints limited model testing this sprint.

### Improvements implemented
- Integrated Songshen’s improved workflow for mask refinement.  
- Established clearer file-naming and version control for labelled data.  
- Prepared data structure compatible with RPT training input format.  

## Sprint 5 Retrospective
**What went well**
* Strong adaptability and teamwork when facing tool limitations.  
* Improved consistency and quality of labelled images.  
* Songshen’s workflow enhanced accuracy and efficiency.  
* Good communication and collaboration with clients and within team.  

**What can be improved**
* Reduce dependency on client-side tools by developing internal alternatives.  
* Improve risk management for tool compatibility and GPU access.  
* Define clearer acceptance criteria for “label quality” to save refinement time.  
* Enhance data-backup and progress-tracking process.
# Sprint 6 Plan

## Week 7
- Refine Dataset #1  
- Begin training  

## Week 8
- Start labelling Dataset #2  
- Continue training  
- No tutor meeting  

## Week 9
- Finish training  
- Handover:
  - User guide for labeling tools: **SegMATE**, **Photoshop**, **Songshen Method**, **Manual Drawing Tools**, etc
  - User guide for our trained models: **RPT**
  - Notes for Students  
  - Notes for Clients  

# Sprint 6 Retrospective
**What went well**
* Division of tasks was good.
* Completion tracking was good and easy to keep track of.
* Team communication good on TEAMS
* Client communication good on TEAMS

**What can be improved**
* Have a more in depth acceptance criteria for the labelling. Client changed his mind on the requirements acceptance. Maybe show pictures of root comparisons.
