# Catálogo de Livros — Testes de API com Postman

Coleção de atividades de testes de API no Postman, exportada no formato Collection v2.1.

## Conteúdo

- GET — Listar todos os livros
- GET — Listar livro por ID
- GET — Consultar livro inexistente
- POST — Criar livro válido
- POST — Criar livro sem título (cenário negativo)
- PUT — Atualizar livro
- DELETE — Excluir livro
- GET — Cenário negativo (incompleto)

## Como usar

1. Abra o Postman e clique em **Import**.
2. Selecione `collection.json`.
3. Configure a variável `baseUrl` com a URL da API, incluindo a barra final se necessário.
4. Configure a variável `token` em ambiente local, quando exigida pela API. **Não publique tokens reais.**
5. Execute as requisições e confira os testes na aba de resultados.

## Observações

Esta é a coleção original exportada, sem mudanças nos cenários. O cenário **Cenario negativo** ainda não tem URL. O corpo de **Criar Livro sem Titulo** contém JSON inválido, possivelmente intencional para teste negativo. Algumas asserções podem precisar de revisão conforme o contrato real da API. Não foi realizada execução contra a API.