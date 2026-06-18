## Especificação e Relatório de Testes: Questionário Inicial de Avaliação (T7)

* **Responsável:** Eduardo Lopes
* **Foco:** RN01 e US01 – Avaliação inicial obrigatória antes de acessar as rotinas.

---

### 1. Modelagem de Teste de API - Particionamento de Equivalência (EP)

**Endpoint:** `POST /api/usuarios/:id/avaliacao`

**Partições de Equivalência - Campos do Formulário**

| ID Partição | Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
| :--- | :--- | :--- | :--- |
| **P1** | Termo Médico | Booleano `true` | Booleano `false` ou campo ausente. |
| **P2** | Perguntas do Quiz | Array numérico preenchido. Ex: `[3, 4]`. | Array vazio ou valores ausentes. |

**Casos de Teste**

**CT01 - Partição P1: Termo Médico Não Aceito (Falha)**
```json
{
  "aceitouAvisoMedico": false,
  "respostas": [3, 4],
  "limitacoesFisicas": []
}
Resultado esperado: O sistema bloqueia a submissão e exige o aceite do termo de responsabilidade médica.

CT02 - Partição P1 e P2: Inserção de Dados Válidos (Sucesso)
{
  "aceitouAvisoMedico": true,
  "respostas": [3, 4],
  "limitacoesFisicas": []
}
Resultado esperado: Avaliação processada com sucesso, perfil clínico definido no banco Neon e acesso às rotinas liberado.
2. Documentação da API
Endpoint: Avaliação Inicial POST /api/usuarios/:id/avaliacao

Descrição: Submete as respostas do quiz de saúde de um usuário idoso, aceita o termo médico e define seu perfil clínico. O endpoint intercepta payloads que não possuam o aceite do termo de segurança.

Requisição Headers: Content-Type: application/json

Body:
{
  "aceitouAvisoMedico": "boolean",
  "respostas": "array",
  "limitacoesFisicas": "array"
}
Respostas

200 - Sucesso
{
  "mensagem": "Avaliação processada com sucesso!",
  "perfil": "ATIVO_LEVE",
  "usuario": { 
      "id": "...", 
      "perfil_clinico": "ATIVO_LEVE" 
  }
}
400 - Requisição Inválida (Termo não aceito)
{
  "error": "É obrigatório aceitar o aviso de responsabilidade médica para prosseguir."
}
3. Implementação dos Testes de API (Robot Framework)
Suite de Teste: api_avaliacao_inicial.robot
*** Settings ***
Library         RequestsLibrary
Library         Collections

Suite Setup     Criar Sessao API
Suite Teardown  Delete All Sessions

*** Variables ***
${BASE_URL}         http://localhost:3000/api
${USUARIO_ID}       ${EMPTY}
${EMAIL_TESTE}      t7.teste@vidaativa.com
${SENHA_TESTE}      123456789

*** Test Cases ***
CT01 - T7: Deve retornar erro 400 ao submeter avaliacao sem aceitar o termo medico
    [Documentation]    RN01 / US01 — Entrada Inválida: Aviso médico não aceito.
    ${respostas}=       Create List    ${3}    ${4}
    ${limitacoes}=      Create List
    ${body}=    Create Dictionary    aceitouAvisoMedico=${False}    respostas=${respostas}    limitacoesFisicas=${limitacoes}
    ${response}=    POST On Session    vidaativa    /usuarios/${USUARIO_ID}/avaliacao    json=${body}    expected_status=400
    Dictionary Should Contain Key    ${response.json()}    error

CT02 - T7: Deve processar a avaliacao com sucesso com todas as perguntas respondidas
    [Documentation]    RN01 / US01 — Entrada Válida: Todas as perguntas respondidas e termo aceito.
    ${respostas}=       Create List    ${3}    ${4}
    ${limitacoes}=      Create List
    ${body}=    Create Dictionary    aceitouAvisoMedico=${True}    respostas=${respostas}    limitacoesFisicas=${limitacoes}
    ${response}=    POST On Session    vidaativa    /usuarios/${USUARIO_ID}/avaliacao    json=${body}    expected_status=200
    Dictionary Should Contain Key    ${response.json()}    perfil

*** Keywords ***
Criar Sessao API
    Create Session    vidaativa    ${BASE_URL}    verify=${False}
    ${login_body}=    Create Dictionary    email=${EMAIL_TESTE}    senha=${SENHA_TESTE}
    ${login_resp}=    POST On Session    vidaativa    /usuarios/login    json=${login_body}    expected_status=200
    ${usuario}=    Get From Dictionary    ${login_resp.json()}    usuario
    ${id}=         Get From Dictionary    ${usuario}              id
    Set Suite Variable    ${USUARIO_ID}    ${id}

4. Relatório de Execução de Testes de API (Evidências)
Ambiente: Local (localhost / Banco Neon)

Data de execução: 17/06/2026

Resultados por Caso de Teste
<html>
<body>
<!--StartFragment--><html><head></head><body>
Caso de Teste | Expected | Obtained | Status
-- | -- | -- | --
CT01 (Termo Não Aceito) | 400 | 400 | APROVADO
CT02 (Dados Válidos) | 200 | 200 | APROVADO

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body>
Total de Testes | Aprovados | Reprovados
-- | -- | --
2 | 2 | 0

</body></html><!--EndFragment-->
</body>
</html>

Saída do Terminal (API)
==============================================================================
Api Avaliacao Inicial
==============================================================================
CT01 - T7: Deve retornar erro 400 ao submeter avaliacao sem aceita... | PASS |
------------------------------------------------------------------------------
CT02 - T7: Deve processar a avaliacao com sucesso com todas as per... | PASS |
------------------------------------------------------------------------------
Api Avaliacao Inicial                                                 | PASS |
2 tests, 2 passed, 0 failed
==============================================================================

5. Teste de Interface (Robot)
A nível de interface, validamos se o bloqueio nativo do backend reflete corretamente na exibição da mensagem de erro na tela ao tentar submeter o formulário sem o aceite médico, bem como o correto redirecionamento quando tudo está válido.

Tabela de Decisão

Interface: Tela de Avaliação Inicial (http://localhost:5173/quiz)
<html>
<body>
<!--StartFragment--><html><head></head><body>
Condição / Regra | CT01 (Bloqueio) | CT02 (Sucesso)
-- | -- | --
R1 - Termo médico marcado | N | S
R2 - Perguntas respondidas | S | S
Resultado Esperado | Exibe erro e barra submissão | Avaliação concluída com redirecionamento

</body></html><!--EndFragment-->
</body>
</html>
Implementação dos testes (Robot Framework)
Suite de Teste: visual_avaliacao_inicial.robot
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

Relatório de Execução de Testes
Comando de execução utilizado: robot visual_avaliacao_inicial.robot
<html>
<body>
<!--StartFragment--><html><head></head><body>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:5173/quiz
Data de execução | 17/06/2026

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body>
Caso de Teste | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | --
CT01 - Termo em branco | Retenção do formulário e exibição de erro | Formulário retido e erro exibido | Aprovado
CT02 - Avaliação válida | Redirecionamento para o dashboard | Redirecionou com sucesso | Aprovado

</body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body>
Total de Testes | Aprovados | Reprovados
-- | -- | --
2 | 2 | 0

</body></html><!--EndFragment-->
</body>
</html>