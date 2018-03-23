Welcome to the api-symfony3-skeleton wiki!<br>
after cloning the project:<br>
&nbsp;&nbsp;&nbsp;&nbsp;-composer update<br>
&nbsp;&nbsp;&nbsp;&nbsp;-generate the SSH key<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. $ mkdir -p var/jwt # For Symfony3+, no need of the -p option<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. $ openssl genrsa -out config/jwt/private.pem -aes256 4096<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. $ openssl rsa -pubout -in config/jwt/private.pem -out config/jwt/public.pem<br>
&nbsp;&nbsp;&nbsp;&nbsp;-change lexik_jwt_authentication.pass_phrase in config.yml<br>
&nbsp;&nbsp;&nbsp;&nbsp;-update database<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. php bin/console doctrine:database:create<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. php bin/console doctrine:schema:update --force<br>
