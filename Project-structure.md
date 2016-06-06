The project is devided to modules. Root module is ``PB138-CvGeneration``. Submodules: 

* CvGeneration-API - contains interfaces for converters and services
* CvGeneration-Entity - contains only entities 
* CvGeneration-Persistence - contains data access objects for person as information from CV and for user
* CvGeneration-Service - contains whole bussiness logic: convertation from Java to XML (using JAXB), from XML to ``.tex``          file (using XSLT transformation), from ``.tex`` to pdf (using pdflatex)
* CvGeneration-Web - contains controllers, and all front-end files

There are also Javadocs, README, and .gitignore file in root directory.
