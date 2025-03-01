STEP 1:INSTALL PYTHON AND CHECK VERSION

![image](https://github.com/user-attachments/assets/652a4876-8a74-4eb6-9e19-e33f2f8f6e88)

STEP 2:INSTALL PIP
`pip install flask`
![image](https://github.com/user-attachments/assets/6324744e-db98-4939-8ed7-99dc2817e76c)

STEP 3:WRITE THE CODE IN PYTHON AND SAVE AS hello-world.py\
`from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'

@app.route('/getdetails')
def get_details():
    return "Jothisri-22IT015"

if __name__ == '__main__':
    app.run(debug=True)  
`

STEP 4:RUN THE APPLICATION
`python hello-world.py`
![image](https://github.com/user-attachments/assets/363b5019-2453-43f6-8e58-64fa98d82621)
![image](https://github.com/user-attachments/assets/e5b80435-9575-4e49-a304-78c745aefe41)
![image](https://github.com/user-attachments/assets/d0d3cd5e-2c01-4dc6-ac0c-5e8eec900d1d)





