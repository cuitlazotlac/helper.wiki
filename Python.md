## Setup the pip package manager
Check to see if your Python installation has pip. Enter the following in your terminal:
`pip -h`

## Install the virtualenv package
`pip install virtualenv`

## Create a environment 
`python3 -m venv ./venv`
or 
`virtualenv mypython_env`

## Run the environment
`source mypython_env/bin/activate`

## Deactivate the environment
`deactivate`

## Create the requirement file

As was mentioned in a comment it is standard to do this through a requirements.txt file instead of including the virtualenv itself.

You can easily generate this file with the following: `pip freeze > requirements.txt` You can then install the virtualenv packages on the target machine with: `pip install -r requirements.txt`