Welcome to the MultiPDF wiki!

MultiPDF Version 1.0

This project allows you to fill PDFs that have fillable fields using an excel spreadsheet, a function know as mail merging. This program utilizes the PDFRW library, and this is the blog post that got me started https://bostata.com/post/how_to_populate_fillable_pdfs_with_python/

If you need to fill 20 PDFs with different information from a spreadsheet, this module should work with some stipulations

Limitations: You must open your completed PDFs with Mac Preview and save them there to have a PDF that will work with Adobe. You can also open them in Google Chrome and print them, though you will not be able to save them and work on them in Adobe.

Adobe products will not work to open these files for reasons talked about here https://github.com/pmaupin/pdfrw/issues/84. If you are getting errors regarding encryption, you may have to use https://smallpdf.com/unlock-pdf to unlock the PDF before you use this program.

You can merge your finished documents into one pdf using https://smallpdf.com/merge-pdf.  This would make it easy to print.

Methods: 
get_field_keys(input_pdf_path) This function is the first step.  It makes a CSV template that can be imported into excel that you can fill with your information. Export or save the spreadsheet as a CSV and then use it's file path as an argument in the write_fillable_pdf method.

write_fillable_pdfs(input_CSV, input_pdf_template) This method will write your PDF files as specified in the input_CSV file.