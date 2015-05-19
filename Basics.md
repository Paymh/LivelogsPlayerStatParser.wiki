# Overview

Livelogs Statistic Parser generates an excel output when given one or more logs. It uses web scraping of the inputted log URLs to generate statistics for each log. The aim is to speed up calculations for users who want to display statistics per match / player as graphs or do write-ups regarding a match/s.

# How to Use

Upon opening the program you will be presented with this menu -  
![](http://i.imgur.com/ItJWKsS.png)   
<sub>Subject to change</sub>   
   
Each log must be entered into the top textbox labelled Log URL. Once completed you must enter the appropriate weighting for this log. Weighting is used to calculate the average later on in the output and can be worked out as 1 / amount of logs per map. There should usually be 2 logs per map in Officials or 1 log in Pugs/Lobbies, therefore for Officials a weighting of 0.5 would be used and for Pugs/Lobbies a weighting of 1 used.

Then to finish adding the log press Parse Log and it will get added to the list like below - 
![](http://i.imgur.com/fA1iUzT.png)
<sub>Subject to change</sub>   
   
From here you have the option to Export this log to Excel by using the Export button or continue to add logs using the aforementioned method. Furthermore, by selecting the check box next to a log and clicking Remove Selected it will remove a log from the list, or by clicking Clear History will remove all logs from the list.

# How Averages are Calculated

Weighting plays a big role in calculation of averages, therefore it's crucial you enter the correct weighting when adding logs or the averages will be wrong. Despite this some statistics **do not** use weighting such as the percentages. This is due to Livelogs using more than one log per map, therefore weighting is not used on these values to prevent incorrect averages being calculated.