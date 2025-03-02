# STEP 1: CREATE A DOCKER FILE IN THE SAME DIRECTORY WHERE YOUR PYTHON CODE IS CREATED
`FROM python:3.9-slim
WORKDIR /app
COPY . /app
RUN pip install --no-cache-dir flask
EXPOSE 5000
ENV FLASK_APP=hello-world.py
CMD ["flask","run","--host=0.0.0.0"]`
# STEP 2:RUN THE COMMAND
`docker build -t jooo073/22it015-docker .\`
EXPLANATION:

The command you provided is used to build a Docker image from a Dockerfile

docker build: Starts the Docker image build process.

-t jooo073/22it015-docker: Tags (names) the image as jooo073/22it015-docker.


. (dot): Tells Docker to look for the Dockerfile in the current directory.

![image](https://github.com/user-attachments/assets/6456eac6-3215-433f-b2ca-b152a9abfa5e)
# STEP 3: PUSHING THE DOCKER IMAGE INTO DOCKERHUB(1.LOGIN)

![image](https://github.com/user-attachments/assets/0a3784fe-8d0b-4c29-9413-bf068df19253)
![image](https://github.com/user-attachments/assets/0a828625-0ea9-4b8a-a959-b84c3cf58662)
![image](https://github.com/user-attachments/assets/b60f7a09-ced6-40a0-8fb0-71018ccc6d82)





