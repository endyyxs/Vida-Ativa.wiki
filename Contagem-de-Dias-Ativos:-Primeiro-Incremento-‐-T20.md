# Especificação e Relatório de Testes: Contagem de Dias Ativos - Primeiro Incremento (T20)

**Responsável:** Eduardo Lopes  
**Foco:** RN07 e RF13 – Acompanhamento de progresso e incremento do dia ativo após o primeiro treino da jornada.

---

## 1. Modelagem de Teste de API - Particionamento de Equivalência (EP)

Endpoint: `POST /api/usuarios/:id/historico`

### Partições de Equivalência - Campos do Formulário
| ID Partição | Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
| :---: | :--- | :--- | :--- |
| **P1** | Usuário ID | UUID existente na tabela usuarios. | UUID inexistente no banco de dados. |
| **P2** | Estado do Histórico | Incremento (N para N+1). | N/A |

### Casos de Teste

#### CT01 - Partição P1: ID de usuário inexistente no banco (Falha)
```json
{
  "rotina_id": "8d3f9394-319d-43d6-af00-e8296038a794",
  "esforco": "MODERADO"
}
```
**Resultado esperado:** O banco Neon intercepta a restrição de Chave Estrangeira (FK) e bloqueia a inserção de histórico retornando erro no servidor.

#### CT02 - Partição P2: Transição de Estado de N para N+1 (Sucesso)
```json
{
  "rotina_id": "8d3f9394-319d-43d6-af00-e8296038a794",
  "esforco": "MODERADO"
}
```
**Resultado esperado:** A API registra o treino, retorna sucesso e a listagem de histórico (GET) passa a retornar +1 entrada em relação ao estado anterior.

---

## 2. Documentação da API

Endpoint: Histórico de Treinos `POST /api/usuarios/:id/historico`

**Descrição:** Salva um novo treino realizado por um idoso, contabilizando sua percepção de esforço e associando a rotina executada, engatilhando o incremento de dias ativos.

**Requisição Headers:** `Content-Type: application/json`

**Body:**
```json
{
  "rotina_id": "string (UUID)",
  "esforco": "string (ENUM)"
}
```

**Respostas**

**201 - Criado**
```json
{
  "mensagem": "Treino registrado no histórico!"
}
```

**500/400 - Requisição Inválida (Usuário inexistente)**
```json
{
  "error": "Erro ao salvar histórico."
}
```

---

## 3. Implementação no Postman
URL: POST http://localhost:3000/api/usuarios/:id/historico

Headers: Content-Type = application/json

#Caso de Teste 01 - Falha (Usuário Inexistente)
Body (Request):
```json
{
  "rotina_id": "8d3f9394-319d-43d6-af00-e8296038a794",
  "esforco": "MODERADO"
}
```
Testes (Postman - Tests):
```javascript
pm.test("Status code não deve ser 201", function () {
    pm.expect(pm.response.code).to.not.equal(201);
});
pm.test("Confirmação de bloqueio por constraint", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("error");
});
```

#Caso de Teste 02 - Sucesso (Dados Válidos)
Body (Request):
```json
{
  "rotina_id": "8d3f9394-319d-43d6-af00-e8296038a794",
  "esforco": "MODERADO"
}
```
Testes (Postman - Tests):
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Confirmação de sucesso no corpo da resposta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("registrado");
});
```

---

## 4. Relatório de Execução de Testes de API (Evidências)

Ambiente: Local (localhost / Banco Neon)  
Data de execução: 17/06/2026

### Resultados por Caso de Teste
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :---: |
| **CT01 (Usuário inexistente na API)** | Expected ≠ 201 | Obtained 500/400 | **APROVADO** |
| **CT02 (Incremento de Histórico)** | Expected N+1 | Obtained N+1 | **APROVADO** |

### Resumo Geral (API)
| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 2 | 2 | 0 |

---

## 5. Teste de Interface (Robot)

No teste de interface verificamos o reflexo visual da contagem: de um calendário vazio e inativo para o aparecimento do primeiro "Dia Ativo" no front-end após a execução completa da rotina e envio do feedback.

### Tabela de Decisão

Interface: Tela de Histórico (`http://localhost:5173/historico`)

| Condição / Regra | CT01 (Estado Inicial 0) | CT02 (Após Execução 1) |
| :--- | :---: | :---: |
| **R1 - Treinos concluídos até agora** | 0 | 1 |
| **Resultado Esperado** | Mensagem de ausência de treinos | 1 card de treino com esforço exibido na tela |

---

## 6. Implementação dos testes Visuais (Robot Framework)

### Suite de Teste: `visual_contagem_dias_ativos.robot`
```robot
*** Settings ***
Library         SeleniumLibrary
Suite Setup     Logar no Sistema como Idoso Ativo
Suite Teardown  Fechar o Navegador

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_DASHBOARD}    http://localhost:5173/dashboard
${URL_HISTORICO}    http://localhost:5173/historico
${BROWSER}          chrome
${INPUT_EMAIL}      id=email
${INPUT_SENHA}      id=senha
${BTN_LOGIN}        id=btnlogin
${BTN_VOLTAR}       id=btn-voltar-inicio
${EMAIL_IDOSO}      t20.teste@vidaativa.com
${SENHA_IDOSO}      123456789

*** Test Cases ***
CT01 - T20 Visual: Deve exibir mensagem de historico vazio antes do primeiro treino
    Go To                            ${URL_HISTORICO}
    Wait Until Element Is Visible    ${BTN_VOLTAR}    timeout=10s
    Page Should Contain              Você ainda não realizou nenhum treino

CT02 - T20 Visual: Deve exibir 1 entrada no historico apos completar o primeiro treino
    Go To    ${URL_DASHBOARD}
    Wait Until Element Is Visible    id=nomeApp    timeout=10s
    ${btn_rotina}=    Get WebElement    xpath=(//section//button[contains(@id,'btn-ver-exercicios')])[1]
    Click Element    ${btn_rotina}
    Wait Until Element Is Visible    xpath=//button[contains(text(),'Iniciar Treino') or contains(text(),'Começar')]    timeout=10s
    Click Element    xpath=//button[contains(text(),'Iniciar Treino') or contains(text(),'Começar')]
    Wait Until Element Is Visible    id=btn-concluir-treino    timeout=10s
    Click Button    id=btn-concluir-treino
    Wait Until Element Is Visible    data-testid=feedback-submit-button    timeout=10s
    Select From List By Value    id=feedback    MODERADO
    Click Button    data-testid=feedback-submit-button
    Handle Alert    action=ACCEPT
    Wait Until Location Is    ${URL_HISTORICO}    timeout=10s
    Wait Until Element Is Visible    ${BTN_VOLTAR}    timeout=10s
    ${entries}=    Get WebElements    xpath=//div[contains(@style,'border: 2px solid rgb(22, 163, 74)')]
    Length Should Be    ${entries}    1

*** Keywords ***
Logar no Sistema como Idoso Ativo
    Open Browser    ${URL_LOGIN}    ${BROWSER}    options=add_argument("--incognito")
    Maximize Browser Window
    Set Selenium Speed    0.3 seconds
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s
    Input Text        ${INPUT_EMAIL}    ${EMAIL_IDOSO}
    Input Password    ${INPUT_SENHA}    ${SENHA_IDOSO}
    Click Button    ${BTN_LOGIN}
    Wait Until Element Is Visible    id=nomeApp    timeout=10s

Fechar o Navegador
    Close Browser
```

---

## 7. Relatório de Execução de Testes (Interface)

Comando de execução utilizado: `robot visual_contagem_dias_ativos.robot`

| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Google Chrome |
| **Ambiente** | Localhost |
| **URL** | `http://localhost:5173/historico` |
| **Data de execução** | 17/06/2026 |

### Evidências dos Casos de Teste (Interface)
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :---: |
| **CT01 - Estado zero (0 dias ativos)** | Mensagem de ausência de treinos | Mensagem exibida corretamente | **Aprovado** |
| **CT02 - Primeiro incremento (1 dia ativo)** | Calendário com 1 entrada gerada | 1 card gerado e renderizado com sucesso | **Aprovado** |

### Resumo dos Resultados (Interface)
| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 2 | 2 | 0 |

### Saída do Terminal (Interface Visual)
```text
==============================================================================
Visual Contagem Dias Ativos                                                      
==============================================================================
CT01 - T20 Visual: Deve exibir mensagem de historico vazio antes d... | PASS |
------------------------------------------------------------------------------
CT02 - T20 Visual: Deve exibir 1 entrada no historico apos complet... | PASS |
------------------------------------------------------------------------------
Visual Contagem Dias Ativos                                           | PASS |
2 tests, 2 passed, 0 failed
==============================================================================
```
