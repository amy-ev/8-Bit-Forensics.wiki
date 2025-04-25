## 25/04/2025
### Create a file dialog option
- current implementation uses godot built-in FileDialog
- create one that mimics its functionality while preventing the user from accessing main files
- dynamically update with files within a specified folder

### Tasks
- create a file parent class
- attach a signal for item selection 
- create a function that parses the file name
