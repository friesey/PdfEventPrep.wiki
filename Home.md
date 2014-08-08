Welcome to the PdfEventPrep wiki!

## Performance Test
### PdfHeaderChecker

*  6th august 2014
*  start 14.31, program ends 14:38 (7 minutes)
*  9045 files (sais windows) from 412 folders were examined, 
*  folder size: 4,13 GB

Has not crashed.

##### Findings
* Files examined: 	9.457
* PDF Header missing: 	3.157
* PDF Header: 		5.886
* PDF/A-files:		1.634
* PDF Standard files: 	4.061
* PDF Encrypted files: 	187
* PDF files too big:	5

##### Second test

*  6th august 2014
*  start 15:10, program ends 15:15 (5 minutes)
*  29.606 files (sais windows) from 3.174 folders were examined, 
*  folder size: 37,4 GB

Has not crashed.

* Files examined: 	32.780
* PDF Header missing: 	26.364
* PDF Header: 		3.240
* PDF/A-files:		156
* PDF Standard files: 	2.924
* PDF Encrypted files: 	153
* PDF files too big:	9

##### 3rd test
* PDF Header missing: 	42582
* PDF Header: 		11762
* PDF/A-files:		1750
* PDF Standard files: 	9549
* PDF Encrypted files: 	461
* PDF files too big:	14

##### Comment
Adding up these numbers shows that some things could be improved, as some files do not show up in this statistic at all and other show up in more than one categorie. A disjunct statistic would be better. The design will be adjusted to asure this.

### PdfCreationSoftwareDetective

I have created and "easy-PDF" folder just to test performance. All difficult PDF files were removed, remaining 7223 PDF files which do not cause any errors (as the program part "PdfCreationSoftwareDetective" is not error-prone yet.
