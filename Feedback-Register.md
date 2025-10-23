## Sprint 4
### Client Feedback
Nil

### Tutor Feedback for Sprint 4 Review

Here is your sprint 4 review feedback.
- Stakeholder Engagement: HD 
- Planning and Organisation: D 
- Execution and Quality: D
- Reflection and Improvement: D

Feedback from tutor:   
1. Stakeholder Engagement: Your stakeholder engagement with both the client and with me was excellent. I noticed you’ve been proactive in seeking clarification from the stakeholder. Great to see consistent effort incorporating stakeholder feedback into your work. I was impressed with how well you took ownership of your work in this area.

2. Planning and Organization: You’ve shown a solid understanding of Agile practices and walked through your product vision, user stories, persona, and scenario clearly. Your project documentation was of a good standard. Well done.
Suggestion: Two user stories may not be enough at this stage. For example, with your root image segmentation tool, what user stories could capture different types of users or use cases? Try to give examples and expand on these. Also, try prioritizing PBIs more clearly to show how you’re managing scope and risk. 

3. Execution and Quality: Your research results were clearly presented. Great work. The team put solid effort into understanding the two research papers and the RPT and UNet models. Team mentioned being offered access to a mobile GPU (1080 GTX AORUS), which didn’t seem to work, and that uploading code to Google Colab took 5 hours. You might want to explore alternatives such as AWS EC2 with GPU instances or Google Cloud AI Platform Notebooks, they might offer free tier for students.

4. Reflection and Improvement: Your sprint retrospective documentation looks okay, but consider adding action items to make it more meaningful. Try maintaining a shared log to capture individual reflections, or ensure outcomes reflect input from the whole team.
I’d also appreciate if everyone could stay more engaged during sprint reviews and retrospectives and pay attention when others are speaking. It would be better if everyone can have a voice in these sessions.

## Sprint 5
### Client Feedback
| Item | Raised by |Feedback recieved |
| ----------- | ---- | ------------- |
| Is this labelling fine? this is made by photoshop <br/> <img width="156" height="214" alt="image" src="https://github.com/user-attachments/assets/c5d2ba02-b4b6-4a25-bd36-15bc0be1da5a" /> | Songshen | Thanks Songshen. It looks like you included too many sands. |
| Just want to verify the acceptance of this <br/> <img width="156" height="214" alt="image" src="https://github.com/user-attachments/assets/74899f57-63e8-4e70-b983-1df389848e5e" /> | Songshen | Looks good. But you need to check by superimposing the mask on the original image. |

### Tutor Feedback for Sprint 5 Review
Thank you for your Sprint 5 work so far. Please find the feedback below:
- Stakeholder Engagement: HD
- Planning and Organisation: CR
- Execution and Quality: HD
- Reflection and Improvement: D

Feedback from tutor:   
1. Stakeholder Engagement
You’ve shown strong communication with stakeholders and a clear understanding of what is achievable. I appreciate how proactive you are in keeping everyone informed. Just make sure the client meetings are also updated - I couldn’t find any meeting minutes for Sprint 5 in your repo (only Sprint 4), though it’s possible I missed them. It was also good to see you meeting Tao and Ming in person at the Hive and keeping communication going through Teams. I also note that Yang made a good point to the client about the challenges of manual labelling.

2. Planning and Organisation
Overall this is satisfactory, but tracking should be improved, especially for an END team. Not all Sprint 5 issues have been reflected, and some are missing assignees. The risk log for Sprint 5 currently has only one item, and Sprint 6 seems still seems to contain placeholders, which is confusing. Since you’ve mentioned expecting higher marks, please make sure this is also reflected in the repo as well. Issues should include clearer tracking, workload estimates, and follow-ups. It would also be useful to map out high-level milestones for the whole project (e.g. dataset preparation, model training, validation, tool integration, user testing, final release), which currently are missing from the repo.

3. Execution and Quality
Good progress here. You explored multiple tools, including Segmate, Photoshop, RootPainter, and YOLO, though most did not provide reliable results. Manual labelling in Photoshop took 2–3 hours per image, which is understandably stressful. You also tested a new version of Segmate (still with limited results) and developed a new workflow that helped speed up and automate some tasks. The noise reduction workflow from Songshen showed improvements (from original images with particles to cropped, cleaner outputs). This is a solid effort and shows your persistence in testing alternatives, excellent.
Note: Extra consideration are made to team’s special situation when giving the indicative grade.

4. Reflection and Improvement
Overall it's good. At the moment, I couldn’t find retrospective notes in your GitHub repo. Try recording individual reflections and then summarising themes as a team. Possible points you could include: what you learned about each other’s skills, any communication overheads, how to make better use of GitHub Projects, and how to leverage team diversity.

## Sprint 6
### Client Feedback
| Item | Raised by |Feedback recieved |
| ----------- | ---- | ------------- |
| Hi Tao, I encounter a problem when using SegMATE for refining the labelled mask: I ctrl+s to save the mask, but the mask looks all black as shown in the image here. Is there any way I can output it as a binary mask? <br/> <img width="161" height="71" alt="image" src="https://github.com/user-attachments/assets/b9564159-2d3e-4288-9997-08ac171c67a9" /> | Grace | Hi Grace. I just looked into the issue. In some sense it's not really an issue. The mask image has 0/1 values, so the mask looks too dark to be seen. I probably should have changed it to 0/255 for easier visualization. It used to be 0/255 image, but after the update it becomes 0/1 for some reason.  |
| Labelled Dataset #1 | Everyone | Folder 2024-03-28 is well labelled. Great job! But I find one image which was initially in the folder got missing. IMG_7108.JPG, was it moved to other folders? <br/> Only a little imperfection on IMG_7092.JPG. It can be easily fixed with SegMATE. I have uploaded the improved mask to your folder. you don't have to take actions. By the way, the final images used for training are supposed to be "upright", so please rotate them if necessary. <br/> Folder 2024-04-02: the labells are not acceptable. Please use proper tools to redo them. Also remember to save the mask in png format (not jpg). <br/> Folder 2024-04-04: please use Phtoshop or Gimp to refine your labelling. You cannot rely on basic image processing methods for the segmentation, otherwise what is point of developing deep learning methods?  <br/> Folder 2024-04-16: similar issues. Please refine with Phtoshop or similar software tools. Thank you <br/> 2024-04-24. It looks that only 2 images have been labelled, and the labels are not binary. Please binarize the mask. <br/> 2024-04-29:  Please try to improve the labelling with Photoshop. I know these images are tough to label, but please try your best. Thank you!|
| Is it necessary to label these very thin roots out? <br/><img width="69" height="79" alt="image" src="https://github.com/user-attachments/assets/ce939803-2b82-4d2f-bc66-85da19b1f1ed" /> | Songshen | Hi Songshen, if it can be identified by a human as a root, it should be labelled. If it's ambiguous, you can ignore it. Thank you! |
| I completed refinement for two images, and they are in the refined 2024 04 29 folder. Please have a look and let me know if any changes need to be made, cheers. | Grace | Thank you Grace for the hard work, the masks look great. I can certainly imagine the amount of time you spent on it. Just one little imperfection at the bottom. There is a long stroke of mask which covers non-root area. Could you erase non-root  region along the bottom? |

### Tutor Feedback for Sprint 6 Review
Well done in your last sprint! Here's your sprint 6 feedback:
- Stakeholder Engagement: HD
- Planning and Organisation: CR
- Execution and Quality: HD
- Reflection and Improvement: D

You've made great progress this sprint, and it's lovely to see how much more organised your repo has become – especially the wiki and the way issues are now mapped. Technically, you’ve done well combining CV models with manual Photoshop steps to build high-quality ground-truth data, achieving near real-time root mask generation and better overall image quality. Despite the blockers, your initiative and teamwork have been really strong, you should all be proud of that.
The Feedback Register is solid. I appreciate how you’ve recorded the client’s input and responded with clear updates. Your use of GitHub Projects is working well, though I’d suggest adding milestones and linking issues to them, as this will make sprint tracking easier (it's not very common to put milestones in wiki's home page for tracking purpose). It would also help to use labels like “training”, “enhancement”, etc., and check for typos in your issue titles – these small things help with clarity, tracking, and handover.

One small reminder: I still can’t find your sprint retrospective in the repo. If it’s there and I’ve missed it, just point me to the right spot. Also, I noticed only five contributors – ideally, everyone should have an issue assigned by now. If you can, please also add a short section listing each member’s name and GitHub username (since usernames aren’t always obvious).
