## General Description

### Pipeline architecture

The general setup looks as following:

![](https://cloud.githubusercontent.com/assets/591680/2653073/5c5b9902-bfbc-11e3-9f7f-e6fbb5ff8ccb.png)

Images are acquired on the K2 summit and then stored on one of the SSD-raid systems in the K2 computer. The drift-correction runs on a dedicated Linux workstation termed 'drift-corrector'. The on-the-fly processing will be setup such that adding a new raw stack to a particular folder on the SSD-raids triggers the motion-correction. Once a stack is corrected the drift-correction GUI stored the aligned average and the aligned stack on the network attached storage server called cina-qnap01. Storing the aligned stacks is optional. 

### Proposed Workflow

Some points to keep in mind before starting:

* You have to make sure that the drift-correction worked fine during session (see below). Revisiting motion-correction later during the processing is painful and slow. 
* Only keep good images. It's not worth to keep bad data.
* Only store the aligned stacks if your processing features "movie-mode" processing, otherwise disable the storing aligned stacks.
* Storing of raw data should only be done in case your project involves "movie-mode" algorithmic development, e.g. movie-mode unbending for 2D crystals.

### Detailed description of the automated workflow

1. After the correction of a newly added stack is triggered, the raw stack is copied to the drift-corrector over a 10GbE connection to an exceptional fast caching-disk (SSD in PCIE). The raw stack on the SSD of the K2 computer is not touched at all.
2. The drift-corrector does some data format conversion steps to ensure that the later alignment program understand the input data.
3. _Super-resolution only:_ Input images are binned (done by Fourier-cropping)
4. GPU-accelerated drift correction of the stack
5. Uploading of the aligned average and the aligned stack to cina-qnap01
6. Generation of diagnostic charts used for quality evaluation.


## Automation Setup

### Proposed project structure 

### Starting the automation
1. Open a terminal and type `MC_automator`
2. Select input directory for the automation
3. Select output directory storing the aligned averages
4. Select directory storing the aligned averages

5. Modify processing parameters as described below
6. Select input type.
7. Launch the automation process

## Drift-correction GUI

![](https://cloud.githubusercontent.com/assets/591680/2653428/59a80cbc-bfc2-11e3-9f74-4750d459e7fc.png)

**1. Input (storing the raw stacks) and output folder (storing the averages)**

Text block showing the input and output directory selected while opening the GUI

**2. Automation control buttons**

Buttons used to start and stop the periodic checking of the input folder

**3. Processing parameter section**
* Starting frame number
* Ending frame number
* Offset
* BFactor
* Input Type

**4. Export and caching location configuration**

* Export location
* Store stack option
* Caching location

**5. Troubleshoot button**

In some rear cases it can be that the automation blocks. Clicking on this button helps in most cases. Before using this option make sure that the automation really stuck and that you are not just waiting for an extremely large image. If troubleshooting did not fix the automation stopping and relaunching the process (button 2) might help. Worst case you have to reopen the GUI

**6. Image overview**

List of all images in your current project. The diagnostic images on the right are always shown for the selected image

**7. Reprocess image button**

In case you want to reprocess an image with changed parameters click on this button. Note that you have to reset the processing parameters after reprocessing, as only one set of parameters can be active for the entire project.

**8. Drift profile**



**9. Operate image buttons**

* Open image
* Delete image

**10. Raw Fourier transform**

**11. Corrected Fourier transform**

**12. Motion-corrected average (massively binned)**

**13. Rotational averaged Power-spectrum (green line from initial data, blue line from corrected data)**

## Tipps and Tricks

### Analysing the Drift-profile

![](https://cloud.githubusercontent.com/assets/591680/2653213/a5c00cca-bfbe-11e3-89e9-b3ab8be47bcd.png)

## Data Storage (optional)