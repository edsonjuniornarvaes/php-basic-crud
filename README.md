# PHP Basic CRUD — Cadastro Social

CRUD simples em PHP puro (sem framework, sem Composer) para cadastro de
pessoas físicas e jurídicas, com MySQL via PDO e interface em Bootstrap 4.
Projeto de estudo (2020).

## Stack

- PHP (procedural, páginas `.php`) + PDO/MySQL
- Bootstrap 4.1.3 vendorizado em `css/bootstrap.css` e `js/bootstrap.js`
  (+ `css/style.css` próprio) — sem gerenciador de pacotes
- Banco: `bd_social.sql` com as tabelas `pessoa_fisica`
  (cpf, nome, rg, sexo, dt_nascimento, endereco, telefone, celular) e
  `pessoa_juridica` (cnpj, razao_social, nome_fantasia, inscricao_estadual,
  dt_fundacao, endereco, telefone, celular), com dados de exemplo

## Como rodar

Pré-requisitos: PHP com `pdo_mysql` e um MySQL/MariaDB (ex.: XAMPP/LAMP ou Docker).

```bash
mysql -u root -p < bd_social.sql     # cria banco/tabelas e exemplos
# ajuste host/banco/usuário/senha em conn/conn.php para o seu ambiente
php -S localhost:8000                # ou sirva a pasta no Apache
# abra http://localhost:8000/dashboard.php
```

Não versione credenciais reais em `conn/conn.php`.

## Estrutura

```
dashboard.php     tela inicial / navegação
home.php          roteia por ?op=add|list&pg=fisica|juridica
add/              formulários de cadastro (fisica.php, juridica.php)
list/             listagens (fisica.php, juridica.php)
save/             gravação (insert/update) (fisica.php, juridica.php)
delete/           exclusão (fisica.php, juridica.php)
conn/conn.php     conexão PDO com o MySQL
bd_social.sql     schema + dados de exemplo
css/ js/ images/  Bootstrap vendorizado, estilo próprio e prints
```

## Status e plano de atualização

- **Status:** arquivado/estudo; último commit de código em 2020. Sem testes.
- **Dependências não atualizadas nesta revisão (2026-12):** não há
  Composer/npm — o Bootstrap é vendorizado (4.1.3, de 2018) e o ambiente de
  revisão não tinha PHP para validar uma troca. Plano se for retomado:
  1. Bootstrap 4.1.3 → 5.x (revisar classes/atributos `data-*` nas páginas)
     ou servir via CDN com SRI, removendo os arquivos vendorizados.
  2. Mover credenciais de `conn/conn.php` para variáveis de ambiente e
     adicionar `.env.example`; revisar todas as queries para prepared
     statements e escapar saídas HTML.
  3. Rodar em PHP 8.3 validando warnings/deprecations, e adicionar testes
     mínimos (PHPUnit) + CI.
