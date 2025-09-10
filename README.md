# Title 
RPA Solution for KYC Data Submission to Cloud CRM Systems

## Project Description
This RPA project automates the end-to-end workflow of capturing and integrating customer data from account opening and KYC documents into Cogmento CRM using UiPath, Machine Learning models, and RESTful APIs. It leverages UiPath’s Document Understanding framework to intelligently extract structured data from semi-structured documents like scanned forms or PDFs.

The extracted information is then validated using business rules and processed through a secure API integration. Using Cogmento's RESTful API, the automation authenticates, formats, and posts the extracted customer data — including personal information and addresses — into the CRM system. This reduces manual effort, improves accuracy, and ensures faster onboarding for new customers.

The integration also supports dynamic handling of multiple documents, intelligent field mapping using ML classifiers, and robust error logging for failed API calls or invalid data.

## 🎯 Project Objectives

✅ Automate the extraction of user details from Excel-based KYC and account opening forms.

✅ Authenticate with Cogmento CRM and retrieve an access_token securely.

✅ Post customer data (including addresses) to Cogmento using its Swagger-documented API.

✅ Handle and log API responses to track successful and failed record creations.

✅ Create a reusable and scalable workflow for bulk uploads or scheduled automation.
## Key Technologies in Use:

- UiPath Document Understanding: For intelligent OCR and ML-based data extraction

- UiPath HTTP Request Activities: For REST API integration with Cogmento

- Machine Learning Models: To classify and extract fields from scanned KYC documents

- Excel / PDF Forms: As input data sources

- Cogmento CRM (Swagger API): Target system for storing structured contact data

- JSON & REST: For secure and scalable data transmission

## Process Map
<img width="1263" height="500" alt="image" src="https://github.com/user-attachments/assets/308e8efb-c4ea-461d-b23c-6f5955ecbc5d" />
