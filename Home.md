Welcome to the api-symfony3-skeleton wiki!
after cloning the project:
    -composer update
    -generate the SSH key
        $ mkdir -p var/jwt # For Symfony3+, no need of the -p option
        $ openssl genrsa -out config/jwt/private.pem -aes256 4096
        $ openssl rsa -pubout -in config/jwt/private.pem -out config/jwt/public.pem
    -change lexik_jwt_authentication.pass_phrase in config.yml
    -update database
        php bin/console doctrine:database:create
        php bin/console doctrine:schema:update --force
