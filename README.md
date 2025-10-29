# Machine-Learning-Operations
# Overview
This project is part of the Udacity Azure ML Nanodegree learning path.
In this project, we will work with the Bank Marketing dataset and use Azure Machine Learning Studio to configure a cloud-based machine learning production model, deploy it, and consume via a web api. We will also create, publish, and consume a pipeline via a notebook.

## Dataset
[Bankmarketing Train / Val](https://raw.githubusercontent.com/selva86/datasets/refs/heads/master/bank_marketing_train.csv)
[Bankmarketing Test](https://raw.githubusercontent.com/selva86/datasets/refs/heads/master/bank_marketing_test.csv)
The classification goal is to predict if the client will subscribe (yes/no) to a term deposit (variable y).

## Architectural Diagram
```plantuml
@startuml
skinparam rectangle {
    BackgroundColor #EAF2F8
    BorderColor #2E86C1
    FontColor #1B4F72
}

title AutoML Architecturdiagram

rectangle "Input Data Train\n(Train CSV via URL)" as InputTrain
rectangle "Input Data Test\n(Test CSV via URL)" as InputTest
rectangle "AutoML via ML Studio\n(Data-preparation, Training)" as AutoML
rectangle "AutoML via Notebook\n(Data-preparation, Training)" as AutoMLNotebook
rectangle "Pipeline\n(Pipeline object)" as Pipeline
rectangle "Pipeline Endpoint\n(REST API)" as PipelineEndpoint
rectangle "ML Model Pool\n(Trained models)" as Modelpool
rectangle "Best ML Model\n(Best model)" as Model
rectangle "Endpoint\n(REST API)" as Endpoint
rectangle "Consume\n(Azure Py SDK)" as PyScriptConsume


InputTrain --> AutoML : Download Data
AutoML --> Modelpool : ML training
InputTrain --> AutoMLNotebook : Download Data
InputTest --> AutoMLNotebook : Download Data
AutoMLNotebook --> Modelpool : ML training
AutoMLNotebook --> Pipeline : Create pipeline
AutoMLNotebook <--> PipelineEndpoint: Create and use pipeline endpoint
Modelpool --> Model : Select best model based on KPI
Model --> Endpoint : Deploy web service
PyScriptConsume <--> Endpoint: Predict

@enduml
```
(if markdown planuml rendering is supported this image is not needed)
![image](Arch_overview.png)

## Key Steps
We have used the following steps in the project

### 1. Authentication
For the continuous flow of operations, authentication should not require human interaction. 
Creation of Service Principal:
![image](ServicePrincipal_created_az.png)
Add role to SPN via az cli:
![image](ServicePrincipalOwner.PNG)
Final Check in azure portal:
![image](ServicePrincipal_created.png)


### 2. Automated ML Experiment
AutoML is the process of automating the task of machine learning model development. Using this feature, you can predict the best ML model, and its hyperparameters.

For this experiment in Azure ML Studio we train a model using the on the bank marketing dataset with Automated ML, we create a new compute cluster, and run the AutoML experiment.
Uploaded bank marketing dataset:
![image](Bankmarketing_Dataset_created.png)
Settings bank marketing AutoML job:
![image](bankmarketing_experiment.png) 

Completed AutoML run
![image](Bankmarketing_Job_complete.png)

### 3. Deploy the best model
After the dataset has been trained with AutoML we deploy the best model in a web service, using Azure Container Instance (ACI) and authentication:
Best modell:
![image](BestModell.png)
Deployed Endpoint:
![image](Endpoint_deployed_no_appl_insights.png)

### 4. Enable logging
Application Insights is used to detect anomalies, visualize performance, etc. It can be enabled before or after a deployment, but for this experiment, we enable it after via Azure Python SDK:
![image](Endpoint_deployed_with_appl_insights.png)

With the python sdk we can check also the logs from the deployed endpoint:
![image](logs_endpoint.png)

### 5. Swagger Documentation
Swagger is a tool that helps build, document, and consume RESTful web services. Through it, we get to know what types of HTTP requests that an API can consume(POST, GET).

Localhost port 9005 is used to display the Swagger page + run serve.py so that the contents of swagger.json can be consumed locally by Swagger.
![image](Swagger_api_browser.png)

### 6. Consume model endpoints
Consumption of a deployed service is done via an HTTP API via the py script endpoint.py
![image](predict_on_endpoint.png)

### 7. Benchmark the Endpoint
Benchmark the endpoint using Apache benchmark cli tool ab.exe within the script benchmark.sh (needs to be adapted with real endpoint adress and primary key of endpoint)

Running the benchmark.sh file:
![image](benchmark_report.png)

### 8. Create and publish a pipeline
**Part 1: Create a pipeline with AutoML steps via a Azure ML Studio Notebook**
A machine learning pipeline is meant for automating the machine learning workflow. In this project, we will use the Python SDK to create a pipeline with AutoML steps.

**Part 2: Publish the pipeline**
Publishing a pipeline is the process of making a pipeline publicly available., In this part, we will publish the created pipeline using a combination of Azure ML studio and the Python SDK.

**Part 3: Consume the pipeline**
In this section, we will consume a pipeline using the Azure Python SDK by sending a post request to the endpoint. The post request will trigger the pipeline and schedule an Automated ML experiment.

#### 1. run all steps in uploaded notebook
![image](Notebook_step_run.png)
#### 2. a pipeline is created
![image](Pipeline_created_by_notebook.png)
#### 3. pipeline is executed
![image](ml_experiment_1_pipeline_run.png)
#### 4. a pipeline endpoint is created
![image](Pipeline_Endpoints_overview.png)
![image](Pipeline_endpoint_deployed.png)
#### 5. Pipeline endpoint is used to create a pipeline run job
![image](Pipeline_Endpoint_run.png)


## Screen Recording
A screencast of the whole project: https://youtu.be/j42HC2dvqjs

## Improvements of the project in the future
- update notebook code to python >=3.10 and compatible azure sdk usage 
- Use a Parallel Run Step in a pipeline
- Use of python script run step in a pipeline in an exercise
- Add some helping notes if Apache Benchmark tooling is not available on local PC
    - how to install it in WIN WSL2 / WIN11 without adminrights
- Add an exercise to trigger the pipeline via Github actions
- Add a more complex datasourse like an SQL / non-SQL DB as datasourse