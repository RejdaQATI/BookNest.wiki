# Prerequisites
Make sure you have the following installed on your machine before getting started:

- PHP >= 7.4 or higher
- Composer
- Node.js and npm
- MySQL or another compatible database system
- Git to clone repositories

# Backend Installation
Clone this repository to your local machine:
git clone https://github.com/RejdaQATI/BookNest.git
cd BookNest

Install PHP dependencies using Composer:
composer install

Copy the .env.example file to .env and configure your environment variables, such as database connection:
cp .env.example .env

Run the migrations to create the necessary database tables:
php artisan migrate

You can also run the seeding commands to add initial data:
php artisan db:seed

To start the backend, run the Laravel local server:
php artisan serve

The backend will be available at the following address: http://localhost:8000/.