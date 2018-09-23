# Running the tests

For now we only find it nessesary to write automated tests for the backend.

## Unit & Feature Tests (Backend)

The unit & feature tests, which are written in the test framework PHPUnit, tests if all the components of the program works as expected.

To run the tests you must first make sure to be in the backend folder:
```
cd backend
```

Then you can run phpunit directly from the composer installation folder.
```
./vendor/bin/phpunit
```

## Coding style tests

This project follows a slightly modified version the [PSR-2](https://www.php-fig.org/psr/psr-2/) ruleset.
We use [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) that all our code follows our coding guidelines.

Use this command to make sure any modifications follows our coding style guidelines.
```
./vendor/bin/phpcs --standard=ruleset.xml app tests
```