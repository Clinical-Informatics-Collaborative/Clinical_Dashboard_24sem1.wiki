# Clinical_Dashboard_24sem1
Welcome to the Clinical Dashboard Wiki.
This project is building with Python and R Shiny.

## Purpose and Goal

This project aims to developing a clinical dashboard utilizing R Shiny, designed display the visualization of a certain clinical database sourced from Redcap. The dashboard offers users the ability to explore the disease of interest, including its distribution across melbourne or Victoria, comparisons of death rates associated with 2 popular medications, as well as analyses of disease prevalence across various variables, including ethnicity and income levels.

RedCap project can be found:
1. [TEST Ischemic heart disease in melbourne](https://redcap.wehi.edu.au/redcap_v14.1.5/ProjectSetup/index.php?pid=658 "TEST Ischemic heart disease in melbourne")          
2. [TEST diabetes in melbourne](https://redcap.wehi.edu.au/redcap_v14.1.5/ProjectSetup/index.php?pid=656 "TEST diabetes in melbourne")        
3. [TEST Non-standard Dataset](https://redcap.wehi.edu.au/redcap_v14.1.5/ProjectSetup/index.php?pid=657 "TEST Non-standard Dataset")         
Please note that throughout the development, all utilized databases are simulated data to ensure privacy and confidentiality.         
_Notice that you need a RedCap account to access these databases._       

## Website Preview
**You can access the Clinical Dashboard Website through this link: [Clinical Dashboard](http://203.101.229.172:3838/redcap-portal/ "Clinical Dashboard").**      
_Notice that this website may expired after 3 months. If you cannot view this website, refer to the following preview for its functions._        

1. Welcome Page:
![Welcome Page Preview](https://github.com/miayokka0926/Clinical_Dashboard_24sem1/blob/main/Picture/Welcome.png "Welcome Page Preview")
By clicking the drop down menu, user are allow to switch between three default example database.

2. Geo-Map and Suburb Info:
![Geo-Map Preview](https://github.com/miayokka0926/Clinical_Dashboard_24sem1/blob/main/Picture/Map.png "Geo-Map Preview")
By hoving on the suburb, user are allow to preview each suburb's info. Once the suburb selected, switch to Local Heatmaps tab and it will show the heatmap for this region.
![Heatmap Preview](https://github.com/miayokka0926/Clinical_Dashboard_24sem1/blob/main/Picture/HM.png "Heatmap Preview")

3. Kaplan-Meier Plot:
![KM Plot Preview](https://github.com/miayokka0926/Clinical_Dashboard_24sem1/blob/main/Picture/KM.png "KM Plot Preview")
The Kaplan-Meier Plot looks at the most popular two medicine in the database.

## Process
![flow chart](https://github.com/miayokka0926/Clinical_Dashboard_24sem1/blob/main/Picture/flowchart.png "flow chart")

## Method and Steps
To achieve this, this project is splited into following steps. The related files are named accordingly. View jupyter notebook and R markdown inside the folder for details.

Completed:

  0. [Generate stimulated data through Synthea](https://github.com/Clinical-Informatics-Collaborative/Clinical_Dashboard_24sem1/tree/main/0.%20data%20generation "Generate stimulated data through Synthea") and modify patients' ethnecity group and address information to suit Australia's situation. (Idealy, users should use their own database. This process is only for developers.)

  1. [Create Redcap project](https://github.com/Clinical-Informatics-Collaborative/Clinical_Dashboard_24sem1/tree/main/1.%20Upload%20file%20to%20Redcap "Create Redcap project"), fit the generated data into redcap upload template and upload to the desired project through API. For merging and uploading data, refer to 1st intake's work [Redcap Upload](https://github.com/Clinical-Informatics-Collaborative/clinical_dashboards/tree/main/Redcap "Redcap Upload"). There are 3 project in total for demostration: 2 standard project and 1 non-standard project (with wrong column name).

  2. [Connect to WEHI R Shiny server](https://github.com/Clinical-Informatics-Collaborative/Clinical_Dashboard_24sem1/tree/main/2.%20Redcap%20to%20Rshiny "Connect to WEHI R Shiny server") and fetch data from Redcap Project using API.

  3. [Using MongoDB](https://github.com/Clinical-Informatics-Collaborative/Clinical_Dashboard_24sem1/tree/main/3.%20External%20Database "Using MongoDB"), establish an intermediary database for faster retrieval of data from the database.

  4. [Build R Shiny](https://github.com/Clinical-Informatics-Collaborative/Clinical_Dashboard_24sem1/tree/main/4.%20R%20shiny "Build R Shiny") UI and Server and launch the website.

## Q&A
  1. **What programming languages / tools should I know in advance in order to understand your work?**    
     For programming languages: Python, R.      
     For technical tools: Synthea, Redcap, MongoDB, Nectar, R Shiny.        
  2. **Where are your technical notes?**      
     [techical notes can be found here](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Clinical%20Dashboards/2024%20Semester%201%20Technical%20notes?csf=1&web=1&e=r9Uw9f  "techical notes can be found here").     
     _Notice that you need a WEHI email to access this folder._     
  3. **Can you explain more about your steps?**     
     Check folders of your interest. There are detailed README.md for every steps and some useful guides to navigate you through the project.       
  4. **Where are your final presentation recording and slides?**         
     You can find the final presentation recording and slides here:
    [presentation slide](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Clinical%20Dashboards/2024%20Clinical%20Dashboard%20final%20presentation%20final.pptx?d=wffa20ab209444ecd91382557e4f4f9da&csf=1&web=1&e=CClSeW "presentation slide")       
     _Notice that you need a WEHI email to access this folder._
  5. **Any suggestion on possible topics for next intake students?**        
     There are some ideas:        
       i. Add more visualization on current tabs/pages or create a new page for new plots.             
       ii. Figure out how to map the non-standard database's field name to standard format.      
       iii. Expand map region to entire Victoria region and ncrease the size of database accordingly.         
       iv. Take user input API and generate customized visualization.         
  6. **Why create project with only 1 disease rather than create a project with multiple disease and build a filter for them on website?**       
     This is because of the nature of the Redcap project. Rather than a hospital-like dataset with multiple disease, Redcap projects usually focus on studying one disease. Thus we change our databases generating process in step 0 Data Generation.
## [Link to final presentation](https://wehieduau-my.sharepoint.com/:v:/r/personal/mosbergen_r_wehi_edu_au/Documents/Recordings/Clinical%20Dashboard-20240515_110528-Meeting%20Recording.mp4?csf=1&web=1&e=BudFJf&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D "Link to final presentation")