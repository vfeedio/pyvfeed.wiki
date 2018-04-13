## API installation 
### Requirements
* Python 3.x
* PyYAML (3.12)
* Boto3 (1.7.0)

### Installation
The newest API package is fully developed into Python 3.x as 2.7 EOL date is approaching [1 January 2020](https://github.com/python/devguide/pull/344). 
The API generates vulnerability outputs into different formats such as JSON and YAML. Hence, PyYAML needs to be installed.

The database is as well deployed according to different plans (Enterprise or Pro) in the Amazon S3. In order to automatically download the updates, the Amazon Boto3 is required.

#### pyyaml install
`sudo python3 -m pip install pyyaml`

#### boto3 install
`sudo python3 -m pip install boto3`

#### pyvfeed install
`git clone https://github.com/vfeedio/pyvfeed.git`