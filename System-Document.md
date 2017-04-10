# Software Required
1. Bitnami Django 1.10.6-0
2. Python 3.6.0
3. Postgresql 9.6
4. pgAdmin IV v1.20 (Optional, you may use other softwares to access PostgreSQL, e.g. DataGrip)

# Structure
### Web Framework
We establish our project and name it DBProject. To start the server, please open bitnami django terminal, change the directory to DBProject and enter this command: python manage.py runserver.
to specify ip or port, you could enter: python manage.py runserver ip:port.(e.g. python manage.py runserver 0.0.0.0:8000.)
In our project, we add an application and name it converter. The web pages are in the templates folder. The converter functions are in the converter folder, including all functions converting between XML, JSON and Relational Database.

### Web Functionality
The web application mainly realize the conversion between XML, JSON and Relational Database. You could read the manual by clicking manual button in the left bottom. It also allows to upload file from disk and download the output files, including converted XML or JSON files or SQL scripts. Besides, your could have a simple view on the tables(i.e Elements, Attributes, Hierarchy and Contents) in the database. For the speed demand in presentation, we restrict the rows number showed to 1000, you can change it in the page.py file in DBProject file. 
For the maximum data upload memory size, the default amount is 2.5mb in django, you can refer to the official document: https://docs.djangoproject.com/en/1.10/ref/settings/. You can set it to None by adding in the settings.py file. For better file upload and download experience, you can adjust the javascript function in home.html file.

### Database Connection & Interaction
To achieve the conversion for relational database, our Web system needs to establish connection to the database and interact with it using SQL DDL. In our web system, PostgreSQL is used to store the relational database and a localhost of PostgreSQL is used for convenience purpose. With the help of python module psycopg2, we can specify the database and host to establish connection, and commit the necessary SQL DDL to the database and execute it so that we can store or retrieve data from database. You may need to make necessary change for database connection on the following python files to make our system work on your environment.
1. setting.py
2. dbxml.py
3. dbjson.py
4. xmltables.py
5. jsontables.py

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
In this part, we do not translate to an exact corresponding table of XML, instead we break it down to 4 tables containing 4 different kinds of information stored in XML: tags, contents, attributes, and hierarchy. Our result is something like this:
![](https://drive.google.com/uc?id=0BzPKKx_ZMqO4eWhFeVo4b1NjLTQ)
To translate from XML to Relational, element tree in python is used as an intermediate buffer, the code can be described as following:
1. Import useful element in python.
2. Translate different kinds of information in XML to corresponding list. 
3. Translate from XML to DB.
4. Obtain SQL DDL and execute them.

### Relational to XML
For Relational to XML, similar method is used. Notice that we need to start with the hierarchy table to build the element tree first before we can store any information inside. Another thing is that we define the element tree tag to be the element_id first since it is unique and can be used to find other information from the tables, at last it is replaced into the real tags. 
1. Import important element to be used.
2. Define the function to print element tree into a well formed XML format.
3. Define recursive function to build element tree from hierarchy table.
4. Retrieve information from corresponding tables and attach to the element tree, then replace the element id in element tree with correct tag. 
### JSON to Relational
The conversion from JSON to relational is realised through the following steps:
1. Load JSON file as a dictionary
2. Run recursive function on the dictionary to read out the key-value pair. If the data type of the value is dictionary, run recursive function with the value. If the data type of the value list, iterate through the list and run recursive function for each item. Otherwise, the function will simply return.
3. Record the elements and corresponding index, hierarchy, and content in 3 tables in SQL
### Relational to JSON
To convert relational data to JSON, we created a function update_json_tree with 3 parameters dict, key, and value. The function will  insert value passed in into the value of input key in the input dictionary, and return the updated dictionary. This function is used when constructing the JSON tree structure with the following steps. 
1. Read out rows in hierarchy table as parent-index and child-id. If parent-id not in output_json_dict, update dict with (parent-id: {}). if child-index in the hierarchy parent-id row, Call update_json_tree with update_json_tree(output_json_dict, parent_id, {child_id:{}}). Else, call with update_json_tree(output_json_dict, parent_id, {child_id:content}).
2. Sort the order of elements according to its id and store as OrderDict。
3. If attributes table is not empty, insert the attribute name and value into the value of the attribute_id in the JSON dictionary.
4. Replace element_id with element name. In the case of duplicate element, group their value as list.


***
