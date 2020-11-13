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
   The script uses a `.Net assembly` (`MySql.Data`), which is already available with this software, to connect to a mysql database. The script itself only defines the required `import` statements and the _connection string_. It does not actually connect to the database. This script also sets the initial value for the input data (will only be there before the first cycle).

   __Warning__: It is recommended to avoid long connections to the database to prevent locking the resource for a long period. Therefore, it is advised not to open a connection to the database in the __Initialization Script__

#### Step 2: Set the Repetitive Script

* While on the same window, set the following script as the __Repetitive Script__:
  ```python
  db = MySqlConnection (constr)
  db.Open()

  cmd = db.CreateCommand ()
  cmd.CommandText = "select col1 from test.test limit 1"
  r = cmd.ExecuteReader()
  values = []

  while r.Read():
     values.append(r["col1"])

  r.Close()
  db.Close()
  routine_array[0] = values[0]
  ```
  This script is executed once per cycle, and it opens a connection to the database, queries the top 1 value stored in the column `test.test.col1`, and stores it in a local array called _values_. After closing the used resources the first element of the `routine_array` is updated with the read value.
* Check the script for validity
* Click on _OK_

#### Step 3: Create a dynamic variable that uses the input data

* Open the __Variables__ window
* Create a new dynamic variable, e.g., with the name `var1`
* Set the variable's script to:
  ```python
  val = routine_array[0]
  ```
* Click outside the script editing cell
* The variable's value should be now `-1` (the initial value we set in step 1)

#### Step 4: Start the experiment

* Start the experiment
* Look at the variable `var1`: its value should now correspond to the value of the first occurrence of the `test.test.col1` column.
* Change the value of the first occurrence of the `test.test.col1` column manually.
* Observe how the new value is captured by the `var1` dynamic variable.

__WARNING:__
A connection to the database is established every cycle. If the cycle is very short this might cause delays in the beginning of the next cycle.