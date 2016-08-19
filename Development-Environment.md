## Windows 

### Clone the repository

- https://github.com/juliandescottes/piskel-website.git

### Prepare Python 2.7

- Install Python 2.7 from [Python downloads](https://www.python.org/downloads/) (Look for Python 2.7.xx then download the latest and install it).
    
- [Download](https://pypi.python.org/packages/2.7/l/lxml/lxml-2.3.win-amd64-py2.7.exe#md5=3db458d2127e68c49d6694d409322d96) and install lxml library for Python 2.7.

### Prepare Google App Engine

- [Download](https://cloud.google.com/appengine/downloads) and install Google App Engine SD for Python.

- Launch the Google App Engine Launcher.

- An error might pop up in this case, configure Google App Engine by opening the Edit -> Preferences. Change the ***Python Path*** to your python executable file.

- Add Existing Application (CTRL + SHIFT + N or File -> Add Existing Application)
  - Point the application path to the repo's root.
  - Change the ports to whatever you want or leave them as is.

### Create Google API Key for OAuth

 - Open the [Google Developer Console](https://console.developers.google.com).

 - Click on the ***Credentials***.

 - Click on the ***Create Credentials*** button then choose ***OAuth client ID***.

 - Choose ***Web application*** for _Application type_.
   - Type whatever you want for ***Name*** (For example: Piskel Local Development)
   - ***Authorized JavaScript origins***: _http://localhost:port_
   - ***Authorized redirect URIs***: _http://localhost:port/auth/google/callback_
   - Don't forget to change the ***port*** to whatever you used in the _Google App Engine Launcher_.
   - Save it.

### Prepare application for launch

 - Create a new ***secrets.py*** inside the repostiory in the ***config*** directory
   ```python

   SESSION_KEY = '***session_key***'
   AUTH_CONFIG = {
       'google': ('***client ID***', '***client secret***', 'profile')
   }
   
   ```
- Replace ***session_key*** with a random encryption key (You can skip this step if you aren't exposing your local server to the public)
- Replace ***client ID*** and ***client secret*** with the values you got in the _Google Developer Console_

### Launch Piskel website

- Open _Google App Engine Launcher_, choose the ***piskel-app*** then click _Run_.

## Mac OS X 10.6

1. Check that python version is matching the one used by app-engine.
2. Run ``sudo easy_install lxml==2.3``