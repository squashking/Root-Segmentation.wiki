## User Persona: Dr. Rajiv Patel (Agricultural Researcher)
### Scenario 1: Dr. Patel Tests Batch Root Segmentation<br/>
**Context:** Dr. Patel has collected a set of in situ root images from a drought trial and wants to test the segmentation model.<br/>
**Steps:**
* He uploads a folder of root images to the tool. _(User Story #3: Label Root Images)_
* He selects the segmentation model option. _(User Story #4: Train Model)_
* He starts batch processing. 
* The system returns binary masks for each image. 
* He downloads and visually checks the masks for accuracy. _(User Story #8: Flag/improve poor segmentation output)_
* He sends feedback to the team, noting performance differences across soil types.
 
### Scenario 2: Dr. Patel Validates Model Output for Research Reporting
**Context:** Dr. Patel is preparing data for publication and needs to validate that the segmentation results are scientifically sound.<br/>
**Steps:**
* He selects a subset of segmented images from the tool.
* He overlays original images with the segmented binary masks. _(User Story #7: Compare dataset segmentation results)_
* He adjusts threshold or post-processing settings if needed. _(User Story #6: Tweak model parameters)_
* He exports a report showing model confidence and parameters used. _(User Story #7: Compare dataset segmentation results)_
* He includes this data in a figure for his upcoming journal article.

## User Persona: Maria Lopez (Plant Breeder)
### Scenario 1: Maria Uses Segmentation Results in Trait Selection
**Context:** Maria is reviewing candidate cultivars for drought resistance and wants to use root traits as part of her decision process.<br/>
**Steps:**
* She opens the interface and selects the trial dataset. _(User Story #3: Label Root Images)_
* She selects a segmented batch. 
* She reviews root length and spread metrics extracted from the masks. _(User Story #5: Test model on batch image)_
* She compares these traits across multiple lines. _(User Story #7: Compare dataset segmentation results)_
* She marks high-performing lines and exports a summary for the breeding team.
 
### Scenario 2: Maria Submits New Images for Automated Segmentation
**Context:** Maria receives new in situ root images from a field trial and wants to evaluate them quickly.<br/>
**Steps:**
* She logs in and drags her images into the upload area. _(User Story #3: Label Root Images)_
* She selects the “Recommended model” option. _(User Story #4: Train Model)_
* The system begins segmentation. 
* She checks the results when they are ready. 
* She opens the visual output and notes that the segmentation clearly highlights fine roots. _(User Story #8: Flag/improve poor segmentation output)_

## User Persona: Dr. Hannah Kim (ANU PHD Plant Scientist)
### Scenario 1: Dr. Kim Integrates the Segmentation Tool findings into a Research Document
**Context:** Dr. Kim is running a high-throughput experiment on root growth under drought stress.<br/>
**Steps:**
* She installs the codebase locally on her lab computer. _(User Story #1: Set up segmentation tool locally)_
* She runs a test image through the segmentation model. _(User Story #5: Run model on a single image)_
* She adjusts input image resolution and retries segmentation. _(User Story #6: Tweak model parameters)_
* She documents findings and updates documentation. _(User Story #9: Compare tools)_
 
### Scenario 2: Dr. Kim compares in situ root segmentation models using the Tool
**Context:** Dr. Kim is teaching how to use machine learning tools in plant phenotyping.<br/>
**Steps:**
* She gets a sample dataset. 
* She uploads their images and runs a segmentation. _(User Story #5: Test model on batch image)_
* She visually inspect and annotate segmentation errors. (User Story #8: Flag/improve poor segmentation output)
* She compares results from different models (RPT vs. JJWD). _(User Story #9: Compare tools)_
