| Instance Variable | Class Variable |
| ------------- | ------------- |
| It is a variable whose value is instance-specific<br>and now shared among instances.   | It is a variable that defines a specific<br> attribute or property for a class.   |
| Cannot be shared between classes.<br> Instead, they only belong to one specific class. | Can be shared between class and its subclasses.   |
| It usually reserves memory for data<br> that the class needs.   | It usually maintains a single shared value<br> for all instances of class even if no instance<br> object of the class exists.   |
| It is generally created when an instance<br> of the class is created. | It is generally created when the program<br> begins to execute.   |
| It normally retains values as long as<br> the object exists. | It normally retains values until the program terminates. |
| It has many copies so every object <br>has its own personal copy of the instance variable.   | It has only one copy of the class variable<br>so it is shared among different objects of the class.   |
| It can be accessed directly by calling<br> variable names inside the class.   | It can be accessed by calling with the class name.   |
| These variables are declared without using the static keyword.    | These variables are declared using the keyword static.  |
| Changes that are made to these variables through one object will not reflect in another object.    | Changes that are made to these variables through one object will reflect in another object.   |
