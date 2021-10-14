# LSTM Tutorial for Limited Data Model
## Introduction
This tutorial will walk you through how to set up an LSTM model for your catchment that requires minimal attribute and weather data.  It uses the `hourly_slope_mean_precip_temp` trained model (`./trained_neuralhydrology_models/hourly_slope_mean_precip_temp`).  The files in the trained model folders (`./trained_neuralhydrology_models/*`) **SHOULD NOT BE ALTERED**.  Altering these files may result in unreasonable output.  Data from XXXX-XXXX for over 500 catchments across the continental United States (CONUS) were used to train this LSTM model.  Since only data from CONUS were used to train the model, this LSTM model is most appropriately used for the CONUS region.
There are three basic steps required to set up and run the model for your own catchment:
1. [Retrieve the weather data and create the weather data file](##weather-data-file),
2. [Retrieve the catchment attributes and create the configuration file](##configuration-file), and
3. [Alter the python script, if needed, and run the model](##running-the-model).

## Weather Data File

## Configuration File

## Running the Model

Currently, the results of the model run are not saved with the given script, so you will need to add code if you would like to save your results.