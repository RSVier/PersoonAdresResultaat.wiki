# Project Dependencies
1. Download Hibernate version 4.3.9.Final from http://hibernate.org/orm/downloads/
2. Add to your class path the following jars:
  - lib/jra/hibernate-entitymanager-4.3.9.Final.jar
  - lib/required/* (all jar files)
3. Add project directory to your class path: 
  - src/main/resources

## Configuration in Eclipse
1. Open Properties of the project 
2. Go to the "Java Built Path", choose "Libraries" tab
![](https://www.dropbox.com/s/2524g8w0cfb6vow/sprint1_1.JPG?dl=0)
3. Use "Add External JARs..." to add resources mentioned above to the class path
4. To run test on the project choose DAOFactoryTest class, select "Run As -> Java Application" in context menu.
