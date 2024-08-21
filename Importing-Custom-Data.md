## Overview
We have developed custom MATLAB classes for handling the physiological data used for SDO Analysis. As these classes have built-in expectations on data structure and handling, their use is recommended. 

While there is limited pre-processing capability within the _XtDataCell_ and _PpDataCell_ data classes, as a general principle, data should be be pre-processed (e.g., filtered, mean-leveled, etc) prior to import. Similarly, data must be conformed for the expectations of these data classes. 

### Data Structure
1. The order and number of data channels (for both point process and time series data) must not change over multiple trials. 

2. The sample frequency of data (within the same type) must not change over trials. 

3. Trial time should start at t=0 
     - (or at the very least, all types of data within the same trial should have the same initial time point). 



## Importing Time Series Data into _XtDataCell_

### 1. Generate an empty _xtDataHolder_
 
This is an intermediate structure which can be used to structure user time series data. (e.g., EMG, force, traces)

Determine how many trials and how many channels your data possesses, then call the constructor. 

`xtData = SAT.xtDataHolder_new(N_TRIALS, N_XT_CHANNELS)`

Alternatively, call from the DataCell Package:

`xtData = dataCell.constructors.getXtDataHolder(N_TRIALS, N_XT_CHANNELS)`



## Importing Point Process (Spike) Data in _PpDataCell_

### 1. Generate an empty _ppDataHolder_

This is an intermediate structure which can be used to structure user point process data. (e.g., spikes, random events)

Determine how many trials and how many channels your data possesses, then call the constructor. Note that the number of trials must be the same as the xtData which it is being compared against (even if there is no co-recorded spike data from trials). The number of channels should be the number of point-processes to use. 
     - Note: Each spiking unit should be on its own channel. If you record multiple types of neurons on a single spiking channel, it is best to break up each type of unit into its own channel. The total number of channels here is thus the total unique neurons to use. 

`ppData = SAT.ppDataHolder_new(N_TRIALS, N_XT_CHANNELS)`

Alternatively, using the DataCell package: 

`ppData = dataCell.constructors.getPpDataHolder(N_TRIALS, N_XT_CHANNELS)`