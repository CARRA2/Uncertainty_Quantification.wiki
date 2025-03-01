# 1st Working Week on AI/ML Uncertainty Estimation: 10-13 February 2025.

- When: 10-13 February 2025
- Location: [Sankt Kjelds Pl. 11, 2100 Copenhagen ](https://maps.app.goo.gl/uyVCNjAGRzJjnrJWA)
- Markdown format 
- Meet link https://smhi-se.zoom.us/j/65787073048?pwd=DfQdaV1tg6LFLIhe48yPp4q3AKpbKF.1

## Participants
| Name                     | Institute        | Arrival     | Departure    | Online | Hotel                             | Notes |
|--                        |--                |--           |--            |--      |--                                 |--     |
| Xiaohua Yang             | DMI              | Mon         | Thu        | onsite | -                                 |       |
| Swapan Mallick           | SMHI             | Mon         | Thu        | onsite | -                                 |       |
| Per Dahlgren             | MET Norway       | Mon         | Thu        | onsite | -                                 |       |
| Jelena Bojarova           | SMHI             | Mon         | Thu        | onsite | -                                 |       |
| Kasper Tølløse           | DMI              | Mon         | Thu        | onsite | -                                 |       |
| Harald Schyberg          | MET Norway       | --         | --        | online | -                                 |       |
| Eivind Stoylen           | MET Norway       | --         | --        | online | -                                 |       |

## Agenda/topics
* Machine learning for CARRA-2 Uncertainty Quantification


### Monday

* 9:00 - 9:30 Welcome participants
* 9:30 - 10:30 Overview and plan of the Uncertainty Quantification using Machine Learning/ Deep learning Diffusion Model (DM) approach. (common discussion and a presentation by  Swapan Mallick [(link)](https://docs.google.com/presentation/d/1cQOhF0ZAQHWvaMwhv4Kz4pCUkV2E2oUZjhE7EMZ-9rw/edit?usp=sharing)
### Notes
 * A prototype has been developed to create an ML/DL-based tool for calculating uncertainty quantification between the ERA5 ensemble dataset and the CARRA2 ensemble dataset. Access and use of GPU platform and need for ML training/support. Access of common data storage for pre-processed data. Data fetching for training from MARS for ERA5-EPS and ECFS for CARRA2 ensembles. Data fetching from MARS with ERA5 EPS and with CARRA2 data (for production). Allocatable staff resources and need for training, GPU profiling and for optimization. Delivery time requirement.

* 10:30 - 11:00 Coffee break
* 11:00 - 12:00 Discussion on below topics Data structure, formats and storage, GitHub Repository ECMWF GPU
* 12:00 - 13:00 Lunch Break
* 13:00 - 17:00 Update GitHub repository (PR) with multiple python code to pre-process data and compute probabilistic uncertainty. Spatial Distribution of Ensemble Standard deviation (SPREAD), and Ensemble mean.
*

### Tuesday 
* 9.00-9:30: Updated git repository
* 9:30 - 10:30: Discussion on utilization of ECMWF Anemoi or similar framework for machine learning (if any experts about the Anemoi system).

### Notes

* Anemoi is restricted for graph models, at the moment it is under development as mentioned by Jelena.

* Simon Kamuk Christiansen from DMI provided a link to two Python scripts that outline the methodology for converting netCDF files to Zarr format. These scripts were utilized for the neural-LAM data loader, which loads data from Zarr into PyTorch tensors using the xarray Python package. The data must be properly chunked in the Zarr format to avoid the need for rechunking during training. During the training process, we load all individual chunks corresponding to the input and output timesteps for the items in each batch.

* Additionally, xarray can directly load netCDF files, so you might be able to work with your existing data without any modifications. However, in our situation, we needed to rechunk the data to focus on the specific variables we intended to train on. This meant that each timestep was represented as a single chunk containing all the selected variables and grid points together.


* 10:30 - 11:00 Coffee break
* 11:00 - 12:00 Work continue 
* 12:00 - 13:00 Lunch Break
* 13:00 - 13:30 : Work continue 
* 13:30- 14:00: Talk with "Ivanov Mikhail from SMHI"  [(link)](https://drive.google.com/file/d/1b9x_qNevxuh4GptX24GRjafpnzx7o0PD/view?usp=drive_link)

### Notes
* Misha has presented the downscale work using a convolution neural network entitled "EC-Earth3 downscaling using ML in the European domain". 
* Convolution NN needs more data as compared to the Diffusion model. 
* Diffusion model can work with less data and it creates synthetic data.


* 14:00 - 17:00 : Work continue

### Wednesday
* 9:30 - 10:30: Work continue
* 10:30 - 11:00 Coffee Break 
* 11:00 - 12:00 Work continues with the ML/DM model.
* 12:00 - 13:00 Lunch Break
* 13:00 - 14:00 Work continues with the ML/DM model. 
* 14:00-17:00 Meeting with Harald

### Thursday 
* 9:00 - 10:30 Work continue ML/DM model 
* 10:30 - 11:00 Coffee break 
* 11:00 - 12:00 Work continues with the ML/DM model. 
* 12:00 - 13:00 Lunch 
* 13:00 - 14:00 Work continues with the ML/DM model. 
* 14:00-16:00 Meeting with ECMWF colleagues (Andras Horanyi)




## Links
* Details : https://docs.google.com/presentation/d/163HbwC2Do-0_jxM4Ff5qZ_D9ZvXbljPQumX77mwvHhA/edit?usp=sharing



## INFORMATION


## Pictures

*[Group Picture1](https://drive.google.com/file/d/1AdbPQsph63b-gWyjdX1T9zVFDKG3EqY2/view?usp=sharing)
*[Group Picture2](https://drive.google.com/file/d/13Lq8p08BiRcAeysfoyt6FOlLUe6AiXZh/view?usp=sharing)
*[BB](https://drive.google.com/file/d/1OgEb3p7Ef84ff5ksGBceb2fbCtQdl9Va/view?usp=sharing)

