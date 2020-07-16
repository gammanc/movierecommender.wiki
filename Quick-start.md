This projects depends on both the website (client) and the REST API (server). In order for them to work properly.

### Requirements
- [Node.js](https://nodejs.org/es/) latest stable build (npm included).
- [Python](https://www.python.org/) 3.6 or later.

## Server (REST API)
Start a terminal (Linux/Mac OS) or a command line (Windows) in the server directory of this project.

### Create python virtual environment (first time)
We need a virtual environment in order to isolate our server dependencies. We create one with the following command:

```
python -m venv <env>
```
Note that `<env>` is the name of your virtual environment. By convention, we recommend to name it just **`env`**. However, you might name it as you please.

### Starting the server
First of all, we need to activate the virtual environment.

Linux/Mac OS:
```
source <env>/bin/activate
```

Windows:
```
<env>\scripts\activate
```

Your terminal or command prompt should display the name of your virtual environment. If you have any problem, please refer [here](https://docs.python.org/3/library/venv.html).


Then, we need to make sure all our server dependencies are installed. We install them with the following command:

```
python -m pip install -r requirements.txt
```

Finally, we can start our server by running:
```
python main.py
```

If everything went well, our server should be listening successfully on: [localhost:5000](http://localhost:5000).
You may check the [available endpoints](https://github.com/gammanc/movierecommender/wiki/Endpoints#available-endpoints) though.


## Client (website)
Open a new terminal or command line in the `movierecommender/client` directory. Make sure Node.js and npm are installed by running:
```
node -v && npm -v
```

### Project setup
Install the website dependencies with the following command (it might take a while):
```
npm install
```

### Starting the website
```
npm run serve
```
Runs the app in the development mode and enables hot-reloads.<br>
Open [http://localhost:8080](http://localhost:8080) to view it in the browser.<br>
The page will reload if you make edits.

```
npm run build
```
Compiles and minifies the build for production, optimizing for the best performance.
