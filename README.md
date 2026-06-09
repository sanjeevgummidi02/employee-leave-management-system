# Employee Leave Management System

## Project Overview

Employee Leave Management System developed using SAP RAP (RESTful Application Programming Model).

The application enables employees to submit leave requests and allows managers to review, approve, or reject those requests through a Fiori-based user interface.

## Features

* Create Employee Records
* Submit Leave Requests
* View Leave History
* Approve Leave Requests
* Reject Leave Requests
* Track Leave Status (Pending, Approved, Rejected)
* Manager Approval Workflow

## Technologies Used

* SAP RAP
* CDS Views
* Behavior Definitions
* Fiori Elements
* OData Services
* Metadata Extensions

## Business Flow

Employee Creation
→ Employee Submits Leave Request
→ Leave Status Set to Pending
→ Manager Reviews Request
→ Approve / Reject Leave Request
→ Leave Status Updated
→ Employee Views Final Status

## Data Model

Employee (Parent Entity)
→ Leave Request (Child Entity)

One Employee can have multiple Leave Requests.

## RAP Components Used

* Interface CDS Views
* Projection CDS Views
* Behavior Definitions
* Behavior Implementation Class
* Service Definition
* Service Binding
* Metadata Extensions

## Outcome

The application streamlines the leave approval process, maintains leave records, and provides transparency between employees and managers regarding leave requests and their approval status.
