* If you have the data as .json you're almost done. You may need to adjust the names of the fields to `action`, `username`, `openid_id`, `type`, `grade`, `age` etc. Upload the file in the importer.


* If you have the data as .csv
   1. Open the file in LibreOffice
   2. In a new column in the first row input `=CONCATENATE(B1; " "; C1)` with the appropiate column names
   3. Copy that cell and paste it into the whole column
   4. Data -> Calculate -> Formula to Value
   5. Remove original columns
   4. Export the file as .csv (delimited by comma)
   5. Use the provided script `node csv2json.js file.csv` or in the future you may be able to upload this file directly.