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

> [Clique aqui para visualizar o Log.html](https://htmlpreview.github.io/?https://github.com/endyyxs/Vida-Ativa/blob/main/teste_de_interface/log.html)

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