\# Data Preprocessing

\#\# Columns Kept  
We kept columns with strong correlation to \`ClosePrice\`, including:

1. ViewYN  
2. PoolPrivateYN  
3. LivingArea  
4. Latitude  
5. MLSAreaMajor  
6. CountyOrParish  
7. AttachedGarageYN  
8. ParkingTotal  
9. PropertySubType  
10. LotSizeAcres  
11. YearBuilt  
12. Longitude  
13. BathroomsTotalInteger  
14. City  
15. BedroomsTotal  
16. UnparsedAddress  
17. FireplaceYN  
18. Stories  
19. HighSchoolDistrict  
20. Levels  
21. LotSizeArea  
22. NewConstructionYN  
23. GarageSpaces  
24. ClosePrice

\#\# Null Handling  
\- Columns/rows with \*\*≥30% nulls\*\* were dropped  
\- For remaining:  
  \- \*\*Numerical\*\* columns: filled with \*\*median\*\*  
  \- \*\*Address/location\*\* fields: filled using \`geopy\` with latitude/longitude

\#\# Outlier Removal  
Outliers in numerical features were removed using \*\*IQR filtering\*\*:  
\- Tried ranges: \`0.25–0.75\`, \`0.1–0.9\`, \`0.01–0.99\`, and final: \`0.05–0.95\`