# Casos de Teste - API ServeRest (Usuários)

Testes manuais de API realizados com o **Postman** na API pública [ServeRest](https://serverest.dev), rota `/usuarios`.

> **Legenda:** ✅ Passou | ❌ Falhou | ⚠️ Dado a confirmar (preencher com o que apareceu no Postman)

---

## Fluxo positivo (caminho feliz)

### CT01 - Listar usuários
| Campo | Conteúdo |
|---|---|
| **Requisição** | `GET {{baseUrl}}/usuarios` |
| **Esperado** | 200 OK, JSON com `quantidade` e lista `usuarios` |
| **Obtido** | 200 OK, JSON com `quantidade` e lista `usuarios` |
| **Status** | ✅ Passou |

### CT02 - Cadastrar usuário com dados válidos
| Campo | Conteúdo |
|---|---|
| **Requisição** | `POST {{baseUrl}}/usuarios` |
| **Body** | `nome`, `email` (único), `password`, `administrador` |
| **Esperado** | 201 Created, mensagem de sucesso e `_id` do novo usuário |
| **Obtido** | 201 Created, `"message": "Cadastro realizado com sucesso"` |
| **Status** | ✅ Passou |

### CT03 - Buscar usuário por ID
| Campo | Conteúdo |
|---|---|
| **Pré-condição** | Usuário cadastrado (CT02) e `userId` salvo no ambiente |
| **Requisição** | `GET {{baseUrl}}/usuarios/{{userId}}` |
| **Esperado** | 200 OK, dados do usuário |
| **Obtido** | 200 OK, dados corretos |
| **Status** | ✅ Passou |

### CT04 - Alterar dados de usuário
| Campo | Conteúdo |
|---|---|
| **Pré-condição** | Usuário cadastrado (CT02) |
| **Requisição** | `PUT {{baseUrl}}/usuarios/{{userId}}` |
| **Body** | Todos os campos, com o `nome` alterado |
| **Esperado** | 200 OK, "Registro alterado com sucesso" |
| **Obtido** | 200 OK, `"message": "Registro alterado com sucesso"` |
| **Conferência** | ⚠️ Confirmar via CT03 se o nome foi alterado |
| **Status** | ✅ Passou |

### CT05 - Deletar usuário
| Campo | Conteúdo |
|---|---|
| **Pré-condição** | Usuário cadastrado (CT02) |
| **Requisição** | `DELETE {{baseUrl}}/usuarios/{{userId}}` |
| **Esperado** | 200 OK, "Registro excluído com sucesso" |
| **Obtido** | 200 OK, `"message": "Registro excluído com sucesso"` |
| **Status** | ✅ Passou |

### CT06 - Buscar usuário após a exclusão
| Campo | Conteúdo |
|---|---|
| **Pré-condição** | Usuário deletado (CT05) |
| **Requisição** | `GET {{baseUrl}}/usuarios/{{userId}}` |
| **Esperado** | Erro indicando usuário não encontrado |
| **Obtido** | 400 Bad Request, `"message": "Usuário não encontrado"` |
| **Status** | ✅ Passou (ver observação 3) |

---

## Cenários negativos

### CT07 - Cadastrar com body inválido (JSON malformado)
| Campo | Conteúdo |
|---|---|
| **Requisição** | `POST {{baseUrl}}/usuarios` |
| **Dado enviado** | JSON malformado: valor do `email` sem aspas (`"email": joana.invalido@qa.com.br,`) |
| **Esperado** | 400 Bad Request |
| **Obtido** | 400 Bad Request, `"message": "Adicione aspas em todos os valores. Para mais informações acesse a issue https://github.com/ServeRest/ServeRest/issues/225"` |
| **Status** | ✅ Passou (ver observação 4) |

### CT08 - POST em rota com ID
| Campo | Conteúdo |
|---|---|
| **Pré-condição** | Usuário existente, com `userId` preenchido no ambiente |
| **Requisição** | `POST {{baseUrl}}/usuarios/{{userId}}` |
| **Body** | JSON válido (para que o único problema seja a rota) |
| **Esperado** | 405 Method Not Allowed |
| **Obtido** | 405 Method Not Allowed, `"message": "Não é possível realizar POST em /usuarios/{id}. Acesse https://serverest.dev para ver as rotas disponíveis e como utilizá-las."` |
| **Status** | ✅ Passou |

### CT09 - Cadastrar com e-mail repetido
| Campo | Conteúdo |
|---|---|
| **Requisição** | `POST {{baseUrl}}/usuarios` |
| **Dado enviado** | E-mail de um usuário já cadastrado |
| **Esperado** | 400 Bad Request, e-mail já em uso |
| **Obtido** | 400 Bad Request, `"message": "Este email já está sendo usado"` |
| **Status** | ✅ Passou |

### CT10 - Cadastrar com campo obrigatório em branco
| Campo | Conteúdo |
|---|---|
| **Requisição** | `POST {{baseUrl}}/usuarios` |
| **Dado enviado** | `password` em branco |
| **Esperado** | 400 Bad Request, campo obrigatório |
| **Obtido** | 400 Bad Request, `"password": "password não pode ficar em branco"` |
| **Status** | ✅ Passou |

### CT11 - Cadastrar com e-mail em formato inválido
| Campo | Conteúdo |
|---|---|
| **Requisição** | `POST {{baseUrl}}/usuarios` |
| **Dado enviado** | `"email": "edu.teste.qa.com.br"` (sem `@`) |
| **Esperado** | 400 Bad Request, mensagem sobre o e-mail |
| **Obtido** | 400 Bad Request, `"email": "email deve ser um email válido"` |
| **Status** | ✅ Passou |

---

## Resumo

| Total | Passou | Falhou |
|---|---|---|
| 11 | 11 | 0 |

## Observações e achados

1. **Senha exposta na listagem.** O `GET /usuarios` devolve o campo `password` em texto puro. Em uma API real, seria uma falha de segurança.
2. **Tipo de dado inconsistente.** O campo `administrador` é enviado e retornado como texto (`"true"`), e não como booleano.
3. **Código de status para recurso inexistente.** Buscar um usuário excluído retorna **400 Bad Request** (CT06). O padrão mais comum para recurso não encontrado é **404 Not Found**.
4. **Mensagem de JSON inválido é genérica.** No CT07 a mensagem pede "aspas em todos os valores", o que é correto quando falta aspas. Porém, em um teste exploratório, o mesmo texto apareceu quando o body continha um comando `curl` colado por engano (não era JSON), caso em que a mensagem não aponta a causa real. A API parece usar a mesma mensagem para qualquer JSON malformado.
5. **Formato de erro inconsistente.** Erros de regra de negócio vêm em `{"message": "..."}`. Erros de validação de campo vêm com o nome do campo como chave (`{"email": "..."}`, `{"password": "..."}`).
6. **Dependência do estado dos dados.** Cadastrar com o mesmo e-mail duas vezes falha na segunda. Para repetir o CT02, é preciso usar um e-mail novo (por exemplo, `{{$timestamp}}` no e-mail).
7. **API pública e compartilhada.** A quantidade de usuários muda entre execuções, por isso os testes validam a estrutura da resposta e não um número fixo.
