<img width="785" height="877" alt="image" src="https://github.com/user-attachments/assets/84a2fd67-1616-4f4c-97e9-4139a47d9b1e" />

# Automatic News Data Extraction using RSS and HTML Tables

## Overview
This project focuses on extracting structured data from the web using Python.  
It demonstrates how to collect news-related and country-level data from public web pages and convert it into a clean CSV file that can be used for analysis.

The project is designed to be simple, practical, and beginner-friendly, while still following real-world data extraction practices.

## What This Project Does
- Fetches data from a live website
- Extracts structured tabular data from HTML pages
- Converts the extracted data into a CSV file
- Handles common issues like HTTP access restrictions

## Technologies Used
- Python
- Pandas
- Requests
- HTML Tables (Wikipedia data source)

## How It Works
1. Sends a request to the target webpage using a browser-like header
2. Reads all available HTML tables from the page
3. Identifies the required table
4. Converts the table into a Pandas DataFrame
5. Saves the data into a CSV file for further use

## Output
The final output is a CSV file containing structured data such as country names, population figures, and related attributes exactly as shown on the webpage.

## Use Cases
- Learning web data extraction
- Practicing data cleaning and analysis
- Preparing datasets for analytics or visualization
- Academic and mini-project submissions

## Challenges Handled
- HTTP 403 access errors
- Multiple tables on a single webpage
- Converting web data into analysis-ready format

## Conclusion
This project demonstrates a clean and reliable approach to web-based data extraction. It shows how raw web content can be transformed into structured datasets that are easy to analyze and reuse.
