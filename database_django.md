# Colocar o sistema novo (banco de dados) em produção

Criar o _container_ do PostgreSQL
```sh
bastille create sistemascead-sgdb 14.3-RELEASE 10.9.8.22
```

Abrir o arquivo de configuração do _container_
```sh
vi /usr/local/bastille/jails/sistemascead-sgdb/jail.conf
```

Adicionar:
```sh
allow.sysvipc = 1;
```

Reiniciar o _container_ (ou a instalação do postgresql17-server não funcionará):
```sh
bastille restart sistemascead-sgdb
```

Dentro do _container_:
```sh
export ASSUME_ALWAYS_YES=yes
pkg bootstrap
pkg update
pkg install -y postgresql17-server
sysrc postgresql_enable=yes 
/usr/local/etc/rc.d/postgresql initdb
```

Abrir o arquivo de configuração do PostgreSQL
```sh
vi /var/db/postgres/data17/postgresql.conf
```

Mudar listen_adresses  para o IP do _container_:
```conf
listen_addresses = '10.9.8.22'
```

Dar a permissão de acesso ao PostgreSQL para o _container_ que acessará a base de dados:
```sh
vi /var/db/postgres/data17/pg_hba.conf
```

Colocar no fim do arquivo a permissão de acesso dos __containers_ que acessam a base de dados:
```sh
host    all             all             10.9.8.21/32            md5
host    all             all             10.9.8.25/32            md5
```

Script para fazer o dump da base:
```sh
#!/usr/bin/env sh

DB_NAME="sistemascead"
DB_USER="postgres"
BACKUP_DIR="/tmp/bkp"

mkdir -p "$BACKUP_DIR"
ARQ="$BACKUP_DIR/${DB_NAME}-$(date +%H).sql.xz"

/usr/local/bin/pg_dump \
  --username="$DB_USER" \
  --format=plain \
  --no-owner \
  --no-privileges \
  "$DB_NAME" \
  | /usr/bin/xz > "$ARQ"
```

Ainda como o usuário postgres
```sh
crontab -e
```

```conf
0 * * * * /root/bin/bkp > /dev/null 2>&1
```

Iniciar o SGDB e criar usuário. A senha tem que ser a mesma da aplicação!
```sh
/usr/local/etc/rc.d/postgresql start
su - postgres 
psql
CREATE USER sistemascead WITH PASSWORD '<senha>'; 
CREATE DATABASE sistemascead WITH OWNER = sistemascead ENCODING = 'UTF8' TABLESPACE = pg_default LC_COLLATE = 'pt_BR.UTF-8' LC_CTYPE = 'pt_BR.UTF-8' CONNECTION LIMIT = -1 TEMPLATE template0; 
```

Restauração da base de dados
```sh
su - postgres
/usr/bin/xzcat sistemascead.sql.xz | psql -U sistemascead -d sistemascead
```
