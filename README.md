Author: Dan Justin C. Ferrer

Project Title: Student API

Description:
This project is a simple Laravel CRUD API application that demonstrates how API requests work using routes and controllers. It includes API endpoints for retrieving, inserting, updating, and deleting student records from the database using Postman.

Setup 101
1. Clone or download this repository and open the project folder in VS Code.
2. Install the following:
Laravel Herd
Composer
Postman
SQLite Viewer Extension (VS Code)
3. Inside the project directory, run:
composer install
4. Copy the .env.example file and rename it to .env, then configure the database settings.
5. Generate the application key:
php artisan key:generate
6. Run the database migrations:
php artisan migrate
7. Start the Laravel development server:
php artisan serve
8. Open the following URL in your browser to display the student API data:
http://127.0.0.1:8000/api/students

Testing with Postman

Retrieve all student data:
GET http://127.0.0.1:8000/api/students

Retrieve a specific student record:
GET http://127.0.0.1:8000/api/students/1

Replace 1 with the desired student ID.

Add a new student:
POST http://127.0.0.1:8000/api/students

Body → raw → JSON

{
  "name": "Dan",
  "course": "BSIT",
  "age": 22
}

Update a student:
PUT http://127.0.0.1:8000/api/students/1

Delete a student:
DELETE http://127.0.0.1:8000/api/students/1

Demo Tutorial
https://drive.google.com/drive/folders/1tlwZGwluN-tOqMOGDK2STzzHple51gqz
