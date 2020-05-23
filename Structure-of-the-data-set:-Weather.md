## Overview
* data set compiled by the National Oceanic and Atmospheric Administration (NOAA)
* daily measurements include a variety of features
  * temperature
  * pressure
  * wind speed
* series of indicators for rainfall and other weather-related events
* based on its extensive range of over 50 years (1949-1999) as well as its full feature set, Bellevue in Nebraska is selected for experimentation

## Characteristics
* the data set consists of 18,159 daily readings
  * 5,698 (31 %) of which are classifed as positive ("rain")
  * the remaining 12,461 (69 %) are negative ("no rain")
* missing values were synthetically generated using an average of the instances before and after the missing one
* class labels are determined based on the binary indicators provided for each daily reading
* using rain as the class label yields the most balanced dataset

## Features: 8 daily weather measurements
* Temperature (Fahrenheit)
* Dew Point (Fahrenheit)
* Sea Level Pressure (Millibar/hPa)
* Visibility (Miles)
* Average Wind Speed (Knots)
* Maximum Sustained Wind Speed (Knots)
* Maximum Temperature (Fahrenheit)
* Minimum Temperature (Fahrenheit)

## Classes
* Rain
* No Rain
