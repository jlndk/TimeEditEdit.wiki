These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

The project includes a docker image, which you're encouraged to use. This will make it easier to get started, and eliminate inconsistencies between development machines. It is however up to you if you want to use the docker image or not.

## Prerequisites
* PHP 7.4 or newer

### With Docker
* [Docker](https://docs.docker.com/)
* [Docker Compose](https://docs.docker.com/compose/) (if you want to use the included, and easy to use, way of running the servers.)

### Without docker
Since this project is based on the Laravel framework, you should check the official laravel installation guide for server requirements before you start. [Official Documentation](https://laravel.com/docs/6.x/installation#server-requirements).

#### Additional dependencies
* [Redis](https://redis.io). (Not strictly required, but recommended for improved caching functionality. This is included in our docker setup, but if you for some reason want to stay away from docker, you can setup your own redis server, and edit the .env file accordingly)

# Installation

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

### With docker
Start the local development server
```
docker-compose up -d
```
You can now access the server at http://localhost

### Without docker


Start the development serve:
```
php artisan serve
```

You can now access the server at http://localhost:8000.
Remember to edit the .env with the right address, username and password for redis.