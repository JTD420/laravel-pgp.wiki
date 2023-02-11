# Laravel-PGP

Welcome to the laravel-pgp wiki! This package provides a convenient way for Laravel users to add PGP encryption and decryption functionality to their projects, with the added bonus of default scaffolding for a chat interface.

## Installation

You can require the package via composer:
`composer require jtd420/laravel-pgp`

### Installing the package

To install the package into your Laravel application, you need to require it using composer and run the following Artisan command:
```
php artisan PGP::install blade
```

If you prefer a dark theme, the following command can be run instead with the `--dark` option:
```
php artisan PGP::install blade --dark
```

## Usage

This package includes the PGPController class located at `App/Http/Controllers/PGPController` for users who want to understand the inner workings of the package and possibly modify it. However, if all you want is the default encrypted messaging functionality, there's no need for any additional setup. The package provides sensible defaults for easy use, as well as being highly customizable for those who want to extend it.

To use the class and its methods, it must be imported into a controller and instantiated:
```php
use App\Http\Controllers\PGPController;
$controller = new PGPController();
```

### Generating a Keypair
The `generate_keypair` method generates a public/private keypair and returns both the public and private key as enarmoured PGP keys.
```php
$keypair = $controller->generate_keypair('Name', 'email@email.com', 'RealSecurePassPhrase');
$public_key = $keypair['public_key'];
$private_key = $keypair['private_key'];
```

### Encrypting a Message
The `encrypt` method takes a public key and a message and returns an encrypted enarmoured PGP message.
```php
$encrypted_message = $controller->encrypt($public_key, 'secret message');
```

### Decrypting a Message
The `decrypt` method takes a private key, encrypted message and passphrase and returns either the decrypted message or a json error if decryption fails.
```php
$decrypted_message = $controller->decrypt($private_key, $encrypted_message, 'RealSecurePassPhrase');
```


## Contributions

Contributions are welcome! If you have any ideas on how to improve the package or have found a bug, please open an issue. If you would like to contribute code, please submit a pull request.

## License

The package is open-source and licensed under the [MIT license](LICENSE.md).





