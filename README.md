# WordPress — Tomás Faria

Engenharia de Software — Ficha 6  
Aluno: LETI-129802

Site com o meu currículo, executado com Docker Compose.

## Componentes
- WordPress: site e gestão de conteúdos.
- MySQL: base de dados.
- phpMyAdmin: administração da base de dados.

## Executar
Na pasta do projeto:

```powershell
docker compose up -d
```

O ficheiro .env deve conter as variáveis MYSQL_ROOT_PASSWORD,
MYSQL_USER e MYSQL_PASSWORD, conforme o ficheiro fornecido no Moodle.

## Acessos
- Site: http://localhost — porta 80
- Administração: http://localhost/wp-admin/
- Utilizador WordPress: tomas129802
- Password WordPress: Xy@tR4Wtb3MwtNZB0K
- phpMyAdmin: http://localhost:8081 — porta 8081

As credenciais indicadas destinam-se apenas a esta instalação académica local.

## Dados
- db/backup.sql: exportação da base de dados com o CV.
- wp-content/: temas, plugins e uploads.

Numa instalação nova, com o volume MySQL vazio, o backup é
importado automaticamente durante o primeiro arranque.