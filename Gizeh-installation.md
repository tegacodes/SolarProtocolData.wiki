## Mac

You can manage python requirements using a virtual environment.
* cd into the gizeh folder
  ```cd "path to gizeh/examples/solar-protocol folder"```
* Create a virtual environment called env
  ```python3 -m venv env```
* Enter virtual environment
  ```source env/bin/activate```
  And you should see your command prompt then indicate that you are in the virtual environment (env)
* to exit the virtual environment:
  ```deactivate```

Gizeh [documentation:]

(As it says in their documentation). 
1) Gizeh relies on another library called [Cairo](https://www.cairographics.org/). To install:
* Install macports:
  * Install the pkg here for your operating system: [https://www.macports.org/install.php#pkg](https://www.macports.org/install.php#pkg) and walk through the install steps. 
* Install cairo by running:  

  ```sudo port install cairo```  
  ```sudo port upgrade cairo```

2) Install Gizeh
  ```pip install gizeh```

3) Install requests
   ```pip install requests```

