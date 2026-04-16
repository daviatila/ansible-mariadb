- name: Configurar MariaDB
  hosts: localhost
  become: yes

  tasks:
    - name: Instalar MariaDB
      yum:
        name: mariadb-server
        state: present

    - name: Iniciar MariaDB
      command: mysqld_safe --datadir=/var/lib/mysql &

    - name: Criar banco de dados
      command: mysql -u root -e "CREATE DATABASE meu_banco;"

    - name: Criar usuário
      command: mysql -u root -e "CREATE USER 'usuario'@'localhost' IDENTIFIED BY 'senha123';"

    - name: Conceder privilégios
      command: mysql -u root -e "GRANT ALL PRIVILEGES ON meu_banco.* TO 'usuario'@'localhost'; FLUSH PRIVILEGES;"
