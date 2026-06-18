# Especificação e Relatório de Testes: Questionário Inicial de Avaliação (T7)

**Responsável:** Eduardo Lopes  
**Foco:** RN01 e US01 – Avaliação inicial obrigatória antes de acessar as rotinas.

---

## 1. Modelagem de Teste de API - Particionamento de Equivalência (EP)

Endpoint:  `POST /api/usuarios/:id/avaliacao`

### Partições de Equivalência - Campos do Formulário
| ID Partição | Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
| :---: | :--- | :--- | :--- |
| **P1** | Termo Médico | Booleano `true` | Booleano `false` ou campo ausente. |
| **P2** | Perguntas do Quiz | Array numérico preenchido. Ex: `[3, 4]`. | Array vazio ou valores ausentes. |

### Casos de Teste 

#### CT01 - Partição P1: Termo Médico Não Aceito (Falha)
```json
{
  "aceitouAvisoMedico": false,
  "respostas": [3, 4],
  "limitacoesFisicas": []
}
```

Resultado esperado: O sistema bloqueia a submissão e exige o aceite do termo de responsabilidade médica.

#### CT02 - Partição P1 e P2: Inserção de Dados Válidos (Sucesso)
```json
{
  "aceitouAvisoMedico": true,
  "respostas": [3, 4],
  "limitacoesFisicas": []
}
```
Resultado esperado: Avaliação processada com sucesso, perfil clínico definido no banco Neon e acesso às rotinas liberado.

## 2. Documentação da API
Endpoint: Avaliação Inicial POST /api/usuarios/:id/avaliacao

# Descrição: Submete as respostas do quiz de saúde de um usuário idoso, aceita o termo médico e define seu perfil clínico. O endpoint intercepta payloads que não possuam o aceite do termo de segurança.

Requisição
Headers: Content-Type: application/json

Body:

```json
{
  "aceitouAvisoMedico": "boolean",
  "respostas": "array",
  "limitacoesFisicas": "array"
}
```
Respostas
200 - Sucesso

```json
{
  "mensagem": "Avaliação processada com sucesso!",
  "perfil": "ATIVO_LEVE",
  "usuario": { 
      "id": "...", 
      "perfil_clinico": "ATIVO_LEVE" 
  }
}
```
400 - Requisição Inválida (Termo não aceito)

```json
{
  "error": "É obrigatório aceitar o aviso de responsabilidade médica para prosseguir."
}
```

## 3. Implementação no Postman
URL: POST http://localhost:3000/api/usuarios/:id/avaliacao

Headers: Content-Type = application/json

#Caso de Teste 01 - Falha (Termo não aceito)
Body (Request):
```json
{
  "aceitouAvisoMedico": false,
  "respostas": [3, 4],
  "limitacoesFisicas": []
}
```
Testes (Postman - Tests):
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de obrigatoriedade ativada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.include("obrigatório");
});
```

#Caso de Teste 02 - Sucesso (Dados Válidos)
Body (Request):
```json
{
  "aceitouAvisoMedico": true,
  "respostas": [3, 4],
  "limitacoesFisicas": []
}
```
Testes (Postman - Tests):
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Confirmação de perfil clínico gerado", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("perfil");
});
```

## 4. Relatório de Execução de Testes de API (Evidências)
Ambiente: Local (localhost / Banco Neon)

Data de execução: 17/06/2026

#Resultados por Caso de Teste
CT01 (Termo Não Aceito): Expected 400 | Obtained 400 | Status: APROVADO 

CT02 (Dados Válidos): Expected 200 | Obtained 200 | Status: APROVADO 

Resumo Geral

|Total de Testes | Aprovados | Reprovados
|-- | -- | --
|2 | 2 | 0

## 5. Teste de Interface (Robot)
A nível de interface, validamos se o bloqueio nativo do backend reflete corretamente na exibição da mensagem de erro na tela ao tentar submeter o formulário sem o aceite médico, bem como o correto redirecionamento quando tudo está válido.

Tabela de Decisão

### Interface: Tela de Avaliação Inicial (`http://localhost:5173/quiz`)

| Condição / Regra | CT01 (Bloqueio) | CT02 (Sucesso) |
| :--- | :---: | :---: |
| **R1 - Termo médico marcado** | N | S |
| **R2 - Perguntas respondidas** | S | S |
| **Resultado Esperado** | Exibe erro e barra submissão | Avaliação concluída com redirecionamento |

---

## 6. Implementação dos testes Visuais (Robot Framework)

### Suite de Teste: `visual_avaliacao_inicial.robot`
```robot
*** Settings ***
Library         SeleniumLibrary
Suite Setup     Logar no Sistema como Idoso Sem Quiz
Suite Teardown  Fechar o Navegador

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_QUIZ}         http://localhost:5173/quiz
${BROWSER}          chrome
${INPUT_EMAIL}      id=email
${INPUT_SENHA}      id=senha
${BTN_LOGIN}        id=btnlogin
${CHECK_TERMO}      data-testid=quiz-termo-medico
${SELECT_P1}        id=p1
${SELECT_P2}        id=p2
${BTN_SALVAR}       id=btn-salvar-avaliacao
${MSG_ERRO}         data-testid=quiz-error-message
${EMAIL_IDOSO}      t7.teste@vidaativa.com
${SENHA_IDOSO}      123456789

*** Test Cases ***
CT01 - T7 Visual: Deve bloquear submissao sem aceitar o termo medico
    Go To                            ${URL_QUIZ}
    Wait Until Element Is Visible    ${BTN_SALVAR}    timeout=10s
    Select From List By Value        ${SELECT_P1}    3
    Select From List By Value        ${SELECT_P2}    4
    Click Button                     ${BTN_SALVAR}
    Wait Until Element Is Visible    ${MSG_ERRO}    timeout=5s
    Element Should Contain           ${MSG_ERRO}    obrigatório aceitar

CT02 - T7 Visual: Deve processar avaliacao com sucesso com todas as perguntas respondidas
    Go To                            ${URL_QUIZ}
    Wait Until Element Is Visible    ${BTN_SALVAR}    timeout=10s
    Select Checkbox                  ${CHECK_TERMO}
    Select From List By Value        ${SELECT_P1}    3
    Select From List By Value        ${SELECT_P2}    4
    Click Button                     ${BTN_SALVAR}
    Handle Alert                     action=ACCEPT
    Wait Until Location Is           http://localhost:5173/dashboard    timeout=10s

*** Keywords ***
Logar no Sistema como Idoso Sem Quiz
    Open Browser    ${URL_LOGIN}    ${BROWSER}    options=add_argument("--incognito")
    Maximize Browser Window
    Set Selenium Speed    0.3 seconds
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s
    Input Text        ${INPUT_EMAIL}    ${EMAIL_IDOSO}
    Input Password    ${INPUT_SENHA}    ${SENHA_IDOSO}
    Click Button    ${BTN_LOGIN}
    Wait Until Location Is    ${URL_QUIZ}    timeout=10s

Fechar o Navegador
    Close Browser
```

## 7. Relatório de Execução de Testes
Comando de execução utilizado: `robot visual_avaliacao_inicial.robot`

|Item | Valor|
|-- | --|
|Ferramenta | Robot Framework|
|Biblioteca | SeleniumLibrary|
|Navegador | Google Chrome|
|Ambiente | Localhost|
|URL | http://localhost:5173/quiz|
|Data de execução | 17/06/2026|

### Evidências dos Casos de Teste (Interface)
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :---: |
| **CT01 - Termo em branco** | Retenção do formulário e exibição de erro | Formulário retido e erro exibido | **Aprovado**  |
| **CT02 - Avaliação válida** | Redirecionamento para o dashboard | Redirecionou com sucesso | **Aprovado**  |

### Resumo dos Resultados (Interface)
| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 2 | 2 | 0 |

### Saída do Terminal (Interface Visual)
```text
==============================================================================
Visual Avaliacao Inicial                                                         
==============================================================================
CT01 - T7 Visual: Deve bloquear submissao sem aceitar o termo medico... | PASS |
------------------------------------------------------------------------------
CT02 - T7 Visual: Deve processar avaliacao com sucesso com todas as...  | PASS |
------------------------------------------------------------------------------
Visual Avaliacao Inicial                                                | PASS |
2 tests, 2 passed, 0 failed
==============================================================================
```
