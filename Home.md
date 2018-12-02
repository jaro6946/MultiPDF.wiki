Welcome to the MultiPDF wiki!  Basically the ReadMe with pictures!

MultiPDF Version 1.0

This Python project allows you to fill PDFs that have fillable fields using an excel spreadsheet, a function know as mail merging. If you need to fill 20 PDFs with different information from a spreadsheet, this module should work with some stipulations. It will create the the individual pdfs and one combined pdf for easy printing.

Limitations: You must open your completed PDFs with Mac Preview and save them there to have a PDF that will work with Adobe. You can also open them in Google Chrome and print them, though you will not be able to save them and work on them in Adobe. The combined pdf that is created will only work with Mac Preview.

Adobe products will not work to open these files for reasons talked about here https://github.com/pmaupin/pdfrw/issues/84. If you are getting errors regarding encryption, you may have to use https://smallpdf.com/unlock-pdf to unlock the PDF before you use this program.

Usage

Zeroth step, install pdfrw

pip3 install pdfrw


First step, make csv template:

python3 MultiPDF.py ExamplePDF.pdf

It makes a CSV template that can be imported into excel that you can fill with your information. Export or save the spreadsheet as a CSV.

Notice, the csv will include the name of the fields and any text that was already in the form - in this case the word "ok".  Rows 1 through 4 are for the name that comes after all the files, the folder name and path (you can leave this as "Current Directory" or put a specific path for each folder, and the name that starts all files (i.e. the file name).  Row 5 and below are the form names.

Anything you put in rows 1-3 can be specified specifically by you.  Each file can be put in it's own folder if you want.  If you just leave one item in column 2, it will be used by all of the PDFs.

![](https://github.com/jaro6946/MultiPDF/blob/master/Screen%20Shot%202018-12-02%20at%204.34.36%20PM.png)

Next step, Edit your CSV with the info you want to put in your pdfs and save

Here I added some file names, folder name for the pdfs to be saved, and text for the pdfs.

![](https://github.com/jaro6946/MultiPDF/blob/master/Screen%20Shot%202018-12-02%20at%204.37.38%20PM.png)

Final step, make your pdfs: python3 MultiPDF.py PDF_Fields.csv ExamplePDF.pdf

Here is one of the pdfs opened in Chrome.
![](https://github.com/jaro6946/MultiPDF/blob/master/Screen%20Shot%202018-12-02%20at%204.40.27%20PM.png)