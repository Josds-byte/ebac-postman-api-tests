# Hub de Leitura — Testes de API com Postman

Collection de testes de API para validar autenticação e operações de gerenciamento de livros do projeto Hub de Leitura.

## Conteúdo

A Collection contém oito requisições, com 15 asserções:

| Requisição | Método | Validação principal |
|---|---|---|
| Login Administrador | POST | HTTP 200 e captura do token Bearer |
| Criar Livro Válido | POST | HTTP 201, mensagem e captura dinâmica do ID |
| Listar Todos os Livros | GET | HTTP 200 |
| Consultar livro criado por ID | GET | HTTP 200 |
| Consultar livro inexistente | GET | HTTP 404 e mensagem de livro não encontrado |
| Criar Livro sem Título | POST | HTTP 400 e validação do campo `title` |
| Atualizar Livro Criado | PUT | HTTP 200 e mensagem de sucesso |
| Excluir Livro Criado | DELETE | HTTP 200 e mensagem de sucesso |

## Configuração do ambiente

No Postman, crie ou selecione um Environment chamado `Localhost` e configure:

| Variável | Valor |
|---|---|
| `baseUrl` | `http://localhost:3000` |
| `adminEmail` | E-mail do administrador de teste |
| `adminPassword` | Senha do administrador de teste |
| `token` | Deixe vazio; o login preenche automaticamente |
| `bookTitle` | Gerado automaticamente no pré-request de criação |
| `createdBookId` | Capturado automaticamente na resposta do POST |

Não publique tokens, senhas ou credenciais reais. O arquivo `environment.example.json` é apenas um modelo sem segredos.

## Como executar

1. Inicie a API Hub de Leitura localmente.
2. Importe `collection.json` no Postman.
3. Selecione o Environment `Localhost`.
4. Preencha `baseUrl`, `adminEmail` e `adminPassword`.
5. Execute a Collection pelo **Run collection**.
6. Mantenha a ordem das requisições.

O login salva o token retornado pela API em `token`. A criação gera um título único e salva o ID retornado em `createdBookId`. A consulta por ID, atualização e exclusão reutilizam esse identificador, evitando IDs fixos.

## Resultado de execução fornecido

O relatório `resultado_execucao.json`, enviado junto com os arquivos desta entrega, registra:

- Status: `finished`
- Testes aprovados: 15
- Testes reprovados: 0
- Iterações: 1
- Oito requisições associadas à execução

Observação: o arquivo de relatório registra os totais e os identificadores das requisições; ele não contém os scripts nem os detalhes individuais das respostas.

## Observação sobre o título vazio

No cenário negativo, a API respondeu HTTP 400 com `field: "title"` e a mensagem `"title" is not allowed to be empty`. A asserção verifica a mensagem efetivamente retornada pela API, sem traduzi-la artificialmente.
