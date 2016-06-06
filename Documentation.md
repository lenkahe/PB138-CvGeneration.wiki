
### Curriculum Vitae Generator

School project for **#PB138** Modern markup languages seminar at Faculty of Informatics at Masaryk University, Brno, Czech Republic.

### Project summary

Our task in this project is to develop a web application, which generates personal CV stored as **`.xml`** file in database with possibility to export as `.pdf` file, based on input from webpage form. In order to access saved CV, one will have to be authenticated with login and password.

![CV](https://pixabay.com/static/uploads/photo/2016/04/08/00/06/work-1315232_640.jpg)
### Used technologies 
* Spring application framework - project logic
* JAXB - mapping java classes into XML
* XSLT – transformation from XML to TeX
* Xml Schema - xml validation
* LaTeX – PDF generation
* AngularJS - creating forms
* eXist DB – storing XML files
* sql DB - storing users login, passwords

### How the application works?
Whole process starts with filling the form on the user interface.</div>
Then, obtained data are saved into the Java object. This Java object is parsed to xml document which is saved in XML database.
When user choose to generate CV as the pdf file, xml file is transformed to the tex file and afterwards by Latex to the pdf.
Once the pdf file is created, this tex file and all auxilliary files are deleted.
If the whole process succeeds, the user is redirected back to the html page with his CV information.