## Reading External Data

Measurement routines allow reading data from external sources, e.g., files, network or databases, by using the `routine_array` python variable.
In summary, you should (i) connect to your data source in the routine script, (ii) read data from the data source, (iii) put the retrieved data into the cells of the `routine_array`, and finally (iv) access the corresponding cells of the `routine_array` from dynamic variables, which can affect the execution of the experiment.

### Example: Reading Data from a MySQL Table

__Note__: Here we assume that we want to read the first value of a column called `col1` of a table called `test` in a database called `test` that can be accessed at the `localhost` (port `3306`) using the `root` user whose password is `rootpassword`.

#### Step 1: Set the initialization script

* Open the `Set Routine Script` window
* Set the following script as the __Initialization Script__:
   ```python
   import sys
   sys.path.append(r'C:\Program Files\IronPython 2.7\Lib') # to import external libraries
   import clr
   clr.AddReference ("mysql.data")
   from MySql.Data.MySqlClient import *

   constr="server=localhost;port=3306;uid=root;password=rootpassword;database =test;SslMode=none"
   routine_array.Add(-1)
   ```
   The script uses a .Net assembly (`MySql.Data`), which is already available with this software, to connect to a mysql database. The script itself only defines the required `import` statements and the _connection string_. It does not actually connect to the database. It is recommended to avoid long connections to the database to avoid locking the resource.
* Set the following script as the __Repetitive Script__:
  ```python
  db = MySqlConnection (constr)
  db.Open()

  cmd = db.CreateCommand ()
  cmd.CommandText = "select col1 from test.test limit 1"
  r = cmd.ExecuteReader()
  values = []

  while r.Read():
     values.append(r ["col1"])

  r.Close()
  db.Close()
  routine_array[0] = values[0]
  ```
  This script is executed once per cycle, and it opens a connection to the database, queries the top 1 vlaue stored in the column `test.test.col1`, and stores it in a local array called _values_. After closing the used resources the first element of the `routine_array` is updated with the read value.