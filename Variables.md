TODO: Screen shots to illustrate.

The ColdPhysics Experiment Control offer the option to define variables which can be used in and outside of the experiment control software.

Variables are defined in the variable window, and are characterized by a name. Other parts of the control software can access these variables, and if the experiment software saves to a database, the variables can be accessed through the database.

# Variable window 
The variable window consists of a header, a main body showing the variables, and a footer.

The header contains the option to select other control windows. The footer shows options which can be applied to the variable window (Evaluate, Iterate, Check usage)

The main window shows the variables. The variables are separated into three categories, depending on how they are defined. The three categories are shown in three different columns.

Variables can be moved from one category to another by right-clicking and selecting the category it should move to. 

### Static variables
These variables are hard-coded to a given value set by the user.

The static variables can be ordered into folders. Folders are created by right clicking on a variable and selecting Move to Group > Create New Group.

Folders are sorted alphabetically, and variables are sorted alphabetically within their folders.


To make a new static variable, click the Add Static button in the bottom. To delete a static variable, right click and select the delete-option.

### Iterators
Iterator-variables are iterated when the experiment is iterating. 

For iterator values one needs to define a start value, a stop value, and a step value, which define how the value will iterate when the control software is running.

The Curr.-value shows the value currently taken by the variable.

Iterator-variables are sorted in the order they are turned into iterator values. The order can be changed by 
* right clicking the iterator variable name
* clicking in the iterator variable name field and pressing cntrl+up/down-arrows.

To make a new iterator variable, click the Add Iterator button in the bottom. To delete an iterator variable, right click and select the delete-option.

### Dynamic variables
Variables in the Dynamic category are shown with a value and a text field where snips of python 2 code can be used to define the variable value.

The text field comes with the numpy package.
**Be aware of the Python 2 division!**


In the text field one needs to define a parameter called `val`. The value of `val` is used as the value of the variable.

It is possible to refer to other variables in any category. The dynamic variables are read in the order they are shown. Therefore, the definition of a dynamic variable 'B' can only call a dynamic variable 'A' **if 'A' appears before 'B'**.

Dynamic variables can be reordered by right clicking and selecting Move Up/Down OR by clicking in the name-field and pressing cntrl+up/down-arrow.

To make a new dynamic variable, click the Add Dynamic button in the bottom. To delete a dynamic variable, right click and select the delete-option.

**Example of use:**

TODO

### Footer
Three buttons are available: Evaluate, Iterator, Check Usage.
* Check Usage will highlight the variables which are used for calculation of Dynamic Variables
TODO

# Using variables from variable window for outputs
Variables from the variable window can be imported (read-only) in the other control GUI windows:

* In the windows which control analog cards it is possible to fetch variables for both the time and the value. 

* In the windows used to control digital cards the times can be variables

**Hint: ** _To use a variable value as an analogue output or a time, right click in the value/time-field and select the category of the variable of interest (Static, Iterator, or Dynamic). For static variables one needs to pick the folder, while the dynamic variables and iterators have can be scrolled through. The Dynamic variables and the iterator are ordered in the same order as they are shown in the variable window._

* In Calibration scripts applied to analog channels TODO add link.

* In Python steps of analog cards TODO add link.

* In Routine scripts TODO add link.

# Using variables from variable window outside of computer control
TODO See [[Saving-to-Database]]