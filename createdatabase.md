## databases.createdatabase(str filename, str directory, str suffix)
### Parameters
* filename - The name of the database you wish to create.
* directory - The directory you wish to place the database file relative to the location of databases.py. (Default: '')
* suffix - The file extension of the database you wish to create including the period. (Default: '.txt')

### Example
```python3
import databases

databases.createdatabase('usernames', 'userdata/') # Creates the database 'userdata/usernames.txt'