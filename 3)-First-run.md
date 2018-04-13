As a pre-requisite, you need to first complete the 3 steps described in `Getting started` chapter.

Here is a `config.py` sample:

    vfeed = {"title": 'Python API For vFeed Enterprise & Pro',
             "email": 'support@vfeed.io',
             "build": 'Beta 0.9'}
    
    database = {"file": 'vfeed.db',
                "path": '/Users/dev/Documents/test/pro/db/',
               }

    export =  {"path": '/Users/dev/Documents/test/pro/export/'}

    subscription = {"access_key": 'HIDDEN',
                    "secret_key": 'HIDDEN',
                    "plan": 'vfeed-demo'}

### Initiate the download process

You will need to use the update command to first deploy the database.

    ./pyvfeed.py --update
    [+] Deploying new database ...
	  [-] Downloading vfeed.db.tgz
	  [-] Unpacking /Users/dev/Documents/test/pro/db/vfeed.db.tgz
    [+] Cleaning tmp downloads ...

If no error is reported. It means everything went well. You can then find the `vfeed.db` extracted into the appropriate repository `/Users/dev/Documents/test/pro/db/` as instructed in the configuration file `config.py`


