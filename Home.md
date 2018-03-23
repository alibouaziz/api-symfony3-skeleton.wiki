Welcome to the api-symfony3-skeleton wiki!<br>
after cloning the project:<br>
    -composer update<br>
    -generate the SSH key<br>
        $ mkdir -p var/jwt # For Symfony3+, no need of the -p option<br>
        $ openssl genrsa -out config/jwt/private.pem -aes256 4096<br>
        $ openssl rsa -pubout -in config/jwt/private.pem -out config/jwt/public.pem<br>
    -change lexik_jwt_authentication.pass_phrase in config.yml<br>
    -update database<br>
        php bin/console doctrine:database:create<br>
        php bin/console doctrine:schema:update --force<br>
