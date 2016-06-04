# How to make our application working?

Before trying to run our application, all of these tools have to be installed:
* Java SE Development Kit 8 (jdk1.8.0_72) 
* Servlet container Apache Tomcat or IDE Tomcat plugin
* LaTex library (pdflatex tool is needed)
* XML database eXist-db (http://exist-db.org/exist/apps/doc/quickstart.xml)

## How to start
**1)** Start the eXist-db according to manual, open Dashboard and create collection named "cv". The created collection have to set the permission to write for Others.

**2)** Download the ZIP file of our project and extract it. Or easily clone git directory.

**3)** Open the project in IDE. In class ```TexToPdfConverterImpl``` set the path to your LaTex binaries.

**4)** Now you can run the application through plugin ```tomcat7:run-war```, or

<div><b>Step 1:</b> Unzip the downloaded zip file (cv-generator-master.zip) and you will get the folder cv-generator-master.</div>
<div><b>Step 2:</b> Now open this project in NetBeans - open your NetBeans and follow: File-->Open project-->(find the project in your system - the project is located in /cv-generator-master/java/CV-Generator)-->click on Open project</div>
<div><b>Step 3:</b> Run the project - You can use both ways to run the project -> Either you simply click on the button RUN (the green triangle on the top) or on the left side, in the project section, where you find all necessary files, find the file index.html and click on it with right button on your mouse and from new panel choose the third option - Run file.</div>
<div>If you have correctly installed and set all necessary tools mentioned above (e.g. access paths in your system for correct using of these tools (manuals describing how to properly install these tools can be found easily on the Internet), then the Apache Tomcat server will run automatically and the application will be running too.</div>
<p> For advices and tips how to work with this application look at <strong>[User Guide] (https://github.com/tomasbonco/cv-generator/wiki/User-Guide)</strong>.

That's it. It is just simple, isn't it?## 
***
