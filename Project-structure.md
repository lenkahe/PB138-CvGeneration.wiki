The project is divided to modules. Root module is ``PB138-CvGeneration``. Submodules: 

* CvGeneration-API - contains interfaces for converters and services
* CvGeneration-Entity - contains only entities 
* CvGeneration-Persistence - contains data access objects for person as information from CV and for user
* CvGeneration-Service - contains whole business logic: convertion from Java to XML (using JAXB), from XML to ``.tex``          file (using XSLT transformation), from ``.tex`` to pdf (using pdflatex)
* CvGeneration-Web - contains controllers, and all front-end files

Besides modules the root directory includes also our final reports and defense presentation.
In the root directory, there are Javadocs, README, and .gitignore file as well.
