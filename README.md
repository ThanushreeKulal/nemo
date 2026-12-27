# Nemo – Campus Lost and Found Application

## Project Overview

Nemo is a web-based Lost and Found application developed using Python and Flask. It helps students report lost belongings, report found items, and connect with people who may have lost or found their belongings.

The application provides an organized platform to manage lost and found records within a campus community.

## Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Configuration](#configuration)
- [How to Use](#how-to-use)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [License](#license)

## Features

- Report Lost Items: Users can report belongings they have lost.
- Report Found Items: Users can report belongings they have found.
- Search and Filtering: Search for items and filter them based on type and category.
- Item Categories: Organize items into categories such as Electronics, ID and Cards, Keys, Books and Notes, Bags, Clothing and Other.
- Item Details: View detailed information about an item, including its description, location and date.
- Claim Messages: Users can send messages if they believe an item belongs to them.
- Secret Code Access: Reporters can use a secret code to access messages related to their reports.
- Privacy Protection: Reporters' contact information is not publicly displayed.
- Admin Dashboard: Administrators can securely access and manage reported items.
- CSV Export: Administrators can download item records in CSV format.
- Item Management: Administrators can view and delete reported item records.

## Technologies Used

- Python
- Flask
- HTML, CSS 
- SQLite
- SQL

## Installation

### Requirements

- Python 3.10 or a compatible newer version
- pip (Python package installer)
- Git (optional, for cloning the repository)

### Step 1: Clone the Repository
```
git clone https://github.com/ThanushreeKulal/nemo.git
```
Navigate into the project folder:
```
cd nemo
```
### Step 2: Create a Virtual Environment
```
python -m venv .venv
```
Activate the virtual environment on Windows:
```
.venv\Scripts\Activate
```
### Step 3: Install Dependencies
```
pip install -r requirements.txt
```
### Step 4: Configure Environment Variables

Create a ".env" file by copying the example configuration:
```
Copy-Item .env.example .env
```
Update the values in the ".env" file according to your local configuration.

### Step 5: Initialize the Database

To create the database and load sample records, run:
```
python setup_db.py --sample
```
### Step 6: Run the Application
```
python run.py
```
Open the following address in your web browser:

http://127.0.0.1:5050

The Nemo application should now be running locally.

## Configuration

The application uses environment variables for configuration.

Variable| Description| Default|
|---|---|---|
SECRET_KEY| Secret key used by the application| Configure in ".env"|
|---|---|---|
ADMIN_PIN| PIN used to access the admin dashboard| Configure in ".env"|
|---|---|---|
PORT| Port on which the Flask application runs| 5050|
|---|---|---|
HIDE_AFTER_DAYS| Number of days after which older items are hidden| 30|

Important: Never upload your ".env" file or expose secret configuration values publicly. Use ".env.example" as the template.

## How to Use

### For Users

1. Open the Nemo homepage.
2. Browse the available lost and found items.
3. Use the search box and filters to find specific items.
4. Click an item to view its details.
5. If you recognize an item, use the claim message form to contact its reporter.
6. To report an item, select either I lost something or I found something.
7. Enter the item name, category, location, date, description and contact information.
8. Submit the report.

### For Administrators

1. Open the Admin page.
2. Enter the administrator PIN.
3. Log in to access the dashboard.
4. View reported lost and found items.
5. Check reporter contact information and message counts.
6. Export item records as a CSV file.
7. Delete item records when necessary.
8. Log out after completing administrative tasks.

## Project Structure
```
nemo/
├── app/
│   ├── items.py
│   ├── matcher.py
│   ├── admin.py
│   └── schema.sql
├── data/
│   └── sample_items.csv
├── tests/
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
├── run.py
├── setup_db.py
```

## Screenshots

Screenshots of the running application:

### Homepage

![Nemo Homepage](homepage.png)

### Item Details

![Item Details](item_detail.png)

### Report Item

![Report Item](report_item.png)

### Admin Dashboard

![Admin Dashboard](admin_dashboard.png)

## License

This project is distributed under the Apache License 2.0. Refer to the LICENSE file for details.
