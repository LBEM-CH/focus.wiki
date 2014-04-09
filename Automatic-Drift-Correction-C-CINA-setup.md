## General Description

### Pipeline architecture

The general setup looks as following:

![](https://cloud.githubusercontent.com/assets/591680/2653073/5c5b9902-bfbc-11e3-9f7f-e6fbb5ff8ccb.png)

Images are acquired on the K2 summit and then stored on one of the SSD-raid systems in the K2 computer. The drift-correction runs on a dedicated Linux workstation termed 'drift-corrector'. The on-the-fly processing will be setup such that adding a new raw stack to a particular folder on the SSD-raids triggers the motion-correction. Once a stack is corrected the drift-correction GUI stored the aligned average and the aligned stack on the network attached storage server called cina-qnap01. Storing the aligned stacks is optional. 

## Automation Setup


## Drift-correction GUI

![](https://cloud.githubusercontent.com/assets/591680/2653170/f1a8dbae-bfbd-11e3-8243-b26a566edf87.png)

## Tipps and Tricks

### Analysing the Drift-profile

![](https://cloud.githubusercontent.com/assets/591680/2653213/a5c00cca-bfbe-11e3-89e9-b3ab8be47bcd.png)

## Data Storage (optional)