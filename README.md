
# User Profile Card Generator

## Project Description
A web application that collects user details and generates a formatted profile card using Flask, HTML, CSS, and JavaScript.

## Features
- User name, bio, and image URL form.
- Sends data to Flask using a POST request.
- Validates required fields.
- Checks bio length (maximum 200 characters).
- Accepts only HTTPS image URLs.
- Displays clear error messages for invalid input.
- Safely displays user text using textContent.

## Technologies Used
- Python
- Flask
- HTML
- CSS
- JavaScript

## Installation and Setup

1. Clone the repository.
2. Install dependencies:

   pip install -r requirements.txt

3. Run the application:

   python app.py

4. Open this URL in your browser:

   http://127.0.0.1:5000

## API Endpoint
POST /profile

Accepts JSON data containing:
- name
- bio
- image_url

Returns profile details as JSON.

## Validation
- All fields are required.
- Bio must not exceed 200 characters.
- Image URL must start with https://.
- Invalid input returns HTTP 400.

## Screenshots
Screenshots of valid and invalid submissions are included in the screenshots folder.


