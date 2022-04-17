# Welcome to the shopify-tax-receipts wiki!

`## Warning: This setup was only tested on Ubuntu WSL running on Windows and Ubuntu Os. `


## Step 1: Create shopify parteners account.

> [Shopify parteners](https://fr.shopify.ca/partenaires)

> Add your dev store
![image](https://user-images.githubusercontent.com/65003179/163691530-9a5c5b67-631c-41f0-bb3d-1d3f90302eda.png)


## Step 2: Creat Ngrok account. 

> [Ngrok account](https://ngrok.com/)

 2.1. Unzip to install
  - `$ unzip /path/to/ngrok.zip`

 2.2. Connect your account
  - `$ ngrok authtoken your-token`

 2.3. Start HTTP tunnel forwarding yo your local port
  - `$ ngrok http your-port`

 2.4. Copy the Url generate by ngrok from the previous step

  ![image](https://user-images.githubusercontent.com/65003179/163691167-e53bc1a3-3d7a-488d-8877-a16c362ef4c9.png)

  `## Warning: Don't close the terminal that running ngrok `

## Step 3: Create shopify App.

 3.1. Go back to your Shopify account created at [Step 1](https://github.com/nosdf227/shopify-tax-receipts/wiki/_new#step-1-create-shopify-parteners-account)

 3.2. At the Shopify Parteners main page, `click on App`.

![image](https://user-images.githubusercontent.com/65003179/163691598-0ee00147-44ce-4aa9-a419-988954ed4c55.png)

 3.3. Click on `Create app`.

![image](https://user-images.githubusercontent.com/65003179/163691667-92478a75-6c02-4b90-b5ea-a024fda471e3.png)

 3.4. On the next page, choose `public app` and set your `app name`.

 3.5. In the Urls section, past the ngrok url that was copied at [Step 2](https://github.com/nosdf227/shopify-tax-receipts/wiki/_new#step-2-creat-ngrok-account)  as following. 

![image](https://user-images.githubusercontent.com/65003179/163691888-f65ce5d2-13c1-458a-9c85-e51460632094.png)

 3.6. Click on `Create app` and that will generate the API key and API secret key.

`## Warning: Safely store your API key and API secret key `

## Step 4: Clone the [shopify-tax-receipts](https://github.com/kevinhughes27/shopify-tax-receipts) project. 

## Step 5: Setup the Environment variables.
 
 5.1. At the project root, create `.env` file.

 5.2. Add following variable in your `.env` file.
 *  `SHOPIFY_API_KEY=`: put your `API Key` from [Step 3](https://github.com/nosdf227/shopify-tax-receipts/wiki/_new#step-3-create-shopify-app), `section 3.6`.
 * `SHOPIFY_SHARED_SECRET=`: your `API Secret key`from [Step 3](https://github.com/nosdf227/shopify-tax-receipts/wiki/_new#step-3-create-shopify-app), `section 3.6`.
 *  `SECRET=`: Put a password you would like.
 *  `SIDEKIQ_USERNAME=`: `you can leave it empty`.
 *  `SIDEKIQ_PASSWORD=`: `you can leave it empty`.
 *  `DEVELOPMENT=`: 1

`## Your .env file should looks as following `
![image](https://user-images.githubusercontent.com/65003179/163692664-66ad6184-100e-4a5d-bb76-f6973aa7ecc1.png)


## Step 6: Install dependencies.
- **Ruby** `version: 2.6.6`
  - More information about ruby: [Click here](https://github.com/postmodern/ruby-install#readme)
  - More information about chruby: [Click here](https://github.com/postmodern/chruby)

- **Bundle** `version: 2.2.8`

  `$ gem install bundler -v '~> 2.2.0'`

- **Force rubygems to use the version you want**

  `$ bundle _2.2.0_ install`

- **libpq-dev**

  `$ sudo apt-get install libpq-dev`

  run this command: `$ bundle`. It will install other dependencies


- **tmux**

  `$ sudo apt-get install tmux`

- **Overmind**

  `$ cd ~/Download`

  `$ mkdir overmind && cd overmind`

  `$ wget https://github.com/DarthSim/overmind/releases/download/v2.2.2/overmind-v2.2.2-linux-amd64.gz`

  `$ wget https://github.com/DarthSim/overmind/releases/download/v2.2.2/overmind-v2.2.2-linux-amd64.gz.sha256sum`

  Now make sure the sha256 checks out

  `$ shasum -a 256 overmind-v2.2.2-linux-amd64.gz | awk '{print $1}' && cat overmind-v2.2.2-linux-amd64.gz.sha256sum `

  `## Warning!! You should see two long hash strings, they should match identically. If so proceed, if not, don't. `
  
  Unzip the binary

  `$ gunzip -d overmind-v2.2.2-linux-amd64.gz`

  Make it executable

  `$ sudo chmod +x overmind-v2.2.2-linux-amd64`

  Move to an appropriate binary path

  `$ sudo mv overmind-v2.2.2-linux-amd64 /usr/local/bin/`

  Symlink it for easier use

  `$ sudo ln -s /usr/local/bin/overmind-v2.2.2-linux-amd64 /usr/bin/overmind`

  Restart your terminal session

  Now you can open a new termanl and run run the following command:

  `$ OVERMIND_PROCESSES=web,worker PORT=5000 overmind start`

   More information: [Click here](https://unix.stackexchange.com/questions/599510/how-to-install-overmind-in-ubuntu) 


- **Docker and Docker-compose**

   visit this link: [installing docker](https://docs.docker.com/compose/install/)

   Once docker-compose installed, lunch it by running this command in a new project terminal

   `$ docker-compose up` 

   `$ bundle exec rake db:schema:load` : this command will load the db. 

- **Recap**

    At this step, you supposed to have 3 terminals running:
    - `ngrok`
    - `Docker-compose`
    - `Overmind`

## Step 7: Test your app.

   If everything is set correctly, go back to your shopify account and in `Test your app` section, Select your app and test it.
 
![shopify](https://user-images.githubusercontent.com/65003179/163725596-53609e88-5ab9-49bf-83c4-d0e17923f906.PNG)

   Here we go!!

![image](https://user-images.githubusercontent.com/65003179/163725690-eb48c470-7f67-48d8-b82e-89d9fd0f41a8.png)



















