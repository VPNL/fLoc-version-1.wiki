# fLoc
Functional localizer experiment developed by the [Stanford Vision & Perception Neuroscience Lab](vpnl.stanford.edu) to define category-selective cortical regions.

## Design

### Overview
This package contains stimuli and presentation code for a functional localizer experiment that can be used to define category-selective cortical regions that respond preferentially to faces (e.g., [fusiform face area](http://www.ncbi.nlm.nih.gov/pubmed/9151747)), places (e.g., [parahippocampal place area](http://www.ncbi.nlm.nih.gov/pubmed/9560155)), bodies (e.g., [extrastriate body area](http://www.ncbi.nlm.nih.gov/pubmed/11577239)), and characters (e.g., [visual word form area](http://www.ncbi.nlm.nih.gov/pubmed/10648437)). We recommend collecting at least 2-3 runs of localizer data per subject to have sufficient power to define these and other regions of interest.

### Specifics
The localizer uses a miniblock design in which eight stimuli of the same category are presented in each **4 second trial** (500 ms/image). For each **5 minute run**, a novel stimulus sequence is generated that counterbalances the ordering of five stimulus domains (characters, bodies, faces, places, and objects) and a blank baseline condition. For each stimulus domain, there are two associated image categories that are presented in alternation over the course of a run but never intermixed within a trial:
* **Characters**
    * Word - pronounceable English pseudowords
    * Number - uncommon whole numbers
* **Bodies**
    * Body - whole bodies with cropped heads
    * Limb - isolated arms, legs, hands, and feet
* **Faces**
    * Adult - portraits of adults
    * Child - portraits of children
* **Places**
    * Corridor - indoor views of hallways
    * House - outdoor views of buildings
* **Objects**
    * Car - motor vehicles with four wheels
    * Instrument - musical string instruments

### Task
The experimenter selects which behavioral task the subject is to perform while executing the experiment. Three options are available:
* **1-back** - detect back-to-back image repetition
* **2-back** - detect image repetition with an intervening stimulus
* **Oddball** - detect replacement of a stimulus with scrambled image

The frequency of task probes (i.e., trials containing an image repetition or oddball) is equated across stimulus categories with no more than one such event per trial. By default subjects are allowed 1 second to respond to a task probe, and responses outside of this time window are counted as false alarms. Behavioral data displayed at the end of each run thus summarize the **hit rate** (percentage of task probes detected within the time limit) and the **false alarm count** (number of responses outside of task-relevant time windows) for the preceding run.

***

## Stimuli

### Downloads
The entire stimulus set included in the localizer package is available for download in various formats:  
[JPG](http://vpnl.stanford.edu/fLoc/fLoc_stimuli.zip) | [PowerPoint](http://vpnl.stanford.edu/fLoc/fLoc_ppt.zip)

### Example Images
* Characters  
<img src="http://vpnl.stanford.edu/fLoc/images/word-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/word-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/word-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/word-4.jpg" width="100">  
<img src="http://vpnl.stanford.edu/fLoc/images/number-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/number-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/number-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/number-4.jpg" width="100">
* Bodies  
<img src="http://vpnl.stanford.edu/fLoc/images/body-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/body-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/body-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/body-4.jpg" width="100">  
<img src="http://vpnl.stanford.edu/fLoc/images/limb-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/limb-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/limb-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/limb-4.jpg" width="100">
* Faces  
<img src="http://vpnl.stanford.edu/fLoc/images/adult-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/adult-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/adult-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/adult-4.jpg" width="100">  
<img src="http://vpnl.stanford.edu/fLoc/images/child-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/child-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/child-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/child-4.jpg" width="100">
* Places  
<img src="http://vpnl.stanford.edu/fLoc/images/corridor-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/corridor-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/corridor-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/corridor-4.jpg" width="100">  
<img src="http://vpnl.stanford.edu/fLoc/images/house-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/house-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/house-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/house-4.jpg" width="100">
* Objects  
<img src="http://vpnl.stanford.edu/fLoc/images/car-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/car-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/car-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/car-4.jpg" width="100">  
<img src="http://vpnl.stanford.edu/fLoc/images/instrument-1.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/instrument-2.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/instrument-3.jpg" width="100">
<img src="http://vpnl.stanford.edu/fLoc/images/instrument-4.jpg" width="100">

***

## Instructions

### Software
The code included in this package is written in [MATLAB](http://www.mathworks.com/products/matlab/) and calls [Psychtoolbox-3](http://psychtoolbox.org/) functions. 

### Setup
1. Navigate to the functions directory (**~/fLoc/functions/**)
2. Modify response collection functions for button box and keyboard:
    * **getBoxNumber.m** - Change value of buttonBoxID to the "Product ID number" of local scanner button box (line 9)
    * **getKeyboardNumber.m** - Change value of keyboardID to the "Product ID number" of native laptop keyboard (line 9)
3. Add Psychtoolbox to MATLAB path

### Execution
1. Navigate to base experiment directory in MATLAB (~/fLoc/)
2. Execute runme.m wrapper function:
    * Enter **runme** to execute 3 runs sequentially (default - entire stimulus set is used without recycling images)
    * Enter **runme(N)** to execute N runs sequentially (stimuli recycled after 3 runs)
    * If experiment is interrupted, enter **runme(N,startRun)** to continue execution of pre-generated sequence of runs from startRun to N
3. Enter subject initials when prompted
4. Select behavioral task:
    * Enter **1** for 1-back image repetition detection task
    * Enter **2** for 2-back image repetition detection task
    * Enter **3** for oddball task (detect scrambled image)
5. Select triggering method
    * Enter **0** if not attempting to trigger scanner (e.g., while debugging)
    * Enter **1** to automatically trigger scanner at onset of experiment
6. Wait for task instructions screen to display
7. Press **g** to start experiment (and trigger scanner if option is selected)
8. Wait for behavioral performance to display after each run
9. Press **g** to continue experiment and start execution of next run

### Debugging
1. Press **[Command + period]** to halt experiment
2. Enter **sca** to return to MATLAB command line
3. Please report bugs on [GitHub](https://github.com/astigliani/fLoc.git)

***

## Analysis

### Data Structures
Session information, behavioral data, and presentation parameters are saved as MAT files:
* Session information and behavioral data files are written for each run and saved in the data directory (**~/fLoc/data/**)
* Script and parameter files are written for each stimulus sequence and stored in the scripts directory (**~/fLoc/scripts/**)
Parameter files (**.par**) contain information used to generate the design matrix for a General Linear Model (GLM):
    1. Trial onset time (from end of countdown in seconds)
    2. Condition number (baseline = 0)
    3. Condition name
    4. Condition plotting color (RGB values from 0 to 1)

### General Linear Model
After acquiring and preprocessing functional data, a General Linear Model (GLM) is fit to the time course of each voxel to estimate Beta values of response amplitude to each stimulus category (e.g., [Worsley et al., 2002](http://www.ncbi.nlm.nih.gov/pubmed/11771969)). For preprocessing we recommend performing motion correction, detrending, and transforming time series data to percent signal change without spatial smoothing.

### Regions of Interest
Category-selective regions are defined by statistically contrasting _Beta_ values of categories belonging to a given stimulus domain vs. all other categories in each voxel and thresholding resulting maps (e.g., _t_-value > 4):
* _**Character-selective regions**_ (blacks)  
    * [word number] > [body limb child adult corridor house car instrument]
    * selective voxels typically clustered around the inferior occipital sulcus (_IOS_) and along the occipitotemporal sulcus (_OTS_)
* _**Body part-selective regions**_ (blues)  
    * [body limb] > [word number child adult corridor house car instrument]
    * selective voxels typically clustered around the lateral occipital sulcus (_LOS_), inferior temporal gyrus (_ITG_), and occipitotemporal sulcus (_OTS_)
* _**Face-selective regions**_ (reds)  
    * [child adult] > [word number body limb corridor house car instrument]
    * selective voxels typically clustered around the inferior occipital gyrus (_IOG_), posterior fusiform gyrus (_Fus_), and mid-fusiform sulcus (_MFS_)
* _**Place-selective regions**_ (greens)  
    * [corridor house] > [word number body limb child adult car instrument]
    * selective voxels typically clustered around the transverse occipital sulcus (_TOS_) and collateral sulcus (_CoS_)
* _**Object-selective regions**_  
    * [car instrument] > [word number body limb child adult corridor house]
    * selective voxels are not typically clustered in occipitotemporal cortex when contrasted against characters, bodies, faces, and places
    * object-selective regions in lateral occipital cortex can be defined in a separate experiment (contrasting objects > scrambled images)

Category-selective regions defined in three anatomical sections of occipitotemporal cortex (see Stigliani et al., 2015; Fig. 3A) are shown below on the inflated cortical surface of a representative subject with anatomical labels overlaid on significant sulci and gyri (see reference to labels above):
* _**Lateral Occipitotemporal Cortex**_ (left hemisphere)  
<img src="http://vpnl.stanford.edu/fLoc/images/LOTC_ROIs.png" width="300">
* _**Posterior Ventral Temporal Cortex**_  
<img src="http://vpnl.stanford.edu/fLoc/images/pVTC_ROIs.png" width="200">
* _**Mid Ventral Temporal Cortex**_  
<img src="http://vpnl.stanford.edu/fLoc/images/mVTC_ROIs.png" width="200">

***

## Citation

### Article
Stigliani, A., Weiner, K. S., & Grill-Spector, K. (2015). Temporal processing capacity in high-level visual cortex is domain specific. _Journal of Neuroscience_, in press.
[HTML](vpnl.stanford.edu/fLoc) | [PDF](vpnl.stanford.edu/fLoc)

### Contact
Anthony Stigliani: astiglia [at] stanford [dot] edu  
Kalanit Grill-Spector: kalanit [at] stanford [dot] edu  

### Please Cite Us!
If you would like to acknowledge using our localizer or stimulus set, you might include a sentence like one of the following:

> "We defined regions of interest using the fLoc functional localizer (Stigliani et al., 2015)..."

> "We used stimuli included in the fLoc functional localizer package (Stigliani et al., 2015)..."