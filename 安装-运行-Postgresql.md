1 运行
```sh
pacman -S postgres
mkdir /var/lib/postgres
useradd postgres
chown postgres -R /var/lib/postgres
chgrp postgres -R /var/lib/postgres
chmod 755 -R /var/lib/postgres
su postgres
cd /var/lib/postgres
initdb -D /var/lib/postgres/data
# 以 postgres 运行
postgres --config-file=/var/lib/postgres/data/postgresql.conf  -D /var/lib/postgres/data/
# 其它用户运行
su - postgres -c 'postgres --config-file=/var/lib/postgres/data/postgresql.conf  -D /var/lib/postgres/data/'
```
2 创建用户和数据库
```slh
root> su postgres
postgres> createuser root  # dropuser root
postgres> createdb   root  # dropdb root
postgres> ctrl+D
root> psql
```