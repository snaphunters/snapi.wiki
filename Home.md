# Snapi

## About Snaphunt

Snaphunt is a predictive hiring platform that finds and matches talent to jobs for a skill and personality fit. They help people find jobs they love and companies hire employees who stay longer.

## Objectives

Create a content management system for a new Help Center module that will enable Snaphunt users to quickly find detailed explanations of the platform’s features. 

The purpose of the Help Center Management Tool (HCMT) is to facilitate **content creators** in creating standardized content and make this content available to **content consumers** in the same standardized format as it was created. 

## Project components

The Snapi project consists of three parts:

- Snapi (short for Snaphunt API)
- Reader
- Editor

### Snapi 

A RESTful API service that is able to serve both content creators and content consumers resources for the Help Center.

This service must be able to limit access to its API given the types of users accessing its endpoints. In general, content consumers should have read-only access to these resources, while content creators should have the ability to read, add, edit, and remove resources where necessary. 

### Reader 

User: content consumer

The purpose of this application is to demonstrate how we can consume the API from Snapi. It is a frontend application built in React. This application simulates how data can be retrieved from JSON format and presented in HTML with rich text formatting.

This application should only have `GET` access to the resource endpoints.

### Editor

User: content creator

This is a frontend application with a rich text editor that allows editors to read, add, edit, and remove content which will be consumed by readers. 

We may use the [CKEditor](https://ckeditor.com/) WYSIWYG component for rich text editing. 

This application should have `GET`, `POST`, `PATCH`, and `DELETE` access to the resource endpoints.