# FreeEed UI Quick Start

## 1.) Installation
Get a copy of the project and build it.
* Current GIT location: https://github.com/markkerzner/FreeEedUI
* Build it with Maven: mvn clean install war:war

## 2.) Run the application
* Install Apache Tomcat
* Deploy the FreeEed UI war file to Tomcat
* Start Tomcat

## 3.) Open the application
FreeEed UI is Web application. To open the application, point your browser to http://localhost:8080/freeeedui-1.0
Note: Your Tomcat can run on a different port. Please change the URL accordingly.

## 4.) Solr
The use FreeEed Search UI, you need to have Solr installed.
* Install Solr 4: http://archive.apache.org/dist/lucene/solr/4.0.0/apache-solr-4.0.0.zip
* Use FreeEed player to upload results to Solr. Please check the FreeEed manual how to do this.

## 4.) Setup FreeEed Search application.
* First, please login. The default credentials are: admin/admin
* Use "Application Settings" menu to configure the Solr endpoint
* Use "User Settings" menu to create users and give them permissions

## 5.) Create cases
Use the "Cases" menu to create a case. You should link each case to a given Solr core, which corresponds to FreeEed project.

## 6.) Search
Use "Search" menu to navigate to the Search page. Enter keywords and press the search button.