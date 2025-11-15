Key Metrics or KPI(Key Performance Indicator)
1. RevPar (Revenue Per Available Room)
RevPar = Total Revenue / Total Rooms Available to Sell
2. ADR (Average Daily Rate)
ADR = Total Rooms Revenue / Number of Rooms sold
3. Occupancy % 
Total Rooms Occupied / Total Rooms Available
4. SRN (Sellable Room Nights)
5. DSRN (Daily Sellable Room Nights)
6. Realization = URN / BRN
URN (Utilized Room Nights)
BRN (Booked Room Nights)
BRN = URN + NoSaw + Cancallation
Weekends is Friday and Saturday
and WeekDays is Sunday to Thursday

Power BI Steps:
1. Load all the files in Power BI
2. Remove day_type column from dim_date csv file.
3. Close and apply
4. Now we do data modeling
here we establish the relationship betweeen different tables
5. Now we building metrics using DAX(Data Analysis Expression) 
6. Creating sum columns like wn(week number)
7. Now creating a new column day_type which represents it is a week day or weekend day
both columns we created till now is calculated columns which is someting like excel formulas or columns
8. Now we creating measures
