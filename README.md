# segeomaps-publico

SeGeoMaps

Sistema de gestão de projetos FTTH para provedores de internet.

Objetivo

Centralizar o planejamento, execução e documentação de redes de fibra óptica FTTH, com controle de projetos, CTOs, cabos, postes, rotas, portas, clientes, equipes, custos e viabilidade técnica.

Proposta do sistema

O SeGeoMaps foi pensado para ajudar provedores de internet a organizar sua expansão FTTH em um mapa inteligente.

Com ele, o provedor poderá visualizar onde está sua rede, quais CTOs estão instaladas, quais portas estão livres, quais cabos foram lançados, qual região tem cobertura e onde ainda existe possibilidade de venda.

Módulos iniciais do MVP

Login e usuários
Dashboard
Cadastro de projetos FTTH
Mapa da rede
Cadastro de CTOs
Controle de portas das CTOs
Rotas de cabos
Viabilidade técnica
Custos por projeto
Equipes e tarefas
Stack inicial sugerida

PHP 8.x
MariaDB
Nginx
Leaflet.js
Bootstrap ou Tailwind CSS
Arquitetura MVC simples
Estrutura do projeto

segeomaps/
├── app/
│   ├── Controllers/
│   ├── Models/
│   ├── Views/
│   ├── Services/
│   └── Middlewares/
├── config/
│   ├── app.php
│   └── database.php
├── database/
│   ├── migrations/
│   └── seeds/
├── docs/
├── public/
│   ├── index.php
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── img/
│   └── uploads/
├── routes/
│   └── web.php
├── storage/
│   ├── logs/
│   ├── cache/
│   └── uploads/
├── .env.example
└── README.md
Ordem recomendada de desenvolvimento

Criar login e autenticação.
Criar dashboard administrativo.
Criar cadastro de projetos FTTH.
Criar mapa com Leaflet.js.
Permitir cadastrar CTO clicando no mapa.
Gerar portas automaticamente para cada CTO.
Criar controle de portas livres, ocupadas, reservadas e com defeito.

Criar cadastro e desenho de rotas de cabos.
Criar consulta de viabilidade técnica.
Criar relatórios e exportações.
Frase comercial

Transforme sua rede FTTH em um mapa inteligente, com controle de CTOs, portas livres, cabos, projetos e viabilidade para venda.
