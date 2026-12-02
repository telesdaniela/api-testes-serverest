# 🧪 Testes manuais de API com Postman - ServeRest

Projeto de estudo de **testes manuais de API** na API pública [ServeRest](https://serverest.dev), usando o **Postman**. O foco é a rota de **usuários** (`/usuarios`), cobrindo o ciclo CRUD completo e cenários negativos.

## 🎯 Objetivo

Praticar conceitos básicos de teste de API:

- métodos HTTP (GET, POST, PUT, DELETE)
- status codes (200, 201, 400, 405)
- body, headers e respostas em JSON
- variáveis de ambiente no Postman
- documentação de casos de teste e registro de achados

## 🛠️ Ferramentas

- Postman
- API ServeRest (https://serverest.dev)

## 📂 Estrutura da collection

```
ServeRest - Testes Manuais de API
├── Cenários Positivos
│   ├── Listar usuários          (GET)
│   ├── Cadastrar usuários       (POST)
│   ├── Buscar usuário por ID    (GET)
│   ├── Alterar dados usuário    (PUT)
│   ├── Deletar usuário          (DELETE)
│   └── Buscar usuário após a exclusão (GET)
└── Cenários Negativos
    ├── Cadastrar com email repetido
    ├── Cadastrar com body inválido
    ├── POST em rota com ID
    ├── Campo obrigatório faltando
    └── Cadastro com email inválido
```

## ✅ Cenários testados

**Fluxo positivo:** listar, cadastrar, buscar por ID, alterar, deletar e confirmar a exclusão.

**Cenários negativos:** body inválido (JSON malformado), método não permitido em rota com ID, e-mail repetido, senha em branco e e-mail em formato inválido.

📄 Os casos de teste completos, com resultado esperado e obtido, estão em [docs/casos-de-teste.md](docs/casos-de-teste.md).

## 🔎 Principais achados

- A listagem de usuários devolve a **senha em texto puro**.
- Buscar um usuário excluído retorna **400** (o comum seria 404).
- O formato das mensagens de erro **varia** entre cenários (`message` x nome do campo).
- A mensagem de erro de JSON inválido é **genérica e pode confundir**.

## ▶️ Como usar

1. Importe a collection do arquivo da pasta `postman/` no Postman (**Import**).
2. Crie um ambiente com as variáveis:
   - `baseUrl` = `https://serverest.dev`
   - `userId` = `_id` retornado ao cadastrar um usuário
3. Selecione o ambiente e execute as requests.
4. Para repetir o cadastro, use um e-mail novo.

## ⚠️ Aviso

A ServeRest é uma API pública e compartilhada. Todos os dados usados (nomes, e-mails e senhas) são **fictícios** e criados apenas para estudo.

## 📬 Contato

- 👤 Daniela Teles
- 💼 LinkedIn: [linkedin.com/in/telesdaniela](https://linkedin.com/in/telesdaniela)
- 🐙 GitHub: [github.com/telesdaniela](https://github.com/telesdaniela)
