# Car Smuggling Detection System

Registers vehicles and drivers and verifies a car from its code.

## Features

- Register car and driver details
- Generate barcodes and QR codes for registered cars
- Public page for checking whether a car is registered

## Built with

- PHP
- MySQL (MySQLi)
- PHP QR Code
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Car_Smuggling_Detection.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`.
4. Create a MySQL database named `car_smuggling_detection` and import `sql/car_smuggling_detection.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Car_Smuggling_Detection/`.

## Database tables

`driver`, `login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
