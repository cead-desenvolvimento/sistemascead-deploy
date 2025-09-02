# Colocar o sistema novo em produção

## Observações
- O _token_ do git e o arquivo `.env` possuem informações sensíveis e não estão no repositório;
- Demanda-se a configuração do nginx deste repositório (_host_ e _container_).

Criar o _container_ do PostgreSQL
```sh
bastille create sistemascead 14.3-RELEASE 10.9.8.21
```

Fazer a ligação da pasta dos documentos do ex-Proceg para o _container_. **Entre no _container_** e crie a pasta:
```sh
mkdir -p /usr/local/www/cead-static/documentos
chown www:www /usr/local/www/cead-static/documentos
```

Saia do _container_ para fazer a ligação:
```sh
vi /usr/local/bastille/jails/sistemascead/fstab
```
```conf
/cead/proceg/documentos /usr/local/bastille/jails/sistemascead/root/usr/local/www/cead-static/documentos nullfs rw 0 0
```

Dentro do _container_:
```sh
export ASSUME_ALWAYS_YES=yes
pkg bootstrap
pkg update
pkg install -y git ghostscript10 libjpeg-turbo nginx postgresql17-client python311 py311-pillow wkhtmltopdf zlib-ng
mkdir -p /usr/local/www/sistemascead
cd /usr/local/www/sistemascead
git clone git@github.com:cead-desenvolvimento/sistemascead-backend.git
git clone git@github.com:cead-desenvolvimento/sistemascead-frontend.git
cd sistemascead-backend
python3.11 -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install -r backend/requirements.txt
```

Abrir o arquivo `/etc/rc.conf`
```sh
vi /etc/rc.conf
```

Adicionar as linhas:
```conf
sistemascead_enable="YES"
nginx_enable="YES"
```

Criar o arquivo `/usr/local/etc/rc.d/sistemascead`
```conf
touch /usr/local/etc/rc.d/sistemascead
chmod +x /usr/local/etc/rc.d/sistemascead
vi /usr/local/etc/rc.d/sistemascead
```

Arquivo `/usr/local/etc/rc.d/sistemascead`
```sh
#!/bin/sh

# PROVIDE: sistemascead
# REQUIRE: LOGIN
# KEYWORD: shutdown

. /etc/rc.subr

name="sistemascead"
rcvar="sistemascead_enable"
pidfile="/var/run/${name}.pid"
logfile="/var/log/${name}.log"

command="/usr/sbin/daemon"
gunicorn_cmd="/usr/local/www/sistemascead/sistemascead-backend/venv/bin/gunicorn"
gunicorn_chdir="/usr/local/www/sistemascead/sistemascead-backend/backend"
gunicorn_bind="127.0.0.1:8000"
gunicorn_workers="3"
gunicorn_module="cead.wsgi:application"

start_precmd="sistemascead_precmd"
command_args="-P ${pidfile} -o ${logfile} ${gunicorn_cmd} --chdir ${gunicorn_chdir} --bind ${gunicorn_bind} --workers ${gunicorn_workers} ${gunicorn_module}"

sistemascead_precmd()
{
    if [ ! -d /var/run ]; then
        mkdir -p /var/run
    fi
}

load_rc_config $name
: ${sistemascead_enable:=NO}

run_rc_command "$1"
```

Criar a configuração para rotacionar o log
```sh
mkdir /usr/local/etc/newsyslog.conf.d
```

Criar o arquivo `/usr/local/etc/newsyslog.conf.d/sistemascead.conf`
```conf
/var/log/sistemascead.log root:wheel 644 52 * $W0 X
```

Criar o arquivo `/usr/local/etc/newsyslog.conf.d/nginx.conf`:
```conf
/var/log/nginx/frontend-access.log 644 52 * $W0 X
/var/log/nginx/frontend-error.log 644 52 * $W0 X
/var/log/nginx/error.log 644 52 * $W0 X
```

Copie o `.env` para `/usr/local/www/sistemascead/sistemascead-backend/backend/cead/` e inicie o sistema
```sh
/usr/local/etc/rc.d/sistemascead start
```

Subir o nginx com os arquivos de configuração certos
```sh
/usr/local/etc/rc.d/nginx start
```
