# Software Required
1. Bitnami Django 1.10.6-0
2. Python 3.6.0
3. Postgresql 9.6
4. pgAdmin IV v1.20 (Optional, you may use other softwares to access PostgreSQL, e.g. DataGrip)

# Structure
### Web Framework
We established our project and named it DBProject. To start the server, please open bitnami django terminal, change the directory to DBProject and enter this command: python manage.py runserver.
to specify ip or port, you could enter: python manage.py runserver ip:port.(e.g. python manage.py runserver 0.0.0.0:8000.)
In our project, we add an application and named it converter. The web application 

### Web Functionality

### Database Connection & Interaction
To achieve the conversion for relational database, our Web system needs to establish connection to the database and interact with it using SQL DDL. In our web system, PostgreSQL is used to store the relational database and a localhost of PostgreSQL is used for convenience purpose. With the help of python module psycopg2, we can specify the database and host to establish connection, and commit the necessary SQL DDL to the database and execute it so that we can store or retrieve data from database.

# Converters
There 6 converters implmemented in Python to achieve the conversion between XML, JSON and relational database.
### XML to JSON
XML to JSON is achived by the following steps:
1. Use expat (library) to parse XML string to tree form.
2. Extract information from each element using recursive function.
3. Construct python dictionary to store those information.
4. Use json (library) to dump the dictionary to json.  

**Acknowledgement**: Step 1 to 3 are achieved using open-source code on github: https://github.com/martinblech/xmltodict

### JSON to XML
1. Use json (library) to deserialize json string as a python object.
2. Distinguish objects and arrays before converting each element.
3. Recursively convert each element to XML format.
4. Add outmost root element to guarantee XML well-formatted.

**Acknowledgement**: Step 2 to 4 are achieved using open-source code on github: https://github.com/quandyfactory/dicttoxml

**Flowchat of JSON to XML**
![](https://drive.google.com/uc?id=0BzPKKx_ZMqO4QndoeW5MVmxUenc)

### XML to Relational
### Relational to XML
### JSON to Relational
### Relational to JSON



***
