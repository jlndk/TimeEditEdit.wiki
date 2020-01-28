These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

## Prerequisites
Since this project is based on the Laravel framework, you should check the official laravel installation guide for server requirements before you start. [Official Documentation](https://laravel.com/docs/6.x/installation#server-requirements)

### Optional Dependencies
Furthermore there are some optional dependencies that will either add features, improve the applications performance or the development/production environment.
* [Docker](https://docs.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) (if you want to use the included, and easy to use, way of running the servers.)
* [Redis](https://redis.io). (Improved caching functionality. This is included in our docker setup, but if you for some reason want to stay away from docker, you can setup your own redis server, and edit the .env file accordingly)

# Installation

This project is build with a micro-service architecture, which means that each part of the application is seperated into smaller programs instead of a monolithic structure.

Clone the repository

    git clone https://github.com/jlndk/TimeEditEdit.git

Switch to the cloned folder

    cd TimeEditEdit

Install all the dependencies using composer

    composer install

Copy the example env file and make the required configuration changes in the .env file

    cp .env.example .env

Generate a new application key

    php artisan key:generate

Start the local development server

    docker-compose up -d

You can now access the server at http://localhost

### Without docker-compose
If you don't want to use Docker you can start a development server this way:
    php artisan serve

You can now access the server at http://localhost:8000.
Remember to edit the .env with the right address, username and password for redis.