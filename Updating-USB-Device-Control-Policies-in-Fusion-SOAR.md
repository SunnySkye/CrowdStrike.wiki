# Introduction
This article is designed to serve as a technical specification document that captures the exact methodology used to create the connections required to use Device Control functions from within Fusion SOAR.
While this is a specific function to focus on, it serves as a methodology that can be replicated to introduce other functions that exist within the Falcon API to Fusion SOAR workflows.

# Requirements
## CrowdStrike
* CrowdStrike Falcon Fusion SOAR Read/Write Access
* CrowdStrike Falcon Foundry Read/Write Access
* Licensing for CrowdStrike Falcon Foundry – allowing creation of at least 1 app.
* Optional: CrowdStrike Falcon API OpenAPI Specification JSON Document
* Optional: CrowdStrike Development Environment

## General
* Optional: Python3 for filtering OpenAPI Specifications

# Preparing the Falcon OpenAPI Specification for Foundry
## Purpose
The OpenAPI specification document for CrowdStrike contains over 900 functions. Without adjustment, Falcon Foundry fails to ingest the document.
There are two approaches to resolving this.

## Approach 1

You could manually configure the API without the use of the OpenAPI specification document. This means you will be configuring each part of the API integration manually.
This is an acceptable method to use if you’re only planning on using one or two different functions within your integration.

## Approach 2

Using the Python script found in this repo, you can split the OpenAPI specification document down into separate spec files based on each defined endpoint in that specification.
So instead of having one big specification document, you have over 30 smaller spec files, one for each endpoint.

