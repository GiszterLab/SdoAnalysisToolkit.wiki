Here, we will explore the different parameters underlying SDO Analysis using the provided MATLAB live script (.mlx) file. 

## Open the MATLAB live script ##

### 1. Open MATLAB 2023 or newer.

### 2. **Within the MATLAB Editor, open up the _sdoAnalysis_interactive_demo.mlx_ file. **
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

Here you can select the method used to estimate the SDO. Multiple matrices could theoretically satisfy the constraints on the SDO. Different methods emphasize different features of the matrix. We recommend using the 'Exact' (Linear) method for initial analysis, as it is both fast and exact. 

### 6. Populate xtDataCell and ppDataCell Classes with Data
![04_xtdc_ppdc_populate](https://github.com/user-attachments/assets/c96f1d03-9104-4ae4-865a-77732f52ea16)

(This step is handled by the live-script. If you are writing your own custom analysis scripts, these are the steps you will need to replicate.)

The `ppdc.shuffle` method is merely done for demonstration purposes -- if not performed here, ppdc will be shuffled during computing the SDOs. 

If not performed here, the 'xtdc.discretize' method will be performed during the computing of SDOs. We recommend discretizing here, so that the discretized signal can be plotted and evaluated for sufficient granularity and distribution of states prior to SDO analysis. 

### 7. Compute the SDOs
![05_smmCompute](https://github.com/user-attachments/assets/d66d1f9e-8989-4854-b3ff-c25fa4c83ed6)

Generate an empty instance of the 'sdoMultiMat' class. If there are certain parameters to apply to the SDO analysis other than default, set them prior to performing SDO analysis. 

Use the `smm.compute(xtdc,ppdc)` command to generate SDOs within an sdoMultiMat class instance (smm), passing an instance of xtDataCell (xtdc) and ppDataCell (ppdc). There are many parameters which can be passed to this command, including the method used. If not passed, the SDOs will be generated with default parameters.


![05_smmCompute-b](https://github.com/user-attachments/assets/1f0df4ca-c2c3-4bb6-abe9-106ce89abd09)
 
The speed of calculations depends on the SDO method used, the size of the data, the number of shuffles, the and the use of parallel computing. 
The console will print update notifications as it completes.  

## 8. Screen for Significant Spike-Signal Relationships
![06_evaluateSignificance](https://github.com/user-attachments/assets/d050b891-a50d-4650-8d68-9a9aace7e835)

