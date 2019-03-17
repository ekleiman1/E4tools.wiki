## Changes added in latest updates

### March 17, 2019
The E4.Extras files, which require data from EDA part 1 now give an error, but do not crash when there is no EDA file for a given participant (e.g., because they were skipped during part 1). 

### March 4, 2019
* Timestamp is now in milliseconds. 
* First step in creating pipeline for raw acc data (one file per participant with X, Y, Z + timestamp + column for participant ID).
* Add separate columns for (1) filtered with high/low pass and (2) filtered with high/low pass + butterworth 

## Changes coming
### Accelerometer
* Adding “g” to raw acc data
* Indicator of “likely bad” acc data (e.g., from when the band isn’t being worn), based off of EDA data (and maybe temperature)
* Matching acc data around button presses (like we have now for EDA)

### Temperature
* Pipeline for raw temp data (one file per participant + timestamp + column for participant ID) 

### BVP/HR
* Pipeline for BVP and HR data

### Data Management 
* Output to CSV files as well as RDS
* Merge streams into one file (going to make some v large files!)
