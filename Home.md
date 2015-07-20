# fLoc
Documentation for functional localizer experiment used to define category-selective cortical regions developed by the [Stanford Vision & Perception Neuroscience Lab](vpnl.stanford.edu).

## Instructions

### Software
The code included in this package is written in [MATLAB](http://www.mathworks.com/products/matlab/) and calls [PsychToolbox](http://psychtoolbox.org/) functions. 

### Setup
1. Navigate to the functions directory (**~/fLoc/functions/**)
2. Modify response collection functions for button box and keyboard:
    * **getBoxNumber.m** - Change value of buttonBoxID to the "Product ID number" of local scanner button box (line 9)
    * **getKeyboardNumber.m** - Change value of keyboardID to the "Product ID number" of native laptop keyboard (line 9)
3. Add PsychToolbox to MATLAB path

### Execution
1. Navigate to base experiment directory in MATLAB (~/fLoc/)
2. Execute runme.m wrapper function:
    * Enter **runme** to execute 3 runs sequentially (default)
    * Enter **runme(N)** to execute N runs sequentially
    * If experiment is interrupted, enter **runme(N,startRun)** to continue execution of pregenerated sequence of runs from startRun to N
3. Enter subject initials when prompted
4. Select behavioral task:
    * Enter **1** for 1-back image repetition detection task
    * Enter **2** for 2-back image repetition detection task
    * Enter **3** for oddball task (detect scrambled image)
5. Select triggering method
    * Enter **1** to trigger scanner automatically at onset of experiment
    * Enter **0** and start scanner manually if trigger function is not working properly
6. Wait for task instructions screen to display
7. Press **g** to start experiment (and scanner if triggering is selected)
8. Wait for behavioral performance to display at the end of the run
9. Press **g** to continue the experiment and start execution of the next run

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
Session inforamtion, beahvioral data, and presentation parameters are saved as MAT files:
* Session information and behavioral data files are written for each run and saved in the data directory (**~/fLoc/data/**)
* Script and parameter files are written for each stimulus sequence and stored in the scripts directory (**~/fLoc/scripts/**)
Parameter files (**.par**) contain the information used to generate the design matrix for a General Linear Model (GLM):
    1. Trial onset time (from end of countdown in seconds)
    2. Condition number (baseline = 0)
    3. Condition name
    4. Condition plotting color (RGB values from 0 to 1)

### GLM Contrasts
After running a GLM in each voxel, category-selective regions can be defined by statistically contrasting Beta values of categories belonging to a given stimulus domain vs. all other categories and thresholding resulting maps (e.g., t-value > 4)
* Character-selective regions  
    * [word number] > [body limb child adult corridor house car instrument]
    * selective voxels typically clustered around the inferior occipital sulcus (_IOS_) and along the occipitotemporal sulcus (_OTS_)
* Body part-selective regions  
    * [body limb] > [word number child adult corridor house car instrument]
    * selective voxels typically clustered around the lateral occipital sulcus (_LOS_), inferior temporal gyrus (_ITG_), middle temporal gyrus (_MTG_), and occipitotemporal sulcus (_OTS_)
* Face-selective regions  
    * [child adult] > [word number body limb corridor house car instrument]
    * selective voxels typically clustered in the inferior occipital gyrus (_IOG_), posterior fusiform gyrus (_pFus_), mid-fusiform sulcus (_mFus_), and anterior temporal lobe (_AT_)
* Place-selective regions  
    * [corridor house] > [word number body limb child adult car instrument]
    * selective voxels typically clustered in the transverse occipital sulcus (_TOS_), collateral sulcus (_CoS_), and parieto-occipital sulcus/retrosplenial cortex (_RSC_)
* Object-selective regions  
    * [car instrument] > [word number body limb child adult corridor house]
    * selective voxels are not typically clustered in occipitotemporal cortex when contrasted against characters, bodies, faces, and places
    * object-selective regions in lateral occipital cortex can be defined in a separate experiment (contrasting objects > scrambled images)

***

## Citation

### Article
Stigliani, A., Weiner, K. S., & Grill-Spector, K. (2015). Temporal processing capacity in high-level visual cortex is domain-specific. _Journal of Neuroscience_, in revision.

### Contact
Anthony Stigliani: astiglia [at] stanford [dot] edu  
Kalanit Grill-Spector: kalanit [at] stanford [dot] edu  