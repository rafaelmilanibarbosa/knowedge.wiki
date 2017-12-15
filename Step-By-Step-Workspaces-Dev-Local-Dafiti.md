* Clone docker repoitory
`git clone git@bitbucket.org:dafiti/docker-dafiti.git`

* Remove `extra-hosts` block at `docker-compose.yml` file

```
extra_hosts:
        - bob.kanui.com.br:bob.kanui.com.br
        - bob-bulbasaur.kanui.net.br:bob-bulbasaur.kanui.net.br
        - bob.tricae.com.br:bob.tricae.com.br
``` 

* Run Instalation build into `docker-dafiti/` folder

```./env.sh install```