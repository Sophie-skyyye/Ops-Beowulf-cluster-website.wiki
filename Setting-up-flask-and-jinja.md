# Here is what i did to set up flask and jinja

## Step 1: Create the virtual environment
`python -m venv venv`

## Step 2: Activate it (Git Bash version)
Git Bash uses a slightly different path for the activation script:

`source venv/Scripts/activate`

You’ll know it worked when your terminal prompt starts with:
`(venv)`

## Step 3: Install Flask (Jinja comes with it)
This is to be run inside the venv

`pip install flask`

## Step 4: Make your app

Create app.py in VS Code and paste this:

```
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def home():
    return render_template("index.html")

# to add more pages you will add this 
# def about():
#    return render_template("about.html")

if __name__ == "__main__":
    app.run(debug=True)
```

Step 5: Add your templates(pages) folder

`mkdir templates`

Then make templates/index.html:

```
<!doctype html>
<html>
  <body>
    <h1>Hello</h1>
    <p>Flask + Jinja are working</p>
  </body>
</html>
````

index.html is the 'home' page in sense 

## Step 6: Run your Flask app
This is still being run in the venv

`python app.py`

## Close the venv
To close the venv `deactivate`
