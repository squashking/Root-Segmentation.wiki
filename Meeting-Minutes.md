## Client weekly meeting week11
_(16/10/2025 10:00am-11:00am)_

Introduction - Last meeting for the semester! How is everyone going/feeling

Client announces that this meeting will be the last of the semester and thanks everyone for their work this semester. He also checks in on the progress of the final report. He announces that he will be hiring one student from the team. Individual team member checks proceed.

**Questions for client:**
- Do you have any specific requirements or format for the report?

**Client feedback:**
- Client reminded everyone that he will be on holiday from the 17th of October and hasn’t had a chance to review the code submitted yet.

### Action items:
- Finish report
- Start sprint grade case

## Client weekly meeting week10
_(09/10/2025 10:00am-11:00am)_

Introduction - Final day for sprint 6! How is everyone going/feeling

Client checks in on the progress of the revised labelling and the models. He reiterates the importance of having the model converted to ONNX format. He also provides a tour of the APPN plant facility and walks us through the work being conducted.

**Questions for client:**
- Technical questions about the ONNX format

**Client feedback:**
- Client said he is happy with the recent labelling provided and one of the provided models works and the 2nd doesn’t work on his computer and might need revision

### Action items:
- Finish model conversion to onnx
- Review 2nd model

## Client weekly meeting week9
_(02/10/2025 10:00am-11:00am)_

Introduction - How is everyone going/feeling

Client checks in on the progress of the revised labelling and the training. Grace updates the client on labelling progress, Yihui shows the trained model and how it works.

**Questions for client:**
- 

**Client feedback:**
- Client mentioned that he will be on holiday from the 17th of October.

### Action items:
- Finish labelling
- Start training the second dataset

## Client weekly meeting week8
_(25/09/2025 10:00am-11:00am)_

Introduction - How is everyone going/feeling

Client provides a new version of SegMATE - New version can now check the labelling accuracy and can be used for acceptance criteria.

**Questions for client:**
- How does the SegMATE checking work?
- Do all labelling need to be revisted to pass the SegMATE labelling?

**Client feedback:**
- Client is not happy with the method for labelling, prefers manual or using segMate + manual

### Action items:
- Continue labelling
- Start training the first dataset

## Client weekly meeting week7  
_(18/09/2025 10:00am-11:00am)_

Introduction - How is everyone going/feeling

Client provides a new version of SegMATE - New version can use the boxes for labelling a little bit better.

**Questions for client:**
- What format will the trained model need to be provided in?
- How can we label the data without manual labelling?

**Client feedback:**
- Client is happy with the labelling speed but thinks the labelling can be improved.

### Action items:
- Continue labelling

## Client weekly meeting week6  
_(28/08/2025 10:00am-11:00am)_

Introduction - How is everyone going/feeling

Updates to client:
SegMate, PaddleSeg and Label Studio did not work well. Most of us moved to manual labelling using PS or drawing by hands on Pads.

Questions for client:
- What is the ground truth looks like/what is the acceptance criteria of labelling results?
- How can we check once we have labelled the data?
- When can we be provided with the second data set?
- What is ONNX model and how’s our work related to it?
- The current labelling methods are too time-consuming; do we have to label all the data from the first data set? 

Client’s response:
Labelling results should include all the roots but no sand or rocks from the background. Can use GIMP to double check the labelling results.

### Action items:
Tried GIMP to check labelling results and continue to work on labelling the first data while trying to figure out more efficient ways of labelling.

## Client weekly meeting week5  
_(21/08/2025 10:00am-11:00am)_

Introduction - How is everyone going/feeling

Updates to client:
Since the client provided the first data set last week’s afternoon, we starting working on them using different labelling methods. Many of us tried SegMate but it did not work well as expected. We also tried Root Painter for labelling, but it did not work properly.

Client’s response:
The client updated SegMATE and this time it will not freeze the window during usage. He also suggested that if SegMATE does not work well, we can try other labelling tools such as PaddleSeg and Label Studio. 

Questions for client:
-	Do we need to label images with almost no roots?
-	Can we crop the images and label then separately?
-	If we want to do manual labelling, can you provide us with PS?
-	Since we need to fulfill the requirements of Tech Launcher program, can we do any coding work? 

### Action items:
Allocating labelling tasks and starting to work on the first data set using SegMATE and PS. 

## Client weekly meeting week4  
_(14/08/2025 10:00am-11:00am)_

Introduction - How is everyone going/feeling

Questions for client:
- Who are the direct users for? (Users)
- Specific use cases?
- What are the benefits of this?
- What are competitive options?
- Are there any risks that you are aware of right now?
- When can we get the data to label?

Risks brought up:
- What happens if we can't get the GPU Requirements for the tools

### Action items:
- Test out if the segmentation works with regular GPU

## Client weekly meeting week3  
_(07/08/2025 10:00am-11:00am)_

Introduction - How is everyone going/feeling

Client provides a GPU to use and is tested on multiple computers

**Questions for client:**
- Will we have to train our own model? Yes
- The code of the 2nd paper is incomplete. Only contains one model of the 3 which should be there? It's challenging but its great work you can do to solve the problem yourselves.
- Results of the initial predict, are they satisfactory? No

**Client feedback:**
- Client is happy about the current work we have delivered and wants us to make sure we have a deep understanding of the next steps by end of today.
- Client is not happy with the result of the both tool outputs from the selected papers.
- Might have to choose an alternative tool/repo from one of the papers explored by songshen
- Client says they don’t want papers published before 2020 to be reviewed.

### Action items:
- Test out other models in the RPT Repo
- Fix issues with black images when testing
- Review the expanded research as a group

## Client weekly meeting week2  
_(31/07/2025 10:00am-11:00am)_

Introduction - How is everyone going/feeling

Questions for client:
- Who are direct users for? (Users)
- Specific use cases?
- What are the benefits of this?
- What are competitive options?
- Are there any risks that you are aware of right now?

Risks brought up:
- What happens if we can't get the GPU Requirements for the tools

### Action items:
- Test out if the segmentation works with regular GPU

## Client weekly meeting week1  
_(24/07/2025 10:00am-11:00am)_

Introduction – Welcome new team members 

**About the project**

Previous project   [Hyperspectral image processing](https://anu365-my.sharepoint.com/:v:/g/personal/u7760566_anu_edu_au/EVOPlnfdSyxCl2CgG8GNEGYBIEA9-NaeR3diNrKfSjz05g?e=k23OLI)  [technical report](https://anu365-my.sharepoint.com/:b:/g/personal/u7543503_anu_edu_au/Ealex0PuwVNMt6Bs6rFrawYB-qds2a2WTBiQKwf901XjDQ?e=p2bXr4)   [showcase video](https://anu365-my.sharepoint.com/:v:/g/personal/u7581844_anu_edu_au/EQQADqOGjcxMp6MqzF3rlbABcB7ImczAEHE9jmrdklnMXg?e=V2fuhz)  

**New project:** In situ root image segmentation using deep learning 

**Project objectives:**

**Project Objecties:**
- Survey methods for root segmentation. Not roots that are extracted from the ground but for institute root segmentation.
    - Client has pinpointed 2 methods which we can test
    - Test/adapt 2 papers with GitHub repos ready to be tested. Maybe code needs to be changed or adapted.
        - Work needs to be done e.g. label root images, train own model,
    - Find the best workable method. Client will give us images that we need to segment by the end of the semester.

**Deliverable:**
- A model that works (2 models) for the dataset
- A segmented data test (segmented binary mask)
Evaluation criteria:
- Make the existing method workable. (Don’t need to improve on it)

**Timeline:**
Week 1-3: Read 2 papers and any dependent papers associated.<br/>
Weeks 4-6: Labelling root images<br/>
Weeks 7-9:  Train own model and Identify best workable method<br/>
Weeks 10-12: Handover and Delivery<br/>

Project duration: one semester 

References 

Paper: https://onlinelibrary.wiley.com/doi/full/10.1111/pbi.70040 
Github: https://github.com/shijiawei124/RPT 
Paper: https://www.sciencedirect.com/science/article/pii/S2643651524001638 
Github: https://github.com/jiwd123/improved_unet

### Action items:
- Setup project and deliverables
- Conduct planning poker and estimation of tasks
- Read research papers