1. Clone docker repoitory
`git clone git@bitbucket.org:dafiti/docker-dafiti.git`

2. Remove `extra-hosts` block at `docker-compose.yml` file

```
extra_hosts:
        - bob.kanui.com.br:bob.kanui.com.br
        - bob-bulbasaur.kanui.net.br:bob-bulbasaur.kanui.net.br
        - bob.tricae.com.br:bob.tricae.com.br
``` 

3. Run Instalation build into `docker-dafiti/` folder

```./env.sh install```

4. Run `composer install` into `alice/` and `bob/` folders

5. Deploy e Install Gulp
```./env.sh gulp install && ./env.sh gulp deploy```

6. Drop and create database `bob_brazil` from `dafiti_database` container. Import Database Bob and Freight again
```
tar -xzOf /path/to/file.tar.gz | mysql -uroot -proot --host=127.0.0.1 bob_brazil
```