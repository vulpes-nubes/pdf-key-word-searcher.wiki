Welcome to the pdf-key-word-searcher wiki!
This project intends to create a PDF annalyising tool that will allow linguistic searching through a great number of PDF files in batch sequence and then create a text file with found results. 
Currently, the only code present is AI generated. 
--
Following advice, the future development code should function as follows: 
1. Read all the filenames in the folder/folders that you would like to analyse. (will save as an alphabetically ordered list).
2. Create your filtering rules (this would be a prompt)
3. Iterate through the list of filenames, load a single file and analyse it at a time, save the results to a separate data structure (like pandas) and then close the doc at the end. (This ensures that your program doesn't eat your ram and cpu up.)
4. Now that all the filtered results are in memory in a data structure, do any further calculations and analysis you need, possibly write out the results to excel or word etc.
---
Further details will be added in time.