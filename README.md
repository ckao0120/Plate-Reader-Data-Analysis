# Plate Reader Data Analysis Tool
## Introduction
The purpose of this Plate Reader Data Analysis Tool is to analyse the plate reader data I got in my research projects. For those unfamiliar with a plate reader, a plate reader is a laboratory instrument that is used to measure chemical or biological reactions and analytes by detecting the light signal produced by the samples in the plate. It is used with a microplate, which contains multiple wells that can be filled with samples, such as reaction mixtures, cell cultures, etc. 

For my experiments, I used 96-well plates, which as the name suggests, is a microplate with 96 wells. This means that I get 96 data points per cycle of measurement, and if I'm measuring change in reactions, properties, or analytes over time, I get hundreds of data points per experiment, which can take a very long time to analyse manually using Excel. Therefore, I've developed a script for automating the analysis of the data I obtained from the plate reader.

<img width="219" height="158" alt="96-well-plate" src="https://github.com/user-attachments/assets/466ca511-392f-4853-bb72-c4fd73babbb4" />

*A simple visualisation of a 96-well plate*

The script was written in Python (Python 3.14.2) and uses basic scientific libraries, including pandas and plotly. This Data Analysis Tool was written based on how I designed my experiments, including the microplate layout and the relevant controls.

## Features
This Data Analysis Tool does the following:
* Take data file (CSV) as a command line argument
* Normalise the data of the samples using relevant controls
* Calculate the average and standard deviation of the samples
* Show the normalised data to allow a quick scan of the data
* Generate an interactive plot for data visualisation

### Example output
<img width="700" height="500" alt="Analysed_data_full" src="https://github.com/user-attachments/assets/ad74f4e0-cdb6-4ccd-a233-e8b98d6a7a2d" />

## Usage
The program can be run on the command line using the program file name as the first command line argument and the CSV file containing the data as the second command line argument. For example,

<img width="428" height="17" alt="Command-line-Arguments" src="https://github.com/user-attachments/assets/d315efe0-a306-4779-870b-4fd89e9640f8" />

### Notes on the data
After the run has finished on the plate reader, the data can be exported as a CSV file using the software associated with the plate reader (name redacted for confidentiality). The software exports the data in a certain format, so this Plate Reader Data Analysis Tool works as long as the data follows the following format:

<img width="683" height="356" alt="Data-file-format" src="https://github.com/user-attachments/assets/dfc2cc0e-ab48-4df7-8861-0137934e64c6" />

*(Data values are made up for demonstration)*

Content and Group are needed for the plate reader software, but the information is irrelevant to this Plate Reader Data Analysis Tool. This Tool uses Well ID to identify the samples. Additionally, the plate reader software also exports Blank corrected data, but this Data Analysis Tool only looks at Raw Data.

Note: This Tool currently only works with data obtained using a 96-well plate.
