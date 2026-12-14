# Portal de Notícias — Laravel

Portal de notícias fictício, no formato de um jornal online, desenvolvido durante as aulas do curso Técnico em Informática para Internet (Senac Marília). O objetivo foi praticar o desenvolvimento de um **CRUD completo** e de uma **API REST** com Laravel e MySQL.

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![REST API](https://img.shields.io/badge/API-REST-009688)

## ✨ Funcionalidades

- CRUD completo de notícias (criar, listar, visualizar, editar e excluir)
- Categorias de notícias
- Autenticação de usuários (login e logout) via API
- API REST consumida pelo aplicativo mobile em Flutter

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | PHP 8.2, Laravel 12 |
| Front-end | Blade, Tailwind CSS |
| Banco de dados | MySQL |
| Autenticação da API | Laravel Sanctum |
| Versionamento | Git e GitHub |

## 📱 Projeto relacionado

Aplicativo mobile em Flutter que consome esta API: [app_noticias]((https://github.com/BrunaMiyamoto/app_noticias.git)).

## 🚀 Como executar

Pré-requisitos: PHP 8.2, Composer, Node.js e MySQL.

```bash
git clone https://github.com/BrunaMiyamoto/portal-noticias.git
cd portal-noticias
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Configure o banco no `.env`, depois:

```bash
php artisan migrate
npm run dev
php artisan serve
```

Acesse: http://localhost:8000

## 📖 Documentação da API

### Notícias

| Método | Endpoint | Descrição | Status |
|---|---|---|---|
| GET | `/api/noticias` | Listar todas as notícias | 200 OK |
| GET | `/api/noticias/{id}` | Visualizar notícia pelo ID | 200 OK / 404 Not Found |
| POST | `/api/noticias` | Cadastrar notícia | 201 Created / 422 Unprocessable Entity |
| PUT | `/api/noticias/{id}` | Editar notícia | 200 OK / 404 / 422 |
| DELETE | `/api/noticias/{id}` | Excluir notícia | 200 OK ou 204 No Content / 404 |

**Campos para cadastro e edição (POST e PUT):**

| Campo | Descrição |
|---|---|
| `categoria_id` | Identificador da categoria |
| `titulo` | Título da notícia |
| `resumo` | Resumo da notícia |
| `conteudo` | Conteúdo completo da notícia |
| `imagem` | Imagem da notícia |
| `ativo` | Status da notícia (ativa ou inativa) |
| `usuario_id` | Identificador do usuário |

**Exemplo de requisição — `POST /api/noticias`:**

```json
{
    "categoria_id": 1,
    "titulo": "Nova tecnologia é lançada",
    "resumo": "Conheça as novidades do setor tecnológico.",
    "conteudo": "Conteúdo completo da notícia...",
    "imagem": "noticia.jpg",
    "ativo": true,
    "usuario_id": 1
}
```

### Categorias

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/categorias` | Listar todas as categorias |

### Autenticação

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/login` | Autenticar usuário |
| POST | `/api/logout` | Encerrar sessão de autenticação |

## 📚 O que pratiquei

- Rotas, controllers e views com Blade
- Models, migrations e relacionamentos com Eloquent
- CRUD completo com validação de formulários
- Construção de API REST e autenticação via API
- Integração entre backend Laravel e app mobile Flutter
