# Mini Rag App

this is a minimal implementation of the Rag model for question answering

#Requirements

- python 3.11 or later

#### Install python using miniconda
1) Download and install MiniConda from [here](https://docs.anaconda.com/free/miniconda/#quick-command-line-install)
2) create new environment using following command:
```bash
$ conda create -n mini-rag python=3.11
```
3) Activate the environment using: 
```bash
$ conda activate mini-rag
```

#### (optional) setup your command line interface for better readability 

```bash
export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "
```
## Installation

### Install the required packages

```bash
$ pip install -r requirements.txt
```
### Setup the environment variables

```bash
$ cp .env.example .env
```

Set your environment variables in the `.env` file. Like `OPENAI_API_KEY` value.

## Run the FastApi server

```bash
$ uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

## Postman Collection

Download the POSTMAN collection from[/assets/mini-rag-app.postman_collection.json](/assets/mini-rag-app.postman_collection.json)

