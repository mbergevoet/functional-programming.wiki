# Introduction
On the RDW website I started looking at all the different datasets that are available there. There are lots of them and are updated every day. 
At first I didn't really know what dataset to choose to look at first. I diceded to look at the "Open Data Parkeren: TIJDVAK" first. 

# Open Data Parkeren: TIJDVAK
This dataset had 11 different colomns. They are all either numerical or textual data. The different coloms/variable are:
* AreaManagerId
* RegulationId
* StartDateTimeFrame
* DayTimeFrame
* EndTimeTimeFrame
* ClaimRightPossible
* FareCalculationCode
* MaxDurationRight
* EndDateTimeFrame
* MinParkingInterruption

Most variables aren't that interesting but when I used the datavisualisation option for the dataset that the RDW provedes I could see DayTimeFrame is usesfull. With this variable you can use other variables to see what was the most or longest on what day. In the example below I used it the see on what day the parking time was the longest. 

<img src="https://i.imgur.com/HsZ5E2t.png" alt="drawing" width="800"/>

It turns out it was on Saturdays in december on avarage.

After that I used the StartDateTimeFrame 

# Open Data Parkeren: GPS-COÖRDINATEN PARKEERLOCATIE
I looked what variables were in this dataset and it contained Latitude and Longitude variables. In the Datavisualisation 2 course I had experimented with some datavis tools to visualise locations on a map. I used Kepler.gl to make this quick visualitation of the dencity of car parks around the Netherlands.

<img src="https://i.imgur.com/COk9Nkj.png" alt="drawing" width="400"/>
<img src="https://i.imgur.com/mvWhSMi.png" alt="drawing" width="400"/>

The same kind of maps can be created with the datasets "GEO Carpool" and "GEO Garages" because they also include Latitude and Longitude variables.





