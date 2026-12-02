# Trustworthy and Reliable Deep Learning

A Django-based web application for building Trustworthy and Reliable Deep Learning models with user and service provider modules.

## Features

- **Remote User Module** - Register, Login, View Profile, Predict / Test Data
- **Service Provider Module** - Login, View Users, Train Models, View Accuracy & Results
- **Admin Panel** - Manage users, datasets, and model results
- **Dataset Management** - Upload and manage Datasets and Labeled Data
- **Prediction System** - Trustworthy prediction using Deep Learning

## Technologies Used

- Python
- Django
- HTML, CSS, JavaScript
- SQLite / MySQL
- Deep Learning / Machine Learning

## Project Structure

- `Remote_User/` - User side views, models and templates
- `Service_Provider/` - Service provider side logic
- `Template/` - HTML Templates
- `trustworthy_and_reliable_deep_learning/` - Main Django project settings
- `manage.py` - Django management file

## How to Run

1. Clone the repository:
   git clone https://github.com/AbhinayaRangu/Trustworthy-and-Reliable-project.git

2. Go to project folder:
   cd Trustworthy-and-Reliable-project

3. Run migrations:
   python manage.py migrate

4. Start server:
   python manage.py runserver

5. Open in browser:
   http://127.0.0.1:8000/

## Author

Abhinaya Rangu
