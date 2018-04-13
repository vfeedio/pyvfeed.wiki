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

You can [subscribe](https://vfeed.io/pricing) to the plan that suits and get your API keys.  