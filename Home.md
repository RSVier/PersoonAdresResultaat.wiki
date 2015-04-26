# Project Dependencies
1. Download Hibernate version <4.3.9.Final> from http://hibernate.org/orm/downloads/
2. Add to your class path the following jars:
  - lib/jra/hibernate-entitymanager-4.3.9.Final.jar
  - lib/required/* (all jar files)
3. Add project directory to your class path: 
  - src/main/resources

## Configuration in Eclipse
1. Open Properties of the project 
![Properties of the project](https://www.dropbox.com/s/zl18v8gxvc5f9hz/sprint1_3.png?dl=0)

2. Go to the "Java Built Path", choose "Libraries" tab
3. Use "Add External JARs..." to add resources mentioned above to the class path
![Eclipse Class Path](https://www.dropbox.com/s/tn0oaod4vnydpcl/sprint1_2.png?dl=0)

4. To run test on the project choose DAOFactoryTest class, select "Run As -> Java Application" in context menu.
![Eclipse Run test class](https://www.dropbox.com/s/uusr3x4qsi49zis/sprint1_1.png?dl=0)
