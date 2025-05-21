Here, we will explore the different parameters underlying SDO Analysis using the provided MATLAB live script (.mlx) file. 

## Open the MATLAB live script ##

### 1. Open MATLAB 2023 or newer.

### 2. Within the MATLAB Editor, open up the _sdoAnalysis_interactive_demo.mlx_ file.
![demo_script-marked](https://github.com/user-attachments/assets/6a7b006c-6194-427b-bdc7-f3bfd9a903a3)

This should open up an interactive live script.

### 3. Load data
![01_data_selection](https://github.com/user-attachments/assets/a1ff346c-b684-45c4-90f9-56ee7013b247)

 Within the first box, click 'load ppData' and 'load xtData'. This will open a interactive explorer. Navigate to the 'demoData' directory at "/.../sdoAnalysis/sat-master/demoData/", loading 'ppData.mat' or 'xtData.mat' respectively. 

Note that the .mlx file will save these links in the future. 

### 4. Adjust Parallel Compute Options

![02_parallel_compute](https://github.com/user-attachments/assets/9f309637-0e53-48db-92d6-604cb91345d3)

If you have the Parallel Computing Toolbox installed and set up on your computer, you may select the Parallel Computing Option. This generates SDOs using the GPU, which improves speed. If you do not have this toolbox, leave this box unchecked.

### 5. **Select SDO Estimation Method**
![03_sdoMethod](https://github.com/user-attachments/assets/c7dfe965-65e4-477f-88f3-fda26d260177)

Here you can select the method used to estimate the SDO. The SDO matrix is often not uniquely defined from the prespike/postspike data, so multiple matrices could theoretically satisfy the constraints on the SDO. Different methods emphasize different features of the matrix. However, we recommend using the 'Exact' (Direct Linear) method for initial analysis, as it is both fast and exact. This is the method which we used in the original paper.  

### 6. Populate xtDataCell and ppDataCell Classes with Data
![04_xtdc_ppdc_populate](https://github.com/user-attachments/assets/c96f1d03-9104-4ae4-865a-77732f52ea16)

(This step is handled by the live-script. If you are writing your own custom analysis scripts, these are the steps you will need to replicate.)

The `ppdc.shuffle` method is merely done for demonstration purposes -- if not performed here, ppdc will be shuffled during computing the SDOs.

If not performed here, the 'xtdc.discretize' method will be performed during the computing of SDOs. We recommend discretizing here, so that the discretized signal can be plotted and evaluated for sufficient granularity and distribution of states prior to SDO analysis. 

### 7. Compute the SDOs
![05_smmCompute](https://github.com/user-attachments/assets/d66d1f9e-8989-4854-b3ff-c25fa4c83ed6)

Generate an empty instance of the 'sdoMultiMat' class. If there are certain parameters to apply to the SDO analysis other than default, set them  (i.e., as properties of the 'sdoMultiMat' class) prior to performing SDO analysis. 

Use the class  method '.compute', as the `smm.compute(xtdc,ppdc)` command, to generate SDOs (including background and shuffled SDOs) within an sdoMultiMat class instance (smm), passing an instance of xtDataCell (xtdc) and ppDataCell (ppdc). There are additional parameters which can be passed to this command, including the SDO-estimation method used. (This includes an option for background-subtraction, which isolates the effect of a spike as the difference between the background-predicted change in probability vs. those observed around spiking events.) If additional parameters are not passed to the compute method, the SDOs will be generated with default parameters.


![05_smmCompute-b](https://github.com/user-attachments/assets/1f0df4ca-c2c3-4bb6-abe9-106ce89abd09)
 
The speed of calculations depends on the SDO method used, the size of the data, the number of shuffles, the number of states, and the use of parallel computing. 
The console will print update notifications as it completes and can be used to estimate total time. 

## 8. Screen for Significant Spike-Signal Relationships
![06_evaluateSignificance](https://github.com/user-attachments/assets/d050b891-a50d-4650-8d68-9a9aace7e835)

The method `.findSigSdos` will populate a structure 'sigStruct' of the _sdoMultiMat_ class. This structure will provide the indices of the _xtDataCell_ and _ppDataCell_ which have significant values on _n_
***
 tests. 

## 9. Plot SDO Relationships
![07_plot](https://github.com/user-attachments/assets/e925178a-b169-4482-a6c6-276407d251b7)

The method `.plot` of the _sdoMultiMat_ class with the indices of the _xtDataCell_ and _ppDataCell_ classes will plot the relationships between spike and signal, as captured by the SDO. These can be used to interpret the correlation between spike and state. 


![07_plot-c](https://github.com/user-attachments/assets/5381e57f-5743-488f-bdd0-8cb79a443656)

This is a plot of the 'un-normalized' SDOs, weighted by the probability of Px0. This is the output of the SDO estimation script. This is the form used for evaluating significance.

![07_plot-b](https://github.com/user-attachments/assets/5211d5fa-94ca-4ea2-9733-02ba933855b6)

This is a plot of the normalized SDOs. These are the SDOs as they are used for prediction. 

![07_plot-z](https://github.com/user-attachments/assets/960db5b8-445f-4288-a04f-e83157ca5ecf)

This is the Spike-Triggered Impulse Response Probability Distribution (STIRPD). This is the distribution of the state, over time, in the interval around spike. The STIRPD can be used to observe any sort of strong time-varying effects in state space and time. 

## 10. Evaluate Best Prediction Model

Next, the prediction error associated with different method matrices (H1-H7). The utility of the SDO can be evaluated by testing the prediction error of best state and state distributions. This can be directly tested using the `.getPredictionError` method of the _sdoMultiMat_ class. 

![08_stats](https://github.com/user-attachments/assets/43f72e2d-76b1-44f9-8832-976969c93a77)

Here, passing in a _xtDataCell_, _ppDataCell_, and indices for the unit and the time series data will generate an instance of the _predictionError_ class. 

_predictionError_ classes contain the statistical data describing the error by different Matrix Methods (H1-H7). Statistical plots associated with these errors can be readily displayed with the `.plot` method of the _predictionError_ class. 

![08_stats-a](https://github.com/user-attachments/assets/4911a9ac-c9ff-4de2-a210-c306761a9602)

This is a plot of the predicted _post-spike_ distribution vs. the observed post-spike state. These samples are sorted by x0 state to elucidate state-dependent trends. Here, the ideal prediction would have a tight grouping of the _predicted_ post-spike probability distribution around the _observed_ post-spike state (red X). It is a quick visual method for establishing fit between different methods, and how the predicted distribution changes by input state. 

![08_stats-b](https://github.com/user-attachments/assets/a3875b7a-43e7-4918-a2d1-eff727708cb2)

This is a plot of the cumulative error between predicted and observed post-spike states, by Matrix Method. 

![08_stats-d](https://github.com/user-attachments/assets/aefe2861-2dc9-4106-a6ef-4d9377107444)

This is a method of evaluating significance differences between the total error associated with predicted/observed post-spike states. Per-spike errors are bootstrapped (default = 1000) to generate confidence intervals of the error. The empirical cumulative distribution function of the bootstrapped errors are used to determine significance. Horizontal error bars correspond to the 95% Confidence Intervals. Different matrix methods (H1-H7) which do not have overlapping confidence intervals are significant at the associated alpha value (default = 0.05). 

Below, is the differential of the empirical cumulative distribution function. This is an alternative visualization. When the empirical distributions are sufficiently smooth, these will generate approximately-Normal distributions oriented along the x-axis. 

![08_stats-c](https://github.com/user-attachments/assets/37d8bab8-17b1-435e-b4df-bcf3f3fef61d)

This is a violin plot of the predictions of post-spike distributions (aggregated on a per-spike basis), by Matrix Method. Here, the mean error corresponds to the center of mass of each violin. If errors are distributed approximately normally, the violins should resemble smooth rhomboids. Bimodality of the violin plots may suggest a state-dependency in prediction. 
