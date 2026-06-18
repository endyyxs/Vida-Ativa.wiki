# Especificação e Relatório de Testes: Aceite do Aviso Médico (T10)

**Responsável:** Eduardo Luciano

**Foco:** Premissas – Aviso informando que o aplicativo não substitui orientação médica.

- **Entrada Válida:** Checkbox de ciência **"Aceito"** marcado.
- **Entrada Inválida:** Checkbox desmarcado.
- **Resultado Esperado (Entrada Inválida):** Acesso às rotinas de treino bloqueado.

---

# 1. Modelagem de Teste de API - Particionamento de Equivalência (EP)

**Endpoint:** `POST /api/{id}/avaliacao`

## Partições de Equivalência - Campos do Payload

| ID | Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
|-------------|-----------------|------------------------------------|----------------------------------------------|
| **P1** | Aceite (`boolean`) | Valor `true`. | Valor `false`, `null`, envio de `string` no lugar de booleano ou ausência do campo no JSON. |

## Casos de Teste

### CT01 - Partição P1: Envio de Aceite Válido (Sucesso)

- **URL:** `/api/antonio2@yahoo.com/avaliacao`

```json
{
  "aceite": true
}
```

**Resultado esperado:**

O sistema registra o aceite para o usuário informado e retorna confirmação de sucesso.

---

### CT02 - Partição P1: Envio de Aceite Recusado (Falha)

- **URL:** `/api/antonio2@yahoo.com/avaliacao`

```json
{
  "aceite": false
}
```

**Resultado esperado:**

A API bloqueia a requisição, pois a regra de negócio exige que o termo seja aceito (`true`).

---

### CT03 - Partição P1: Campo Obrigatório Ausente

- **URL:** `/api/antonio2@yahoo.com/avaliacao`

```json
{}
```

**Resultado esperado:**

A API identifica a ausência do atributo obrigatório `aceite` e retorna erro de validação.

---

# 2. Documentação da API

## Endpoint

```http
POST /api/{id}/avaliacao
```

## Descrição

Registra a concordância do usuário com o aviso de responsabilidade médica.

O identificador do usuário (`{id}`) deve ser informado diretamente na URL.

## Requisição

### Headers

```http
Content-Type: application/json
```

### Body

```json
{
  "aceite": true
}
```

## Respostas

### 200 - Sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Aceite registrado com sucesso."
}
```

### 400 - Aceite inválido

```json
{
  "status": "erro",
  "mensagem": "É obrigatório aceitar o aviso de responsabilidade médica."
}
```

---

# 3. Implementação no Postman

## URL

```http
POST http://localhost:3000/api/antonio2@yahoo.com/avaliacao
```

### Headers

```http
Content-Type: application/json
```

---

## Caso de Teste 01 - Sucesso (Aceite = true)

### Body

```json
{
  "aceite": true
}
```

### Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Confirmação de sucesso no corpo da resposta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("sucesso");
});
```

---

## Caso de Teste 02 - Falha (Aceite = false)

### Body

```json
{
  "aceite": false
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

## Caso de Teste 03 - Falha (Campo ausente)

### Body

```json
{}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

# 4. Relatório de Execução de Testes de API

- **Ambiente:** Localhost / QA
- **Data de execução:** 15/06/2026

## Resultados por Caso de Teste

| Caso | Esperado | Obtido | Status |
|---------|---------|---------|---------|
| CT01 - Aceite válido | 200 | 200 |  APROVADO |
| CT02 - Aceite falso | 400 | 400 |  APROVADO |
| CT03 - Campo ausente | 400 | 400 |  APROVADO |

## Resumo Geral (API)

| Total de Testes | Aprovados | Reprovados |
|-----------------|------------|------------|
| 3 | 3 | 0 |

---

# 5. Teste de Interface (Robot Framework)

A nível de interface, o aceite do aviso médico é representado por um **checkbox**, permitindo apenas dois estados possíveis: marcado ou desmarcado.

O teste foi estruturado para validar:

1. O acesso às rotinas de treino quando o termo é aceito;
2. O bloqueio da navegação quando o usuário tenta prosseguir sem aceitar o aviso.

## Tabela de Partição de Equivalência

| ID | Descrição | Valores | Caso de Teste | Resultado Esperado |
|----|----------------|----------------|----------------|----------------|
| 1 | Aceite válido | Checkbox marcado | Confirmar aceite | Acesso permitido às rotinas de treino |
| 2 | Aceite inválido | Checkbox desmarcado | Confirmar sem aceite | Permanecer na tela e exibir mensagem de erro |

---

# 6. Implementação dos Testes (Robot Framework)

## Suite de Teste

**Arquivo:** `aceite_aviso_medico.robot`

```robot
*** Settings ***
Documentation   Suite de testes para a tela de aceite do aviso medico.
Library         SeleniumLibrary
Test Setup      Abrir Navegador Na Tela De Login
Test Teardown   Close Browser

*** Variables ***
${URL_LOGIN}      http://localhost:5173
${URL_AVISO}      http://localhost:5173/quiz
${URL_TREINOS}    http://localhost:5173/dashboard
${NAVEGADOR}      edge

${USUARIO1}   antonio0@yahoo.com
${USUARIO2}   antonio2@yahoo.com
${SENHA}      antonio

${CAMPO_EMAIL}   id=email
${CAMPO_SENHA}   id=senha
${BOTAO_ENTRAR}  id=btnlogin

${CHECKBOX_ACEITE}     css=[data-testid="quiz-termo-medico"]
${BOTAO_SALVAR}        css=[data-testid="quiz-submit-button"]
${MENSAGEM_ERRO}       css=[data-testid="quiz-error-message"]
${TITULO_TELA_TREINO}  xpath=//h1[contains(text(), 'Painel Vida Ativa 👵👴')]

*** Test Cases ***

CT01: Validar Acesso Permitido com Aceite Valido
    Fazer Login No Sistema    ${USUARIO1}    ${SENHA}

    Select Checkbox    ${CHECKBOX_ACEITE}
    Click Button       ${BOTAO_SALVAR}

    Wait Until Location Is          ${URL_TREINOS}    timeout=5s
    Wait Until Element Is Visible   ${TITULO_TELA_TREINO}

CT02: Validar Acesso Bloqueado com Aceite Invalido
    Fazer Login No Sistema    ${USUARIO2}    ${SENHA}

    Click Button    ${BOTAO_SALVAR}

    Location Should Be              ${URL_AVISO}
    Wait Until Element Is Visible   ${MENSAGEM_ERRO}
    Element Text Should Be          ${MENSAGEM_ERRO}    É obrigatório aceitar o aviso de responsabilidade médica para prosseguir.

*** Keywords ***

Abrir Navegador Na Tela De Login
    Open Browser    ${URL_LOGIN}    ${NAVEGADOR}
    Maximize Browser Window

Fazer Login No Sistema
    [Arguments]    ${email_usuario}    ${senha_usuario}
    Input Text     ${CAMPO_EMAIL}    ${email_usuario}
    Input Text     ${CAMPO_SENHA}    ${senha_usuario}
    Click Button   ${BOTAO_ENTRAR}
```

---

# 7. Relatório de Execução de Testes (Interface)

## Comando de execução

```bash
robot aceite_aviso_medico.robot
```

## Ambiente

| Item | Valor |
|----------------|----------------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Edge |
| Ambiente | Localhost / QA |
| URL | http://localhost:5173/quiz |
| Data de execução | 15/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------------------|--------------------------------------|-------------------------------------------------------|----------------|
| CT01 - Aceite válido | Redirecionamento para Dashboard | Execução interrompida por alerta nativo inesperado |  Reprovado |
| CT02 - Aceite inválido | Permanecer na tela com mensagem de erro | Erro exibido corretamente |  Aprovado |

<img width="700" height="485" alt="Captura de Tela (23)" src="https://github.com/user-attachments/assets/71dd5759-faa6-47fc-9ab8-ca0e1a843296" />

---

## Análise de Falha (CT01)

O caso de teste **CT01** falhou durante a execução automatizada devido à exceção **UnexpectedAlertPresentException**.

### Motivo Técnico

Após o clique no botão de confirmação, o sistema exibe um alerta nativo (`window.alert`) com a mensagem:

> **"Avaliação Concluída! Perfil: ATIVO_LEVE"**

Como o Selenium não consegue continuar interagindo com a página enquanto o alerta permanece aberto, o fluxo foi interrompido antes da validação do redirecionamento.

### Proposta de Correção

Para que o teste seja executado corretamente em futuras execuções, recomenda-se incluir a keyword:

```robot
Handle Alert
```

logo após o clique no botão de confirmação, permitindo aceitar o alerta antes de validar a navegação.

---

# Resumo dos Resultados (Interface)

| Total de Testes | Aprovados | Reprovados |
|-----------------|------------|------------|
| 2 | 1 | 1 |
````

# Conclusão

A suíte de testes do **Aceite do Aviso Médico (T10)** validou a regra de negócio referente à obrigatoriedade da concordância com o termo de responsabilidade médica antes do acesso às rotinas de treino. Nos testes de API, todas as validações foram aprovadas, comprovando que o backend aceita apenas requisições com o campo **`aceite`** corretamente preenchido e bloqueia entradas inválidas, garantindo a integridade da regra de negócio. Na interface, o cenário de bloqueio sem aceite foi validado com sucesso, enquanto o cenário de aceite apresentou falha decorrente da exibição de um alerta nativo não previsto na automação, e não por erro funcional da aplicação. Dessa forma, a funcionalidade encontra-se consistente, sendo recomendada apenas a adequação do script automatizado para contemplar o comportamento real do sistema. ---
