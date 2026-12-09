# Desenvolvimento de APIs e Backend — Semana 5

Fiz uma API de cadastro com Express, Zod e SQLite. A rota `POST /usuarios` valida nome, e-mail e idade antes de salvar. O SQLite guarda os cadastros no arquivo `usuarios.sqlite`.

## Como rodar

Com Node.js 24 ou superior, rode os comandos na pasta do projeto.

```bash
npm ci
npm start
```

Para cadastrar um usuário, envie um JSON pela rota abaixo.

```bash
curl -i http://127.0.0.1:3000/usuarios \
  -H 'Content-Type: application/json' \
  -d '{"nome":"Ana","email":"ana@exemplo.test","idade":21}'
```

| Situação | Resposta |
| --- | --- |
| Cadastro feito | `201 Created` |
| Campos inválidos ou JSON com erro de sintaxe | `400 Bad Request` |
| Rota inexistente | `404 Not Found` |
| E-mail já cadastrado | `409 Conflict` |
| Falha interna | `500 Internal Server Error` |

Os erros passam pelo mesmo tratamento e retornam `status`, `error`, `message`, `details` e `timestamp`. Os detalhes da falha interna aparecem só no terminal do servidor.
