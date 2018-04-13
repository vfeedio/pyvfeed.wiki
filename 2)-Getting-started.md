## API installation 
### Requirements
* Python 3.x
* PyYAML (3.12)
* Boto3 (1.7.0)

### Install 
The newest API package is fully developed into **Python 3.x** as 2.7 EOL date is approaching [1 January 2020](https://github.com/python/devguide/pull/344). 
The API generates vulnerability outputs into different formats such as JSON and YAML. Hence, PyYAML package needs to be installed.

The database is as well deployed according to different plans (Pro or Enterprise) in the Amazon S3. In order to automatically download the updates, the **Amazon Boto3 is required**.

#### pyyaml
`sudo python3 -m pip install pyyaml`

#### boto3
`sudo python3 -m pip install boto3`

#### pyvfeed
`git clone https://github.com/vfeedio/pyvfeed.git`

## Database deployment
The vFeed database is a SQLite database that stores the whole mapping metadata. The database is a mandatory masterpiece of the vFeed Pro and Enterprise. 

You have to [subscribe](https://vfeed.io/pricing) to the plan that suits you and receive your keys.
  
#### keys install
Once you have received the subscription email with your
* Access key
* Secret key
* Subscription plan

You will need to edit the `config.py` and locate `subscription` tag to report your information as follow:

`subscription = {"access_key": 'YOUR_ACCESS_KEY',`
                `"secret_key": 'YOUR_SECRET_KEY',`
                `"plan": 'YOUR_PLAN'}`

Before initiating the database update, you need to set up the location.

## Setting up database and export repositories