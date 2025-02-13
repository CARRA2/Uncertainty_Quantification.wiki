# **First Working Week from 10-13 February 2025.**
**Machine learning for CARRA-2 Uncertainty Quantification**
**Meeting Location: MC05, DMI (Sankt Kjelds Pl. 11, 2100 Copenhagen)**

**Monday:**

9:00 - 10:30   Overview and plan of the Uncertainty Quantification using Machine Learning/ Deep learning Diffusion Model (DM) approach. (common discussion and a presentation by Swapan Mallick)

10:30 - 11:00 Coffee break

11:00 - 12:00 Discussion on below topics
Data structure, formats and storage, 
GitHub Repository
ECMWF GPU

12:00 - 13:00 Lunch

13:00 - 17:00 
Update GitHub repository (PR) with multiple python code to pre-process data and  compute probabilistic uncertainty.  Spatial Distribution of Ensemble Standard deviation (SPREAD), and Ensemble mean.

**Tuesday:**


9.00-9:30: Updated git repository
9:30 - 10:30: 
1. Discussion on utilization of ECMWF Anemoi or similar framework for machine learning (if any experts about the Anemoi system). 

Notes: 

a. Anemoi is restricted for graph models, at the moment it is under development as mentioned by Jelena.
b. Simon Kamuk Christiansen from DMI provided a link to two Python scripts that outline the methodology for converting netCDF files to Zarr format. These scripts were utilized for the neural-LAM data loader, which loads data from Zarr into PyTorch tensors using the xarray Python package. The data must be properly chunked in the Zarr format to avoid the need for rechunking during training. During the training process, we load all individual chunks corresponding to the input and output timesteps for the items in each batch.

c. Additionally, xarray can directly load netCDF files, so you might be able to work with your existing data without any modifications. However, in our situation, we needed to rechunk the data to focus on the specific variables we intended to train on. This meant that each timestep was represented as a single chunk containing all the selected variables and grid points together.
https://github.com/mllam/neural-lam/blob/main/neural_lam/datastore/mdp.py#L69
https://github.com/mllam/neural-lam/blob/main/neural_lam/weather_dataset.py#L479

2. Implementation Diffusion Model codes for CARRA uncertainty quantification (UQ) and test a diffusion training model with few uncertainty data (images) over the CARRA-2 domain. Also discuss the maximum utilization of GPU facilities by optimization of code structure.
3. A discussion ECMWF MARS GPU system and how to use Machine learning  in an optimum way.
4. A Python program is to be developed to facilitate the direct downloading and conversion of ERA5 data to the specified model levels.
Notes: Peris working on this, the script will be update in the git repo.

10:30 - 11:00 Coffee break
11:00 - 12:00 : 
12:00 - 13:00 Lunch
13:00 - 13:30 :  Work continue
13:30- 14:00: Talk with "Ivanov Mikhail from SMHI"

**Notes: **
Misha has presented the downscale work using a convolution neural network entitled "EC-Earth3 downscaling using ML in the European domain". 
Convolution NN needs more data as compared to the Diffusion model.
Diffusion model can work with less data and it creates synthetic data.

14:00 - 17:00 :  Work continue

**Wednesday:**


9:30 - 10:30: Work continue 
# 
10:30 - 11:00 Coffee break
11:00 - 12:00 Work continues with the ML/DM model.
12:00 - 13:00 Lunch
13:00 - 14:00 Work continues with the ML/DM model.
14:00-17:00 Meeting with Harald 

**Thursday:**

9:00 - 10:30  Work continue  ML/DM model
10:30 - 11:00 Coffee break
11:00 - 12:00 Work continues with the ML/DM model.
12:00 - 13:00 Lunch
13:00 - 14:00 Work continues with the ML/DM model.
14:00-16:00 Meeting with ECMWF colleagues 


![Group Picture](https://drive.google.com/file/d/13Lq8p08BiRcAeysfoyt6FOlLUe6AiXZh/view?usp=drive_link)