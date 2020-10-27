To start with Cypress, we need to install NPM first on our computers. 

Steps to start after installing npm. 

- Create a new folder, for example _cypress-template_. 
- Open a terminal on that folder. 
- Run the following command to init an npm project: 

`npm init`

- This command will ask you information about your project: name, version, author... 
- Once is done, run the following command to install cypress:

`npm install --save-dev cypress`

- After cypress is being installed, a new file called: _package.json_ will be created on your folder. 
- Open the _package.json_ folder and add the following scrips to the script section: 

````
  "scripts": {
    "open": "cypress open",
    "test": "cypress run"
  },
````

- Now, run the following command to open Cypress: 

`npm run open`

- Note: by running this command, the cypress project folder structure will be created. 
