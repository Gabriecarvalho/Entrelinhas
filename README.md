# 📚 Entrelinhas

O **Entrelinhas** é um diário de leitura para organizar sua biblioteca e guardar o que cada livro desperta. Cadastre seus livros, acompanhe as páginas lidas e registre sessões, anotações e resenhas em um só lugar.

A aplicação reúne uma interface web em React, uma API REST em Python com FastAPI e um banco de dados MongoDB. Cada livro mantém seu próprio histórico de leitura, para que o progresso e as ideias anotadas possam ser consultados juntos.

## 🎬 Demonstração

> Espaço reservado para o vídeo do projeto em execução. Adicione aqui o vídeo ou um GIF quando estiver gravado.

## Sumário

- [Como o projeto funciona](#como-o-projeto-funciona)
- [Funcionalidades](#funcionalidades)
- [Fluxo de leitura](#fluxo-de-leitura)
- [Como os dados são organizados](#como-os-dados-são-organizados)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Pré-requisitos](#pré-requisitos)
- [Executar com Docker](#executar-com-docker)
- [Executar para desenvolvimento](#executar-para-desenvolvimento)
- [API](#api)

## Como o projeto funciona

> Primeiro contato com o Entrelinhas? Comece por aqui.

Pense no Entrelinhas como uma **estante acompanhada de um diário**: a biblioteca reúne os livros e o diário registra o caminho percorrido em cada leitura.

Na página inicial, você pode consultar um resumo da biblioteca, buscar livros e filtrar a estante por status. Cada livro mostra seu progresso e seus registros mais recentes. Ao abrir o histórico, as sessões de leitura e as resenhas aparecem em ordem cronológica.

### Status de leitura

| Status | O que significa |
|---|---|
| **Quero ler** | Livro cadastrado, mas ainda sem progresso registrado |
| **Lendo** | Leitura em andamento |
| **Concluído** | Livro finalizado |

Ao registrar páginas lidas, o progresso é atualizado automaticamente. O livro passa para **Lendo** quando a leitura começa e para **Concluído** quando chega ao total de páginas. Também é possível marcá-lo como concluído manualmente.

## Funcionalidades

- Cadastrar livros com título, autor, total de páginas e tags.
- Acompanhar a quantidade de livros na biblioteca, leituras em andamento, livros concluídos e páginas lidas.
- Registrar sessões de leitura, com páginas lidas e uma anotação opcional.
- Escrever resenhas e consultar todo o histórico de cada livro.
- Buscar por título, autor, tag ou texto das anotações e resenhas.
- Filtrar a biblioteca por status.
- Manter os livros salvos no MongoDB mesmo depois que a aplicação for encerrada.

## Fluxo de leitura

1. **Cadastre um livro** informando título, autor, total de páginas e, se quiser, tags.
2. **Registre uma sessão** com as páginas lidas e uma anotação opcional.
3. O Entrelinhas atualiza o progresso e o status do livro.
4. **Guarde uma resenha** quando quiser registrar sua impressão sobre a leitura.
5. Consulte as anotações e resenhas no histórico do cartão do livro.

## Como os dados são organizados

Os livros são salvos na coleção `books` do MongoDB. Cada livro é um documento com seus dados principais e uma lista `entries`, que reúne as sessões de leitura e resenhas relacionadas àquele livro.

Exemplo simplificado:

```js
{
  title: "A biblioteca da meia-noite",
  author: "Matt Haig",
  total_pages: 320,
  current_page: 48,
  status: "reading",
  tags: ["ficção", "favorito"],
  entries: [
    {
      kind: "progress",
      pages_read: 20,
      note: "Uma ideia para lembrar",
      created_at: "2026-01-15T20:30:00+00:00"
    }
  ]
}
```

Manter o histórico dentro do documento do livro permite carregar suas informações e registros relacionados juntos. A API valida os dados antes de salvá-los; por exemplo, título e autor não podem ficar vazios, e o total de páginas precisa ser maior que zero.

## Arquitetura

A aplicação é dividida em três partes:

| Parte | Responsabilidade |
|---|---|
| **Frontend** | Interface para cadastrar livros, acompanhar a estante e registrar leituras |
| **API** | Valida as solicitações, aplica as regras de progresso e oferece os endpoints REST |
| **MongoDB** | Armazena os livros e seus históricos de leitura |

O caminho de uma sessão de leitura é:

```mermaid
sequenceDiagram
    actor Pessoa
    participant UI as Interface React
    participant API as API FastAPI
    participant DB as MongoDB

    Pessoa->>UI: Registra páginas e anotação
    UI->>API: POST /api/books/{id}/entries
    API->>API: Valida e atualiza progresso e status
    API->>DB: Atualiza o documento do livro
    DB-->>API: Livro atualizado
    API-->>UI: Retorna os dados em JSON
    UI-->>Pessoa: Mostra a estante atualizada
```

No modo Docker, o Nginx serve o frontend e encaminha as chamadas de `/api` para o backend. No modo de desenvolvimento, o servidor Vite encaminha essas chamadas para a API local.

## Tecnologias

- **Frontend:** React, TypeScript, Vite e Tailwind CSS
- **Backend:** Python, FastAPI e Pydantic
- **Banco de dados:** MongoDB e PyMongo
- **Containers e servidor web:** Docker, Docker Compose e Nginx

## Pré-requisitos

Para executar com Docker, instale o **Docker** com Docker Compose.

Para executar em modo de desenvolvimento, você também precisará de:

- Python 3.12 ou superior
- Node.js e npm
- MongoDB disponível localmente na porta `27017`

## Executar com Docker

Na pasta raiz do projeto, execute:

```bash
docker compose up --build
```

Quando os serviços estiverem prontos, acesse:

- **Aplicação:** http://localhost:3000
- **API:** http://localhost:8000
- **Documentação interativa da API:** http://localhost:8000/docs

Para encerrar os serviços, pressione `Ctrl+C` e execute:

```bash
docker compose down
```

Os dados do MongoDB são persistidos no volume Docker `mongo_data` e continuam disponíveis quando os containers forem iniciados novamente.

## Executar para desenvolvimento

Inicie o backend e o frontend em terminais separados. O MongoDB deve estar ativo localmente na porta `27017`.

### Backend

No primeiro terminal, instale as dependências e inicie a API:

```powershell
cd api
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

A API ficará disponível em http://localhost:8000 e sua documentação interativa em http://localhost:8000/docs.

### Frontend

Em outro terminal, na pasta raiz do projeto, instale as dependências e inicie o Vite:

```bash
npm install
npm run dev
```

Abra o endereço indicado pelo Vite, normalmente http://localhost:5173. Durante o desenvolvimento, as chamadas para `/api` são encaminhadas para o backend na porta `8000`.

## API

Os endpoints dos livros ficam sob `/api/books`. A documentação interativa completa pode ser acessada em `/docs` quando a API estiver em execução.

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/health` | Verifica se a API e o MongoDB estão disponíveis |
| `GET` | `/api/books` | Lista livros; aceita busca (`q`) e filtro por status (`status`) |
| `POST` | `/api/books` | Cadastra um livro |
| `GET` | `/api/books/{book_id}` | Consulta um livro |
| `PATCH` | `/api/books/{book_id}` | Atualiza o status do livro |
| `POST` | `/api/books/{book_id}/entries` | Registra uma sessão de leitura ou resenha |
| `DELETE` | `/api/books/{book_id}` | Exclui um livro |

---

### 🌿 Boa leitura!

Um capítulo de cada vez.
