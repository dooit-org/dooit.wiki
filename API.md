# Dooit's API


***


## Manager Class
The Manager class is responsible for managing the top level of the Dooit application. This includes reading and writing to-do data to a storage location, as well as providing high-level operations for managing the application's workspaces.

You can get the storage location by using this command:
```bash
python -c "import appdirs; print(appdirs.user_data_dir('dooit'))"
```

### Functions:
```python
# Importing manager class
from dooit.api import manager

commit() -> None
# This function commits all the changes made to the storage file

refresh_data() -> bool
# This function syncs the data with the storage file and returns `True` if the data was modified inside the class

add_workspace() -> Workspace
# Adds a child workspace and returns the object
```

