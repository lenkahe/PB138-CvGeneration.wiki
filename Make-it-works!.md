# How to make our application working?

Before trying to run our application, all of these tools have to be installed:
* Java SE Development Kit 8 (jdk1.8.0_72) 
* Servlet container Apache Tomcat or IDE Tomcat plugin
* LaTex library (pdflatex tool is needed)
* XML database eXist-db (http://exist-db.org/exist/apps/doc/quickstart.xml)

## How to start
**1)** Start the eXist-db according to the manual, open Dashboard and create collection named "cv". The write permission for created collection has to be set to Others.


**2)** Download the ZIP file of our project and extract it. Or easily clone git directory.

**3)** Open the project in IDE. In class ```TexToPdfConverterImpl``` set the path to your LaTex binaries.

**4)** Now you can run the application through plugin ```tomcat7:run-war```, or basicaly run Tomcat server with deployed war.

**5)** It is done! Open browser ``http://localhost:8081/cvGeneration/index`` to display login page. Creating of CV is so intuitive.
