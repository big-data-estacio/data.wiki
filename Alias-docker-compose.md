# Alias para alguns comandos comuns no docker-compose

## Aonde colocar esses códigos?
Se você possui MAC, provavelmente no arquivo ~/.zshrc.

Se você possui Linux, provavelmente ~/.bashrc.

Se você possui Windows, [clique aqui](https://www.ubuntu.com/engage/developer-desktop?utm_source=takeover&utm_campaign=FY19_IOT_Desktop_Whitepaper_Developer)

````
alias dockerup='docker-sync-stack start'
alias workspace='docker-compose exec --user=laradock workspace bash'
alias dockerstop='docker stop $(docker ps -a -q)'
alias dockermysql='docker-compose exec mysql mysql -udefault -psecret default' # conecta no mysql
alias dockermysqldump='docker-compose exec mysql sh -c "mysqldump -udefault -psecret default > /docker-entrypoint-initdb.d/createdb.sql"'
alias dockermysqlimport='docker-compose exec mysql sh -c "mysql -uroot -proot default < /docker-entrypoint-initdb.d/createdb.sql"'
alias dockerclean='docker container prune -f ; docker volume prune -f'
````