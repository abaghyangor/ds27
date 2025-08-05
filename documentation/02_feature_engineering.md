\# Feature Engineering

\#\# Encoding  
\- Applied \*\*Target Encoding\*\* to:  
  \- City  
  \- MLSAreaMajor  
  \- CountyOrParish

\#\# Feature Selection  
\- We calculated correlation matrix with \`ClosePrice\`  
\- Retained features contributing to \*\*95% of explained variance\*\*, including:  
  \- \`City\_target\`, \`LotSizeArea\`, \`BedroomsTotal\`, etc.

Only \*\*numerical and boolean\*\* columns were used in modeling.