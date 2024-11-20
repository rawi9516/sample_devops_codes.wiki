Note: complete repo structure in under [automation](https://github.com/rawi9516/sample_devops_codes/tree/main/automation) and 
      sample screen shots at [sample_images](https://github.com/rawi9516/sample_devops_codes/tree/main/sample_images)

## Introduction

        This Demo project is all about Identify outliers of timeseries data

## Prerequisites

        1.  Azure DevOps (dev.azure.com) project
        2.  Microsoft hosted agents or self-hosted agents with python version 3.11

## Project structure
        
        |-- price_data                           -(folder to stroe the data files)
        |--------- LSE                           -(folder contains the data file .csv from LSE)
        |--------- NASDAQ                        -(folder contains the data file .csv from NASDAQ)
        |--------- NSE                           -(folder contains the data file .csv with different test scanerios like wrong.csv file etc)
        |--------- NYSE                          -(folder contains the data file .csv from NYSE)
        |-- script                               -(folder to stroe the script files)
        |--------- data_outliers.py              -(python script with functionality)
        |-- data_outliers_pipeline.yml           -(Azure DevOps YAML pipeline to execute the Python script)
        |-- README.md                            --(Read file instructions to execute these scripts)

 

     