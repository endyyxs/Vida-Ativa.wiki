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
Resultado esperado: O banco Neon intercepta a restrição de Chave Estrangeira (FK) e bloqueia a inserção de histórico retornando erro no servidor.

CT02 - Partição P2: Transição de Estado de N para N+1 (Sucesso)
{
  "rotina_id": "8d3f9394-319d-43d6-af00-e8296038a794",
  "esforco": "MODERADO"
}
2. Documentação da API
Endpoint: Histórico de Treinos POST /api/usuarios/:id/historico

Descrição: Salva um novo treino realizado por um idoso, contabilizando sua percepção de esforço e associando a rotina executada, engatilhando o incremento de dias ativos.

Requisição Headers: Content-Type: application/json

Body:
{
  "rotina_id": "string (UUID)",
  "esforco": "string (ENUM)"
}
Respostas 201 - Criado
{
  "mensagem": "Treino registrado no histórico!"
}
500/400 - Requisição Inválida (Usuário inexistente)
{
  "error": "Erro ao salvar histórico."
}
3. Implementação dos Testes de API (Robot Framework)
Suite de Teste: api_contagem_dias_ativos.robot

*** Settings ***
Library         RequestsLibrary
Library         Collections
Suite Setup     Criar Sessao e Preparar Usuario de Teste
Suite Teardown  Delete All Sessions

*** Variables ***
${BASE_URL}         http://localhost:3000/api
${EMAIL_IDOSO}      t20.teste@vidaativa.com
${SENHA_IDOSO}      123456789
${USUARIO_ID}       ${EMPTY}
${ROTINA_ID}        ${EMPTY}

*** Test Cases ***
CT01 - T20: Deve retornar erro ao tentar salvar historico de usuario inexistente
    [Documentation]    RF13 / RN07 — Entrada Inválida: ID de usuário inexistente no banco.
    ${body}=    Create Dictionary    rotina_id=8d3f9394-319d-43d6-af00-e8296038a794    esforco=MODERADO
    ${response}=    POST On Session    vidaativa    /usuarios/00000000-0000-0000-0000-000000000000/historico    json=${body}    expected_status=any
    Should Not Be Equal As Integers    ${response.status_code}    201

CT02 - T20: Deve registrar o primeiro treino e o historico deve ter exatamente 1 entrada
    [Documentation]    RF13 / RN07 — Entrada Válida: Usuário completa o primeiro treino do dia.
    ${hist_antes}=    GET On Session    vidaativa    /usuarios/${USUARIO_ID}/historico    expected_status=200
    ${contagem_antes}=    Get Length    ${hist_antes.json()}

    ${body}=    Create Dictionary    rotina_id=${ROTINA_ID}    esforco=MODERADO
    ${response}=    POST On Session    vidaativa    /usuarios/${USUARIO_ID}/historico    json=${body}    expected_status=201

    ${hist_depois}=    GET On Session    vidaativa    /usuarios/${USUARIO_ID}/historico    expected_status=200
    ${contagem_depois}=    Get Length    ${hist_depois.json()}

    ${esperado}=    Evaluate    ${contagem_antes} + 1
    Should Be Equal As Integers    ${contagem_depois}    ${esperado}

*** Keywords ***
Criar Sessao e Preparar Usuario de Teste
    Create Session    vidaativa    ${BASE_URL}    verify=${False}
    ${login_body}=    Create Dictionary    email=${EMAIL_IDOSO}    senha=${SENHA_IDOSO}
    ${login_resp}=    POST On Session    vidaativa    /usuarios/login    json=${login_body}    expected_status=200
    ${usuario}=    Get From Dictionary    ${login_resp.json()}    usuario
    ${id}=         Get From Dictionary    ${usuario}              id
    Set Suite Variable    ${USUARIO_ID}    ${id}
    
    ${params}=          Create Dictionary    usuarioId=${id}
    ${rotinas_resp}=    GET On Session    vidaativa    /rotinas/recomendadas    params=${params}    expected_status=200
    ${rotinas}=    Set Variable    ${rotinas_resp.json()}
    ${primeira_rotina}=    Get From List    ${rotinas}    0
    ${rid}=    Get From Dictionary    ${primeira_rotina}    id
    Set Suite Variable    ${ROTINA_ID}    ${rid}

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="24" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">4. Relatório de Execução de Testes de API (Evidências)</h2><p data-path-to-node="25" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="25" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Ambiente:</b> Local (localhost / Banco Neon)</p><p data-path-to-node="26" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="26" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Data de execução:</b> 17/06/2026</p><h3 data-path-to-node="27" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Resultados por Caso de Teste</h3><ul data-path-to-node="28" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="28,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="28,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">CT01 (Usuário inexistente na API):</b> Expected ≠ 201 | Obtained 500/400 | Status: <b data-path-to-node="28,0,0" data-index-in-node="79" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">APROVADO</b></p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="28,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="28,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">CT02 (Incremento de Histórico):</b> Expected N+1 | Obtained N+1 | Status: <b data-path-to-node="28,1,0" data-index-in-node="70" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">APROVADO</b></p></li></ul><h3 data-path-to-node="29" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Resumo Geral</h3>
Total de Testes | Aprovados | Reprovados
-- | -- | --
2 | 2 | 0

<h3 data-path-to-node="31" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></h3></body></html><!--EndFragment-->
</body>
</html>

Saída do Terminal (API)
Plaintext
==============================================================================
Api Contagem Dias Ativos                                                      
==============================================================================
CT01 - T20: Deve retornar erro ao tentar salvar historico de usuar... | PASS |
------------------------------------------------------------------------------
CT02 - T20: Deve registrar o primeiro treino e o historico deve te... | PASS |
------------------------------------------------------------------------------
Api Contagem Dias Ativos                                              | PASS |
2 tests, 2 passed, 0 failed
==============================================================================

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="34" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">5. Teste de Interface (Robot)</h2><p data-path-to-node="35" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">No teste de interface verificamos o reflexo visual da contagem: de um calendário vazio e inativo para o aparecimento do primeiro "Dia Ativo" no front-end após a execução completa da rotina e envio do feedback.</p><h3 data-path-to-node="36" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Tabela de Decisão</h3><p data-path-to-node="37" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="37" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Interface: Tela de Histórico (<code data-path-to-node="37" data-index-in-node="30" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">http://localhost:5173/historico</code>)</b></p>
Condição / Regra | CT01 (Estado Inicial 0) | CT02 (Após Execução 1)
-- | -- | --
R1 - Treinos concluídos até agora | 0 | 1
Resultado Esperado | Mensagem de ausência de treinos | 1 card de treino com esforço exibido na tela

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="40" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">6. Implementação dos testes (Robot Framework)</h2><h3 data-path-to-node="41" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Suite de Teste: <code data-path-to-node="41" data-index-in-node="16" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">visual_contagem_dias_ativos.robot</code></h3><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c2446946785="" class="ng-tns-c2446946785-267 enable-luminous-code-block ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c2446946785="" class="code-block ng-tns-c2446946785-267 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_9f0abc06b14a0191&quot;,&quot;c_e7cb926346d8a170&quot;,null,&quot;rc_d18c91166e7e7972&quot;,null,null,&quot;pt&quot;,null,1,null,null,1,0]]" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiBsd_-1o-VAxUAAAAAHQAAAAAQmwY" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><div _ngcontent-ng-c2446946785="" class="formatted-code-block-internal-container ng-tns-c2446946785-267" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c2446946785="" class="animated-opacity ng-tns-c2446946785-267" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c2446946785="" class="code-block-decoration header-formatted gds-emphasized-body-m ng-tns-c2446946785-267 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c2446946785="" class="ng-tns-c2446946785-267" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Robot Framework</span><div _ngcontent-ng-c2446946785="" class="buttons ng-tns-c2446946785-267 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><gem-icon-button _ngcontent-ng-c2446946785="" tabindex="-1" type="onSurface" size="small" fonticonname="arrow_circle_down" theme="lm" arialabel="Baixar código" gemtooltip="Baixar código" class="mat-mdc-tooltip-trigger download-button ng-tns-c2446946785-267 gem-button gem-button-badge-size-small gem-button-size-small gem-button-type-on-surface lm-enabled ng-star-inserted" _nghost-ng-c1912178686="" aria-describedby="cdk-describedby-message-ng-1-101" cdk-describedby-host="ng-1" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1912178686="" maticonbutton="" matbadgeposition="after" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-badge mat-unthemed mat-badge-overlap mat-badge-above mat-badge-after mat-badge-small mat-badge-hidden ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-label="Baixar código" jslog="305704;track:generic_click,impression" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><gem-icon _ngcontent-ng-c1912178686="" _nghost-ng-c68776715="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><mat-icon _ngcontent-ng-c68776715="" role="img" class="mat-icon notranslate lm-icon-l lumi-symbols mat-ligature-font mat-icon-no-color ng-star-inserted" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="arrow_circle_down" data-mat-icon-namespace="lumi-symbols" fonticon="arrow_circle_down" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><!----><!----></gem-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----></gem-icon-button><!----><!----><!----><!----><!----><gem-icon-button _ngcontent-ng-c2446946785="" tabindex="-1" type="onSurface" size="small" fonticonname="copy" theme="lm" arialabel="Copiar o código" gemtooltip="Copiar o código" data-test-id="gem-copy-button" class="mat-mdc-tooltip-trigger copy-button ng-tns-c2446946785-267 gem-button gem-button-badge-size-small gem-button-size-small gem-button-type-on-surface lm-enabled ng-star-inserted" _nghost-ng-c1912178686="" aria-describedby="cdk-describedby-message-ng-1-102" cdk-describedby-host="ng-1" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1912178686="" maticonbutton="" matbadgeposition="after" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-badge mat-unthemed mat-badge-overlap mat-badge-above mat-badge-after mat-badge-small mat-badge-hidden ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-label="Copiar o código" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_9f0abc06b14a0191&quot;,&quot;c_e7cb926346d8a170&quot;,null,&quot;rc_d18c91166e7e7972&quot;,null,null,&quot;pt&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><gem-icon _ngcontent-ng-c1912178686="" _nghost-ng-c68776715="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><mat-icon _ngcontent-ng-c68776715="" role="img" class="mat-icon notranslate lm-icon-l lumi-symbols mat-ligature-font mat-icon-no-color ng-star-inserted" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="copy" data-mat-icon-namespace="lumi-symbols" fonticon="copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><!----><!----></gem-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----></gem-icon-button><!----><!----><!----><!----></div><!----><!----></div><!----><pre _ngcontent-ng-c2446946785="" class="ng-tns-c2446946785-267" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c2446946785="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c2446946785-267" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">*** Settings ***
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
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h2 data-path-to-node="44" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">7. Relatório de Execução de Testes</h2><p data-path-to-node="45" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Comando de execução utilizado: <code data-path-to-node="45" data-index-in-node="31" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">robot visual_contagem_dias_ativos.robot</code></p>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:5173/historico
Data de execução | 17/06/2026

<h3 data-path-to-node="51" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Saída do Terminal (Interface Visual)</h3><response-element class="" ng-version="0.0.0-PLACEHOLDER" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c2446946785="" class="ng-tns-c2446946785-268 enable-luminous-code-block ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><!----><div _ngcontent-ng-c2446946785="" class="code-block ng-tns-c2446946785-268 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_9f0abc06b14a0191&quot;,&quot;c_e7cb926346d8a170&quot;,null,&quot;rc_d18c91166e7e7972&quot;,null,null,&quot;pt&quot;,null,1,null,null,1,0]]" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiBsd_-1o-VAxUAAAAAHQAAAAAQogY" style="display: block; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><div _ngcontent-ng-c2446946785="" class="formatted-code-block-internal-container ng-tns-c2446946785-268" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c2446946785="" class="animated-opacity ng-tns-c2446946785-268" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c2446946785="" class="code-block-decoration header-formatted gds-emphasized-body-m ng-tns-c2446946785-268 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c2446946785="" class="ng-tns-c2446946785-268" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Plaintext</span><div _ngcontent-ng-c2446946785="" class="buttons ng-tns-c2446946785-268 ng-star-inserted" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><gem-icon-button _ngcontent-ng-c2446946785="" tabindex="-1" type="onSurface" size="small" fonticonname="arrow_circle_down" theme="lm" arialabel="Baixar código" gemtooltip="Baixar código" class="mat-mdc-tooltip-trigger download-button ng-tns-c2446946785-268 gem-button gem-button-badge-size-small gem-button-size-small gem-button-type-on-surface lm-enabled ng-star-inserted" _nghost-ng-c1912178686="" aria-describedby="cdk-describedby-message-ng-1-101" cdk-describedby-host="ng-1" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1912178686="" maticonbutton="" matbadgeposition="after" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-badge mat-unthemed mat-badge-overlap mat-badge-above mat-badge-after mat-badge-small mat-badge-hidden ng-star-inserted" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-label="Baixar código" jslog="305704;track:generic_click,impression" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><gem-icon _ngcontent-ng-c1912178686="" _nghost-ng-c68776715="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><mat-icon _ngcontent-ng-c68776715="" role="img" class="mat-icon notranslate lm-icon-l lumi-symbols mat-ligature-font mat-icon-no-color ng-star-inserted" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="arrow_circle_down" data-mat-icon-namespace="lumi-symbols" fonticon="arrow_circle_down" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><!----><!----></gem-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-ripple mat-mdc-button-ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----></gem-icon-button><!----><!----><!----><!----><!----><gem-icon-button _ngcontent-ng-c2446946785="" tabindex="-1" type="onSurface" size="small" fonticonname="copy" theme="lm" arialabel="Copiar o código" gemtooltip="Copiar o código" data-test-id="gem-copy-button" class="mat-mdc-tooltip-trigger copy-button ng-tns-c2446946785-268 gem-button gem-button-badge-size-small gem-button-size-small gem-button-type-on-surface lm-enabled ng-star-inserted" _nghost-ng-c1912178686="" aria-describedby="cdk-describedby-message-ng-1-102" cdk-describedby-host="ng-1" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><!----><button _ngcontent-ng-c1912178686="" maticonbutton="" matbadgeposition="after" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-badge mat-unthemed mat-badge-overlap mat-badge-above mat-badge-after mat-badge-small mat-badge-hidden ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-label="Copiar o código" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_9f0abc06b14a0191&quot;,&quot;c_e7cb926346d8a170&quot;,null,&quot;rc_d18c91166e7e7972&quot;,null,null,&quot;pt&quot;,null,1,null,null,1,0]];mutable:true" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><gem-icon _ngcontent-ng-c1912178686="" _nghost-ng-c68776715="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><mat-icon _ngcontent-ng-c68776715="" role="img" class="mat-icon notranslate lm-icon-l lumi-symbols mat-ligature-font mat-icon-no-color ng-star-inserted" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="copy" data-mat-icon-namespace="lumi-symbols" fonticon="copy" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></mat-icon><!----><!----><!----></gem-icon><!----><span class="mat-focus-indicator" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----></gem-icon-button><!----><!----><!----><!----></div><!----><!----></div><!----><pre _ngcontent-ng-c2446946785="" class="ng-tns-c2446946785-268" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c2446946785="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c2446946785-268" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">==============================================================================
Visual Contagem Dias Ativos                                                      
==============================================================================
CT01 - T20 Visual: Deve exibir mensagem de historico vazio antes d... | PASS |
------------------------------------------------------------------------------
CT02 - T20 Visual: Deve exibir 1 entrada no historico apos complet... | PASS |
------------------------------------------------------------------------------
Visual Contagem Dias Ativos                                           | PASS |
2 tests, 2 passed, 0 failed
==============================================================================</code></pre></div></div></div></code-block></response-element></body></html><!--EndFragment-->
</body>
</html>