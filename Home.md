Welcome to the Root-Segmentation wiki!

# Project Vision

FOR agricultural researchers and plant scientists <br>
WHO need a faster, more accurate way to identify roots in soil images without damaging the plants, <br>
THE Root-Segmentation is a deep learning-based root image segmentation tool <br>
THAT automatically and reliably detects root structures in in situ images, enabling large-scale, high-throughput analysis of root traits. <br>
UNLIKE manual tracing or threshold-based software that suffers from soil noise and subjectivity, <br>
OUR PRODUCT adapts and validates proven research methods specifically to in situ root images, to deliver 2 ready-to-use segmentation models and binary masks tailored to real-world research datasets.

# Project Client

| Client | Role |
| ----------- | ---- |
| Tao Hu | Product Owner |
| Ming-Dao Chia | Stakeholder |

# Project Team

| Team member | Github | Role |
| ----------- | ------ | ---- |
| Cimeng | SimonCCMs | Researcher, Developer |
| David | davidflocondezo | Project Manager, Spokesperson |
| Grace | Gracexiehahaha | Researcher, Developer, Spokesperson |
| Songshen | Songshen1996 | Researcher, Developer |
| Yang | LeeY0846| Researcher, Developer |
| YangYi | 1yangyi | Researcher, Developer |
| Yihui | u7756380 | Researcher, Developer |
| Zhizhao |  | Researcher, Developer |

# Milestones

| Deliverable | Sprint | Due Date |
| ----------- | ------ | -------- | 
| Familiraise with existing research | Sprint 4 | 7th Aug 2025 |
| Labelling datasets | Sprint 5 | 28th Aug 2025 |
| Configure and Train Models/Evaluate and Improve tools | Sprint 5-6 | 2nd Oct 2025 |
| Document and Report findings | Sprint 6 | 23rd Oct 2025 |

# Project Video
[![Project video](http://img.youtube.com/vi/defmbYtnAaI/0.jpg)](http://www.youtube.com/watch?v=defmbYtnAaI "Team Leaf Project Video")

# Project Poster
Our project poster can be found here: [Poster link](https://drive.google.com/file/d/1q7v2w8J5HdnTCUKv1eVV6DYGKmRI_14f/view?usp=sharing)

# User Stories
<img width="905" height="552" alt="Screenshot 2025-08-28 at 2 38 32 pm" src="https://github.com/user-attachments/assets/59c82987-b87a-4d7b-b452-3dd8e41d74f6" />

#1 As a plant researcher, I want to review the two research papers and their corresponding codebases so that I can understand the existing approaches to root segmentation and identify methods to adapt for my dataset.

#2 As a plant researcher, I want to set up the segmentation tools from the research papers on my local environment so that I can run the segmentation locally, test their models, and reproduce their results as a foundation for the future training.

#3 As a plant researcher, I want to label root images by creating binary masks that distinguish roots from soil so that the dataset can be used to train segmentation models accurately.

#3.5 As a plant researcher, I want to verify the labelled root images for accuracy and consistency so that I can ensure the training data is reliable and scientifically valid.

#4 As a plant researcher, I want to train a segmentation model using the labelled dataset so that the model can learn to automatically identify roots in new soil images. 

#5 As a plant researcher, I want to test the trained model on a batch of unseen root images so that I can evaluate its performance and confirm it produces accurate segmented binary masks.

#6 As a plant researcher, I want to tweak the model parameters (such as learning rate, batch size) so that I can optimize segmentation performance on my dataset.

#7 As a plant researcher, I want to compare segmentation results across the 2 different datasets so that I can assess which of the trained models is better on which specific images.

#8 As a plant researcher, I want to flag and refine poor segmentation labelling results so that I can make sure the model gets trained on accurate and reliable labelled images.

#9 As a plant researcher, I want to compare the performance of the two segmentation tools (from the research papers) so that I can determine which approach is more effective for in situ root image analysis.

#10 As a plant researcher, I want to evaluate the final trained models against the project’s success criteria so that I can validate whether they produce reliable segmented binary masks suitable for large-scale root phenotyping.