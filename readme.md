# WordPress – CV de Martim Barros

Site WordPress com o meu CV, executado com Docker Compose (Engenharia de Software – Ficha 6, parte C).

## Serviços

| Serviço | Imagem | Porta |
|---|---|---|
| WordPress | wordpress:latest | http://localhost (80) |
| MySQL | mysql:latest | interna (3306) |
| PhpMyAdmin | phpmyadmin:latest | http://localhost:8081 |

## Acesso ao wp-admin

- URL: http://localhost/wp-admin
- Porta: 80
- Utilizador: `admin129873`
- Password: `<a tua senha>`

## Estrutura

    WordPress/
    |-- docker-compose.yml
    |-- db/
    |   `-- backup.sql     <- mysqldump da base de dados
    |-- wp-content/        <- temas, plugins e uploads
    `-- README.md

## Como executar

1. Criar um ficheiro `.env` com `MYSQL_ROOT_PASSWORD`, `MYSQL_USER` e `MYSQL_PASSWORD`.
2. `docker compose up -d`
3. Restaurar a base de dados (Windows):

       cmd /c "docker exec -i wordpress-db-1 mysql -uroot -p<MYSQL_ROOT_PASSWORD> wordpress < db\backup.sql"

4. Abrir http://localhost