# Student Admission Management System

## Overview

Student Admission Management System is a Salesforce-based application designed to streamline the student registration and admission approval process. The system automates eligibility evaluation, priority assignment, case creation, and administrative review workflows using Salesforce platform capabilities.

## Features

* Student Registration Management
* Contact Information Management
* Eligibility Score Calculation
* Automated Priority Assignment
* Case Creation and Queue Assignment
* Approval and Rejection Workflow
* Administrative Review Process
* Workflow Automation using Apex Triggers

## Business Workflow

1. Student submits a registration request.
2. Registration details are stored in Salesforce custom objects.
3. Eligibility score is calculated based on:

   * Family income
   * Academic performance
   * Parent status
4. Priority is automatically assigned using metadata-driven rules.
5. A Case record is created and assigned to the Admin Queue.
6. Administrators review applications.
7. Applications are approved or rejected according to business rules.
8. Higher-priority registrations are processed before lower-priority registrations.

## Salesforce Concepts Used

* Custom Objects
* Custom Metadata Types
* Apex Triggers
* Salesforce Cases
* Queues
* Lookup Relationships
* Validation Rules
* Workflow Automation
* Lightning Pages

## Key Functionalities

### Eligibility Score Calculation

The system calculates eligibility scores based on academic performance, family income, and family background.

### Priority Management

Applications are automatically prioritized using configurable metadata mappings.

### Case Automation

Whenever a new registration is created, a Salesforce Case is automatically generated and assigned to the Admin Queue for further processing.

### Approval Workflow

Only authorized queue members can process and close admission cases after updating the registration status.

## Learning Outcomes

* Understanding Salesforce CRM fundamentals
* Working with Apex Triggers and automation
* Implementing business workflows on Salesforce
* Managing custom objects and relationships
* Building scalable approval processes
* Exploring Service Cloud concepts through case management

## Technology Stack

* Salesforce Platform
* Apex
* Lightning Experience
* Custom Objects
* Custom Metadata Types
* Salesforce Cases
* SOQL
* Validation Rules
