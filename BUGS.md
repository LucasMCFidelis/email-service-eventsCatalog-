# 🐞 Bugs · email-service

Os bugs do EmailService são registrados como **issues** neste repositório, com a label `bug`:

👉 **[Ver bugs abertos](https://github.com/LucasMCFidelis/email-service-eventsCatalog-/issues?q=is%3Aissue+is%3Aopen+label%3Abug)** · [Todos os bugs (inclusive fechados)](https://github.com/LucasMCFidelis/email-service-eventsCatalog-/issues?q=is%3Aissue+label%3Abug)

Além de abertas como issues, elas são incluídas no **[projeto de bug tracking](https://github.com/users/LucasMCFidelis/projects/6)**, responsável por acompanhar os bugs do *Catálogo de Eventos* como um todo.

Este arquivo não lista bugs: ele só aponta para as issues e o projeto, e traz as recomendações para registrar um novo bug.

---

## ➕ Como registrar um novo bug

1. **Confirme que ainda não existe uma issue** para o mesmo problema. Se existir, comente nela com a nova evidência em vez de abrir outra.
2. **Reproduza o bug em uma execução da CI** ou localmente com `docker compose --profile test up --build` (veja o [README](README.md#-reproduzindo-os-testes-localmente)).
3. **Abra a issue pelo template 🐞 Bug:** [nova issue de bug](https://github.com/LucasMCFidelis/email-service-eventsCatalog-/issues/new?template=bug.yml). O template já aplica a label `bug` e pede os campos obrigatórios. Ele fica em [`.github/ISSUE_TEMPLATE/bug.yml`](.github/ISSUE_TEMPLATE/bug.yml).
4. **Inclua a issue no [projeto de bug tracking](https://github.com/users/LucasMCFidelis/projects/6)**, pelo campo *Projects* na barra lateral da issue. Se ela já estiver lá, não é preciso fazer nada.
5. **Uma issue por causa raiz.** Várias asserções que falham pelo mesmo motivo (ex.: a mesma mensagem de erro em várias rotas) ficam na mesma issue. Liste todas no campo *Detectado por*.
6. **Feche a issue pelo PR de correção** (`Closes #<número>`), assim a CI verde fica ligada à correção.

---

### Título

Descreva o comportamento errado, não a correção. Diga o que acontece e o que deveria acontecer:

> Atualização de categoria sem alterar o nome retorna `409` em vez de `200`

### Campos do template

| Campo | Obrigatório |
|---|---|
| Severidade | ✔️ |
| Origem (API, collection de testes, mock ou a validar) | ✔️ |
| Rota / componente | ✔️ |
| Detectado por (pasta / request + asserção) | ✔️ |
| Execução de referência (CI run · commit · data) | ✔️ |
| Cenário de mock (`x-mock-*-scenario`) | |
| Passos para reproduzir | ✔️ |
| Resultado esperado | ✔️ |
| Resultado obtido | ✔️ |
| Evidência | |
| Causa provável | |
| Observações | |

### Dicas

- **Origem:** nem toda asserção falhando é bug da API. Antes de marcar *API (EmailService)*, confira se o teste ou o mock está correto. Ex.: um teste que compara texto com diferença de maiúsculas/minúsculas é bug da collection, e a issue vai para o [`collectionTestApiEmailService`](https://github.com/LucasMCFidelis/collectionTestApiEmailService).
- **Severidade:**
  - *Crítica:* falha de segurança ou autorização, ou perda de dados.
  - *Alta:* regra de negócio quebrada ou contrato de resposta errado.
  - *Média:* status HTTP ou mensagem de erro fora do esperado.
  - *Baixa:* inconsistência sem impacto para quem consome a API.
- **Evidência:** cole o trecho do log em vez de anexar o arquivo inteiro. Os artifacts da CI expiram.
