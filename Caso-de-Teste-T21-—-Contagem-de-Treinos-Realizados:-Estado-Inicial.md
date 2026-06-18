# Especificação e Relatório de Testes: Contagem de Treinos Realizados – Estado Inicial (T21)

**Responsável:** Eduardo Luciano
**Foco:** RN07 e RF13 – Estado inicial do painel e validação de conta sem treinos.
**Pré-condição:** Usuário recém-cadastrado (`antonio0@yahoo.com`) sem histórico de treinos cadastrados, devidamente autenticado.
**Entrada Válida:** Fluxo de navegação regular da Dashboard para a tela "Meu Progresso".
**Resultado Esperado:** O sistema deve carregar a Dashboard com os dados clínicos do usuário e, ao acessar o progresso, exibir explicitamente a mensagem informando que nenhum treino foi realizado.

---

### 1. Teste de Interface (Robot)

A validação a nível de interface garante que as telas se comportem corretamente diante de uma conta sem histórico. O teste foi reestruturado em dois passos: primeiro, garantir o login e o carregamento do cabeçalho customizado na Dashboard (`/dashboard`); segundo, testar a transição e a renderização do estado vazio (*empty state*) do HTML na tela de histórico (`/historico`).

**Tabela de Partição de Equivalência**
Interface: Dashboard e Progresso (`http://localhost:5173`)

| Id | Descrição | Valores | Caso de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Acesso à Dashboard | Conta sem histórico | Login no Sistema | Exibição do título real "Painel Vida Ativa". |
| 2 | Estado Inicial de Treinos | Histórico vazio (0) | Navegar para "Meu Progresso" | Exibição do texto de alerta e botão de retorno. |

---

### 2. Implementação dos testes (Robot Framework)

**Suite de Teste:** `contagem_treinos_inicial.robot`

```robot
*** Settings ***
Documentation     Suite de testes para validar a dashboard e a tela de progresso para novos usuários.
Library           SeleniumLibrary
Test Setup        Abrir Navegador Na Tela De Login
Test Teardown     Close Browser

*** Variables ***
${URL_LOGIN}             http://localhost:5173
${URL_DASHBOARD}         http://localhost:5173/dashboard
${URL_PROGRESSO}         http://localhost:5173/historico
${NAVEGADOR}             edge

# Usuário: Novo usuário sem histórico de treinos
${USER_NOVO}             antonio0@yahoo.com
${SENHA_NOVO}            antonio

# Locators - Login
${CAMPO_EMAIL}           id=email
${CAMPO_SENHA}           id=senha
${BOTAO_LOGIN}           id=btnlogin

# Locators - Dashboard e Menu
${TITULO_DASHBOARD}      xpath=//h1[contains(text(), 'Painel Vida Ativa')]
${LINK_MEU_PROGRESSO}    xpath=//a[@href="/historico" and text()="Meu Progresso"]

# Locators - Tela Meu Progresso (Baseado no HTML fornecido)
${MENSAGEM_VAZIA}        xpath=//p[contains(text(), 'Você ainda não realizou nenhum treino')]
${BOTAO_VOLTAR_INICIO}   xpath=//*[contains(text(), 'Voltar para o Início')]

*** Test Cases ***
CT01: Validar Acesso a Dashboard Para Novo Usuario
    [Documentation]    Testa se o novo usuário faz login e acessa o painel com sucesso.
    Fazer Login No Sistema    ${USER_NOVO}    ${SENHA_NOVO}
    
    Wait Until Location Is          ${URL_DASHBOARD}       timeout=5s
    Wait Until Element Is Visible   ${TITULO_DASHBOARD}    timeout=5s

CT02: Validar Tela Meu Progresso Vazia Para Novo Usuario
    [Documentation]    Testa se a tela de histórico exibe a mensagem correta de estado vazio.
    Fazer Login No Sistema    ${USER_NOVO}    ${SENHA_NOVO}
    
    # Aguarda a dashboard carregar e clica no menu "Meu Progresso"
    Wait Until Element Is Visible    ${TITULO_DASHBOARD}      timeout=5s
    Wait Until Element Is Visible    ${LINK_MEU_PROGRESSO}    timeout=5s
    Click Element                    ${LINK_MEU_PROGRESSO}
    
    # Valida o redirecionamento e o texto do HTML fornecido
    Wait Until Location Is           ${URL_PROGRESSO}         timeout=5s
    Wait Until Element Is Visible    ${MENSAGEM_VAZIA}        timeout=5s
    Wait Until Element Is Visible    ${BOTAO_VOLTAR_INICIO}    timeout=5s

*** Keywords ***
Abrir Navegador Na Tela De Login
    Open Browser    ${URL_LOGIN}    ${NAVEGADOR}
    Maximize Browser Window
    Wait Until Element Is Visible    ${CAMPO_EMAIL}    timeout=5s

Fazer Login No Sistema
    [Arguments]     ${email_usuario}    ${senha_usuario}
    Input Text      ${CAMPO_EMAIL}      ${email_usuario}
    Input Text      ${CAMPO_SENHA}      ${senha_usuario}
    Click Button    ${BOTAO_LOGIN}

### 3. Relatório de Execução de Testes

Comando de execução utilizado: `robot contagem_treinos_inicial.robot`

| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Edge |
| **Ambiente** | Localhost |
| **Data de execução** | 18/06/2026 |

**Evidências dos Casos de Teste (Interface)**

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **CT01 - Validar Acesso a Dashboard** | Redirecionamento correto para `/dashboard` e validação do título "Painel Vida Ativa". | Painel carregado e título validado em menos de 5 segundos. | **Aprovado** |
| **CT02 - Validar Tela Meu Progresso Vazia** | Transição para `/historico` exibindo a mensagem de texto estruturada no contêiner flex e botão visível. | Texto "Você ainda não realizou nenhum treino..." localizado e exibido com sucesso. | **Aprovado** |

<img width="629" height="151" alt="Captura de tela 2026-06-18 011939" src="https://github.com/user-attachments/assets/19b2c5cd-ac3a-4b6d-9f98-54e08c313e2f" />

**Resumo dos Resultados (Interface)**

| Total de Testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 2 | 2 | 0 |