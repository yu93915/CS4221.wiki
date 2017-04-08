# Software Required
1. Bitnami Django 1.10.6-0
2. Python 3.6.0
3. pgAdmin III v1.22.2 (Optional, you may use other softwares to access PostgreSQL)

# Structure
### Web Framework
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
