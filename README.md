# CAMPD Data Manager, Phase #2 , Created by Lisa Hendricks and James Roberts
This project aims to offer a service which can host, sort, and visualize Clean Air Markets Program Data (CAMPD) provided by the Environmental Protection Agency (EPA).

## Description
This project aims to design, implement, test, and deploy a database-driven web application which stores CAMPD data. The application supports the collection, storage, and management of CAMPD data provided by the U.S Environment Protection Agency.
    
The website features 7 pages: A home index, Data Retrieval, Explore Data, Upload Data, Download Data, and Facility. Each page has its own search functionality, including the index page. 
    
Each page has the following features:

    #1.  The index page features a short, informative biography of CAMPD 
            data. Along with this is a table of data which shares information regarding all of the uploaded data sets.
    #2.   The data retrieval page features a variety of filters, a basic 
            search function, and an advanced search function. The filters may restrict the data by specifications such as: Date, Facility Name, ID, and Fuel Type. These filters can be combined, and reset using the "Clear Filters" button. The basic search allows the user to type in keywords such as "Barry" or a numeric emission mass. This search can also combine keywords, allowing the user to search for multiple key values at once. Lastly, there is the assisted search function. This feature utilizes an API key to connect to a LLM service. The user may type a vague search, such as "Find coal units in Kentucky with high CO2 emissions.", and recieve a result.
   #3.    The explore page features most of the visualization for the CAMPD EPA data within the website. The explore page has a dataset selection option to see either all       
            uploaded data or any uploaded dataset. The next section shows 6 different charts, histograms, plots, or maps displaying the selected dataset and its CO2 emmisiions, gross load, CO2 intensity, etc. There is also a state map diagram that showcases selected datasets with an option to sort by metric. The data rankings section shows each facility with Top N and bottom N sorting alongside metric selection. This page features also shows the data comparison where you can select the dataset to compare to  with previously stated visualizations of both datasets. This section also gives a compairson summary with % differences for any indicator. Finally, the assistsed comparison at the botton of the page uses groq to provide an AI assisted compairson of the two datasets. There is also a descriptive statistics section summarizing statisitics for selected variables. 
   #4.   
         The analyze data page explores the environmental impacts using Traci 2.2 data. Through this page, you may estimate the human and environmental health impacts of powerplant facilities across the United States. Using reported CAMPD annual emissions (converted from short tons to kilograms: 1 short ton = 907.18474 kg) and EPA Traci 2.2 characterization factors, we have calculated potential impact through 4 steps:
                  Step 1: The webpage retrieves annual emission mass for a specific pollutant (e.g., CO2, SO2, or NOx).
                  Step 2: Mass is converted from short tons into kilograms by multiplying the raw value by the constant 907.18474.
                  Step 3: The TRACI 2.2 characterization factor values are assigned to the pollutant for the selected impact category (e.g., global warming, acidification, or smog formation).
                  Step 4: The final impact score is calculated by multiplying the poluutant mass in kilograms by the TRACI factor value.
               The next section is the sensitivity dashboard showing a trend line, comparison bar chart, sensitivity curve, and scenario bar chart. The sensitivity curve and scenario bar can be adjusted by gross load percentage to visualize prediction for gross load change. There is also a groq assisted model evaluation for the selected facility and gross load % change. The last sections show referenced TRACI characterization factors and calculated facility and unit impact results.
    #5.   The upload page allows a user to upload either a .csv or .xlsx file 
            as input, which can be managed within the website.
    #6.   The download page allows a user to download data from the website 
            as either a .csv or .xlsx file. Along with this, there is a table which allows the user to download data from specific data sets rather than the entire website.
    #7 .   The final page is the Facilities page. The facilities page features 
            a small description of EPA facilities, along with information regarding two highlighted facilities. The user may search facilities installed. 

## Prerequisites
This project relies on the following libraries/dependencies to run:
    Node.js
    A local connection to MySQL
    Google Generative API 
    Packages: express, sequelize, mysql2, dotenv, multer, xlsx, and @google/genai

To begin you have to configure the environment to run to a local MySQL instance and the google API.
1. Validate MySQL is running
2. Create an empty database in MySQL (preferably epadata)
3. In the root create a file named .env
4. Add these credentials to the .env file and save

DB_USER={username}
DB_PASSWORD={user_password}
DB_HOST=localhost
DB_PORT=3306
DB_NAME={database_name}
GEMINI_API_KEY={gemini_key}

## Installation 

Step-by-step instructions to reproduce your project results.
1. Clone Github repository to local machine and open the directory
2. Install dependencies by running the following command in the terminal:
   npm install
3. Build the database and seed data by running the following commands in the Node_API directory:
   node node_data_ingestion.mjs
4. Start the node.js web server by running the following commands in the Node_API directory:
   node server.mjs
5. Open a web browser and go to this url:
   http://localhost:3000
6. Upload a csv/xlsx file to the website. Here is a link to obtain EPA data
   https://campd.epa.gov/data/custom-data-download
   
## Contribution
This project was developed by Lisa Hendricks and James Roberts for Dr. Xia's 396-002 Intermediate Software Project class. Each team member's contribution has been logged within our GitHub. Attached is the link to our project GitHub:

    https://github.com/JimboManiaa/EPA-CS-396-James-and-Lisa-
