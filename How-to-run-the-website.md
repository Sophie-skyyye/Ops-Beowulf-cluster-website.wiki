# How to run the website/set up flask

## Clone 
You will obviously need to clone the repo so go do that.

## Set up python environment 

In the vscode terminal (gitbash) run:

`python -m venv venv`

that will create the environment 

`source venv/Scripts/activate`

this will enter it, you will know you are in the environment when it starts with (venv)

## Install the requirements.txt 

while in the venv

`pip install -r requirements.txt`

this has all the necessary installs you'll need 

if you ever install extra stuff run 

`pip freeze > requirements.txt`

to update it 

## Run the website
`python app.py`

will start the website on port 5000 

# Important Notes

You will need to follow this very time you are cloning the repo onto a new pc. 
The venv file does not upload to git as it can end up being a huge file. 
