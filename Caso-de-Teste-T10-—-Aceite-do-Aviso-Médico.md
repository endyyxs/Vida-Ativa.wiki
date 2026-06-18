# Especificação e Relatório de Testes: Aceite do Aviso Médico (T10)

**Responsável:** Eduardo Luciano
 
**Foco:** Premissas – Aviso informando que o app não substitui orientação médica.
* **Entrada Válida:** Checkbox de ciência "Aceito" marcado.
* **Entrada Inválida:** Checkbox desmarcado.
* **Resultado Esperado (Entrada Inválida):** Acesso às rotinas de treino bloqueado.

---
### 1. Teste de Interface (Robot)

A nível de interface, o campo de aceite do aviso médico é um *checkbox*, o que limita a interação a apenas dois estados possíveis (marcado ou desmarcado). Logo, o teste foca em garantir o redirecionamento correto para a área autenticada em caso de aceite, e o bloqueio com exibição de alerta caso o usuário tente prosseguir sem aceitar as premissas.

**Tabela de Partição de Equivalência**
Interface: Tela de Aceite do Aviso Médico (`http://localhost:5173/quiz`)

| Id | Descrição | Valores | Caso de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Aceite válido | "Marcado" | "Marcado" | Acesso às rotinas de treino permitido. |
| 2 | Aceite inválido | "Desmarcado" | "Desmarcado" | Acesso bloqueado e mensagem de erro exibida. |

---

### 2. Implementação dos testes (Robot Framework)

**Suite de Teste:** `aceite_aviso_medico.robot`

```robot
*** Settings ***
Documentation   Suite de testes para a tela de aceite do aviso medico.
Library         SeleniumLibrary
Test Setup      Abrir Navegador Na Tela De Login
Test Teardown   Close Browser

*** Variables ***
#URLs
${URL_LOGIN}      http://localhost:5173
${URL_AVISO}      http://localhost:5173/quiz
${URL_TREINOS}    http://localhost:5173/dashboard
${NAVEGADOR}      edge

#Dados de login
${USUARIO1}   antonio0@yahoo.com
${USUARIO2}   antonio2@yahoo.com
${SENHA}      antonio

#Campos de login
${CAMPO_EMAIL}   id=email
${CAMPO_SENHA}   id=senha
${BOTAO_ENTRAR}  id=btnlogin
#campos questionario
${CHECKBOX_ACEITE}     css=[data-testid="quiz-termo-medico"]
${BOTAO_SALVAR}        css=[data-testid="quiz-submit-button"]
${MENSAGEM_ERRO}       css=[data-testid="quiz-error-message"]      
${TITULO_TELA_TREINO}  xpath=//h1[contains(text(), 'Painel Vida Ativa 👵👴')]

*** Test Cases ***
CT01: Validar Acesso Permitido com Aceite Valido
    [Documentation]    Testa a partição válida usando o primeiro usuário.
    Fazer Login No Sistema    ${USUARIO1}    ${SENHA}
    
    Select Checkbox    ${CHECKBOX_ACEITE}
    Click Button       ${BOTAO_SALVAR}
    
    Wait Until Location Is          ${URL_TREINOS}    timeout=5s
    Wait Until Element Is Visible   ${TITULO_TELA_TREINO}

CT02: Validar Acesso Bloqueado com Aceite Invalido
    [Documentation]    Testa a partição inválida usando o segundo usuário.
    Fazer Login No Sistema    ${USUARIO2}    ${SENHA}
    
    # Não clicamos no checkbox
    Click Button       ${BOTAO_SALVAR}
    
    Location Should Be              ${URL_AVISO}
    Wait Until Element Is Visible   ${MENSAGEM_ERRO}    timeout=5s
    Element Text Should Be          ${MENSAGEM_ERRO}    É obrigatório aceitar o aviso de responsabilidade médica para prosseguir.

*** Keywords ***
Abrir Navegador Na Tela De Login
    Open Browser    ${URL_LOGIN}    ${NAVEGADOR}
    Maximize Browser Window
    Wait Until Element Is Visible    ${CAMPO_EMAIL}    timeout=5s

Fazer Login No Sistema
    [Arguments]     ${email_usuario}    ${senha_usuario}
    Input Text      ${CAMPO_EMAIL}      ${email_usuario}
    Input Text      ${CAMPO_SENHA}      ${senha_usuario}
    Click Button    ${BOTAO_ENTRAR}
    
    # Espera o redirecionamento automático acontecer e a tela do aviso carregar
    Wait Until Location Is           ${URL_AVISO}          timeout=5s
    Wait Until Element Is Visible    ${CHECKBOX_ACEITE}    timeout=5s
```

---

### 3. Relatório de Execução de Testes

**Comando de execução utilizado:** `robot aceite_aviso_medico.robot`

| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Edge|
| **Ambiente** | Localhost / QA |
| **URL** | `http://localhost:5173/quiz` |
| **Data de execução** | 15/06/2026 |

**Evidências dos Casos de Teste (Interface)**

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **CT01 - Aceite válido** | Redirecionamento para a listagem de rotinas de treino. | Execução interrompida por um alerta nativo não previsto na modelagem original. | **Reprovado(erro)** |
| **CT02 - Aceite inválido (Em branco)** | Retenção do formulário na tela e exibição de alerta de obrigatoriedade. | Retido na tela com erro exibido. | **Aprovado** |

<img width="700" height="485" alt="Captura de Tela (23)" src="https://github.com/user-attachments/assets/d1fdbf48-4379-4bcf-93c4-a715d97c4862" />

**Análise de Falha (CT01)**
O caso de teste CT01 falhou durante a execução automatizada retornando a exceção UnexpectedAlertPresentException.

Motivo Técnico:
O script foi modelado com a premissa de que, ao clicar no botão de confirmação, o sistema faria um redirecionamento direto para a tela de treinos. No entanto, o sistema real disparou um pop-up de alerta nativo do navegador (window.alert) com a mensagem: "Avaliação Concluída! Perfil: ATIVO_LEVE".

Como o Selenium (driver por trás do Robot Framework) não consegue interagir com o restante da página enquanto um alerta nativo está aberto, o fluxo foi bloqueado, resultando em falha (timeout/interrupção).

Proposta de Correção (Próximos Passos):
Para que o teste passe no futuro, o script de automação precisará ser ajustado incluindo a keyword Handle Alert logo após a ação de clique, mapeando assim o comportamento real do sistema e aceitando o alerta antes de validar o redirecionamento da URL.

**Resumo dos Resultados (Interface)**

| Total de Testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| **2** | **1** | **1** |

### 1. Modelagem de Teste de API - Particionamento de Equivalência (EP)

**Endpoint:** `POST /API/aviso-medico/aceite`

**Partições de Equivalência - Campos do Payload**

| ID | Partição/Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
| :--- | :--- | :--- | :--- |
| **P1** | Aceite (Booleano) | Valor `true`. | Valor `false`, `null`, envio de `string` no lugar de booleano, ou campo ausente no JSON. |

**Casos de Teste**

**CT01 - Partição P1: Envio de Aceite Válido (Sucesso)**
```json
{
  "usuarioId": antonio0@yahoo.com,
  "aceite": true
}
```
**Resultado esperado:** O sistema registra o aceite no banco de dados e retorna sucesso, liberando o acesso às rotinas de treino para o usuário.

**CT02 - Partição P1: Envio de Aceite Recusado/Falso (Falha)**
```json
{
  "usuarioId": antonio2@yahoo.com,
  "aceite": false
}
```
**Resultado esperado:** A API bloqueia a requisição, pois a regra de negócio exige que o termo seja estritamente aceito (`true`) para prosseguir. Retorna erro de validação.

**CT03 - Partição P1: Campo Obrigatório Ausente (Falha de API)**
```json
{
  "usuarioId": antonio2@yahoo.com
}
```
**Resultado esperado:** A API intercepta a falta do atributo obrigatório `aceite` no corpo da requisição e devolve um erro formatado.

---

### 2. Documentação da API

**Endpoint:** Registro de Aceite Médico `POST /API/aviso-medico/aceite`

**Descrição:** Registra a concordância do usuário com os termos de saúde e responsabilidade. Garante que o estado do aceite seja estritamente verdadeiro antes de liberar as funcionalidades de treino.

**Requisição Headers:** `Content-Type: application/json`

**Body:**
```json
{
  "usuarioId": "String",
  "aceite": "boolean"
}
```

**Respostas**

**200 - Sucesso**
```json
{
  "status": "sucesso",
  "mensagem": "Aceite registrado com sucesso. Acesso liberado."
}
```

**400 - Requisição Inválida (Campo ausente ou falso)**
```json
{
  "status": "erro",
  "mensagem": "Erro de validação: O aceite do aviso médico é obrigatório."
}
```

---

### 3. Implementação no Postman

**URL:** `POST http://localhost:3000/API/aviso-medico/aceite`  
**Headers:** `Content-Type = application/json`

**#Caso de Teste 01 - Sucesso (Aceite Válido `true`)**

**Body (Request):**
```json
{
  "usuarioId": antonio0@yahoo.com,
  "aceite": true
}
```
**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Confirmação de sucesso no corpo da resposta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("sucesso");
});
```

**#Caso de Teste 02 - Falha (Aceite `false`)**

**Body (Request):**
```json
{
  "usuarioId": antonio2@yahoo.com,
  "aceite": false
}
```
**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de obrigatoriedade ativada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("obrigatório");
});
```

**#Caso de Teste 03 - Falha (Campo Ausente)**

**Body (Request):**
```json
{
  "usuarioId": antonio2@yahoo.com
}
```
**Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de ausência do campo", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("obrigatório");
});
```

---

### 4. Relatório de Execução de Testes (Evidências)

**Ambiente:** Local (localhost)  
**Data de execução:** 18/06/2026  

**#Resultados por Caso de Teste**

* **CT01 (Aceite true):** Expected 200 | Obtained 200 | Status: **APROVADO**
* **CT02 (Aceite false):** Expected 400 | Obtained 400 | Status: **APROVADO**
* **CT03 (Campo ausente):** Expected 400 | Obtained 400 | Status: **APROVADO**

**Resumo Geral**

| Total de Testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| **3** | **3** | **0** |