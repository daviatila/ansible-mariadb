- name: Configurar MariaDB - versão final
  hosts: localhost
  become: yes

  vars:
    db_name: meu_banco
    db_user: usuario
    db_password: senha123

  tasks:
    - name: Instalar MariaDB
      yum:
        name: mariadb-server
        state: present

    - name: Iniciar MariaDB manualmente
      command: mysqld_safe --datadir=/var/lib/mysql &

    - name: Aguardar inicialização do banco
      pause:
        seconds: 5

    - name: Criar banco de dados
      command: mysql -u root -e "CREATE DATABASE IF NOT EXISTS {{ db_name }};"

    - name: Criar usuário do banco
      command: mysql -u root -e "CREATE USER IF NOT EXISTS '{{ db_user }}'@'localhost' IDENTIFIED BY '{{ db_password }}';"

    - name: Conceder privilégios ao usuário
      command: mysql -u root -e "GRANT ALL PRIVILEGES ON {{ db_name }}.* TO '{{ db_user }}'@'localhost'; FLUSH PRIVILEGES;"

    - name: Verificar bancos criados
      command: mysql -u root -e "SHOW DATABASES;"
      register: resultado

    - name: Exibir resultado
      debug:
        var: resultado.stdout
