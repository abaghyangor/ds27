# Feature Engineering

## Encoding  
- Applied **Target Encoding** to:  
  - City  
  - MLSAreaMajor  
  - CountyOrParish

## Feature Selection  
- We calculated correlation matrix with **ClosePrice**
- Retained features contributing to **95% of explained variance**, including:  
  - 'LotSizeArea',
  - 'City_target',
  -'HighSchoolDistrict_freq',
  - 'ParkingTotal_raw',
  - 'BathroomsTotalInteger',
  - 'BedroomsTotal',
  - 'GarageSpaces',
  - 'PoolPrivateYN_False',
  - 'Levels_One',
  - 'PoolPrivateYN_True',
  - 'ViewYN_True',
  - 'Levels_Two',
  - 'AttachedGarageYN_False',
  - 'AttachedGarageYN_True',
  - 'ViewYN_False',
  - 'HighSchoolDistrict_was_missing',
  - 'Levels_ThreeOrMore',
  - 'PoolPrivateYN_Unknown',
  - 'AttachedGarageYN_Unknown',
  - 'Levels_MultiSplit',
  - 'AttachedGarageYN_missing',
  - 'Levels_was_missing',
  - 'NewConstructionYN_False',
  - 'ViewYN_Unknown',
  - 'NewConstructionYN_Unknown',
  - 'NewConstructionYN_was_missing',
  - 'NewConstructionYN_True'

Only **numerical and boolean** columns were used in modeling.
