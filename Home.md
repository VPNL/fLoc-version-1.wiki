# fLoc
Functional localizer experiment for defining category-selective cortical regions developed by the [Stanford Vision & Perception Neuroscience Lab](vpnl.stanford.edu).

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
    * Enter **1** to automatically trigger scanner at onset of experiment
    * Enter **0** to manually trigger scanner or if debugging
6. Wait for task instructions screen to display
7. Press **g** to start experiment (and trigger scanner if applicable)
8. Wait for behavioral performance to display after each run
9. Press **g** to continue experiment and start execution of next run

### Debugging
1. Press **[Command + period]** to halt experiment
2. Enter **sca** to return to MATLAB command line
3. Please report bugs on GitHub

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
Category-selective regions are defined by statistically contrasting Beta values of categories belonging to a given stimulus domain vs. all other categories and thresholding resulting maps (e.g., _t_-value > 4):
* Character-selective regions (black)  
    * [word number] > [body limb child adult corridor house car instrument]
    * selective voxels typically clustered around the inferior occipital sulcus (_IOS_) and along the occipitotemporal sulcus (_OTS_)
* Body part-selective regions (blue)  
    * [body limb] > [word number child adult corridor house car instrument]
    * selective voxels typically clustered around the lateral occipital sulcus (_LOS_), inferior temporal gyrus (_ITG_), and occipitotemporal sulcus (_OTS_)
* Face-selective regions (red)  
    * [child adult] > [word number body limb corridor house car instrument]
    * selective voxels typically clustered around the inferior occipital gyrus (_IOG_), posterior fusiform gyrus (_Fus_), and mid-fusiform sulcus (_MFS_)
* Place-selective regions (green)  
    * [corridor house] > [word number body limb child adult car instrument]
    * selective voxels typically clustered around the transverse occipital sulcus (_TOS_) and collateral sulcus (_CoS_)
* Object-selective regions  
    * [car instrument] > [word number body limb child adult corridor house]
    * selective voxels are not typically clustered in occipitotemporal cortex when contrasted against characters, bodies, faces, and places
    * object-selective regions in lateral occipital cortex can be defined in a separate experiment (contrasting objects > scrambled images)

Category-selective regions defined in three anatomical sections of occipitotemporal cortex (see Stigliani et al., 2015; Fig. 3A) are shown below on the inflated cortical surface of a representative subject:
* _**Lateral Occipitotemporal Cortex**_  
<img src="http://vpnl.stanford.edu/fLoc/images/LOTC_ROIs.png" width="300">
* _**Posterior Ventral Temporal Cortex**_  
<img src="http://vpnl.stanford.edu/fLoc/images/pVTC_ROIs.png" width="200">
* _**Mid Ventral Temporal Cortex**_  
<img src="http://vpnl.stanford.edu/fLoc/images/mVTC_ROIs.png" width="200">

***

## Citation

### Article
Stigliani, A., Weiner, K. S., & Grill-Spector, K. (2015). Temporal processing capacity in high-level visual cortex is domain-specific. _Journal of Neuroscience_, in revision.

### Contact
Anthony Stigliani: astiglia [at] stanford [dot] edu  
Kalanit Grill-Spector: kalanit [at] stanford [dot] edu  

### Please Cite Us!
If you would like to acknowledge using our localizer or stimulus set, you might include a sentence similar to one of the following:

> "We defined regions of interest using the fLoc functional localizer (Stigliani et al., 2015)..."

> "We used stimuli included in the fLoc functional localizer (Stigliani et al., 2015)..."