## Sprint 4

## Sprint 5

| Item | Raised by |Feedback recieved |
| ----------- | ---- | ------------- |
| Is this labelling fine? this is made by photoshop <br/> <img width="156" height="214" alt="image" src="https://github.com/user-attachments/assets/c5d2ba02-b4b6-4a25-bd36-15bc0be1da5a" /> | Songshen | Thanks Songshen. It looks like you included too many sands. |
| Just want to verify the acceptance of this <br/> <img width="156" height="214" alt="image" src="https://github.com/user-attachments/assets/74899f57-63e8-4e70-b983-1df389848e5e" /> | Songshen | Looks good. But you need to check by superimposing the mask on the original image. |

## Sprint 6

| Item | Raised by |Feedback recieved |
| ----------- | ---- | ------------- |
| Hi Tao, I encounter a problem when using SegMATE for refining the labelled mask: I ctrl+s to save the mask, but the mask looks all black as shown in the image here. Is there any way I can output it as a binary mask? <br/> <img width="161" height="71" alt="image" src="https://github.com/user-attachments/assets/b9564159-2d3e-4288-9997-08ac171c67a9" /> | Grace | Hi Grace. I just looked into the issue. In some sense it's not really an issue. The mask image has 0/1 values, so the mask looks too dark to be seen. I probably should have changed it to 0/255 for easier visualization. It used to be 0/255 image, but after the update it becomes 0/1 for some reason.  |
| Labelled Dataset #1 | Everyone | Folder 2024-03-28 is well labelled. Great job! But I find one image which was initially in the folder got missing. IMG_7108.JPG, was it moved to other folders? <br/> Only a little imperfection on IMG_7092.JPG. It can be easily fixed with SegMATE. I have uploaded the improved mask to your folder. you don't have to take actions. By the way, the final images used for training are supposed to be "upright", so please rotate them if necessary. <br/> Folder 2024-04-02: the labells are not acceptable. Please use proper tools to redo them. Also remember to save the mask in png format (not jpg). <br/> Folder 2024-04-04: please use Phtoshop or Gimp to refine your labelling. You cannot rely on basic image processing methods for the segmentation, otherwise what is point of developing deep learning methods?  <br/> Folder 2024-04-16: similar issues. Please refine with Phtoshop or similar software tools. Thank you <br/> 2024-04-24. It looks that only 2 images have been labelled, and the labels are not binary. Please binarize the mask. <br/> 2024-04-29:  Please try to improve the labelling with Photoshop. I know these images are tough to label, but please try your best. Thank you!|
| Is it necessary to label these very thin roots out? <br/><img width="69" height="79" alt="image" src="https://github.com/user-attachments/assets/ce939803-2b82-4d2f-bc66-85da19b1f1ed" /> | Songshen | Hi Songshen, if it can be identified by a human as a root, it should be labelled. If it's ambiguous, you can ignore it. Thank you! |
| I completed refinement for two images, and they are in the refined 2024 04 29 folder. Please have a look and let me know if any changes need to be made, cheers. | Grace | Thank you Grace for the hard work, the masks look great. I can certainly imagine the amount of time you spent on it. Just one little imperfection at the bottom. There is a long stroke of mask which covers non-root area. Could you erase non-root  region along the bottom? |


