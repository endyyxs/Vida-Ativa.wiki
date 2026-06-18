# Especificação e Relatório de Testes: Definição de Perfil e Status do Treino (T5 / T6)

**Responsável:** Enã Araújo  
**Foco:** RN-A02 e RN05 – Validação de Obrigatoriedade: Partições de dados estritas para classificação de Rotinas e Histórico de Treinos.

---

## 1. Modelagem de Teste de API - Partição de Equivalência (PE)

Endpoints: `POST /API/rotinas` e `POST /API/usuarios/:id/historico`

### Partições e Fronteiras de Limite
A regra de negócio exige que atributos fundamentais de classificação do sistema não sejam nulos ou vazios. O Perfil Alvo da rotina e o Status de Conclusão do treino devem estar estritamente contidos em partições válidas pré-determinadas.

| ID Borda | Tipo de Partição | Valor Avaliado | Resultado Esperado |
| :---: | :--- | :---: | :--- |
| **PE-01** | Partição Válida (Perfil) | `"ATIVO_LEVE"` | Sucesso (201) |
| **PE-02** | Partição Inválida (Perfil) | `""` (Vazio) | Erro (400) |
| **PE-03** | Partição Válida (Status) | `"CONCLUIDO"` | Sucesso (201) |
| **PE-04** | Partição Inválida (Status) | `""` (Vazio) | Erro (400) |

---

## 2. Teste de Interface (Robot Framework)

A automação utiliza o `Robot Framework` com a `SeleniumLibrary` para validar que a interface (`React`) aplica as travas de negócio, impedindo a submissão de payloads nulos ou inválidos.

### Implementação (particoes_equivalencia.robot)

```robot
*** Settings ***
Library         SeleniumLibrary
Library         String

Suite Setup     Dado que o administrador realiza o login e acessa a tela de cadastro de rotinas
Suite Teardown  Fechar o Navegador

*** Test Cases ***
CT01 - Deve realizar o cadastro da rotina com o perfil alvo validado
    [Setup]    Acessar a pagina de cadastro de rotinas
    Dado que o administrador informa o nome da rotina            Treino com Perfil
    E informa a duracao total da rotina                          20
    E seleciona o perfil alvo                                    ATIVO_LEVE
    E seleciona o primeiro exercicio da lista
    Quando solicitar o salvamento
    Entao o sistema deve redirecionar para a listagem de rotinas

CT02 - Deve reter o envio do formulario se o perfil alvo estiver vazio
    [Setup]    Acessar a pagina de cadastro de rotinas
    Dado que o administrador informa o nome da rotina            Treino Sem Perfil
    E informa a duracao total da rotina                          20
    E seleciona o perfil alvo                                    ${EMPTY}
    E seleciona o primeiro exercicio da lista
    Quando solicitar o salvamento
    Entao a interface deve reter o envio impedindo o redirecionamento

## 2. Documentação da API

**Endpoints:** * `POST /API/rotinas` (Criação de Rotina)
* `POST /API/usuarios/:id/historico` (Registro de Treino)

**Descrição:** Intercepta e processa requisições de criação de rotinas e gravação de logs, validando a integridade das partições de dados essenciais para o funcionamento do sistema.

### Requisição
Headers: `Content-Type: application/json`

### Respostas

**201 - Sucesso**
```json
{
  "status": "sucesso",
  "mensagem": "Operação realizada com sucesso!"
}
```

**400 - Requisição Inválida (Violação de Regra)**
```json
{
  "status": "erro",
  "mensagem": "Erro de validação: O campo é obrigatório e não pode estar vazio."
}
```

---

## 3. Implementação no Postman

**Headers:** `Content-Type = application/json`

### Caso de Teste 01 - Sucesso (Perfil Preenchido - T5)
URL: `POST http://localhost:3000/API/rotinas`

Body (Request):
```json
{
  "nome": "Treino de Adaptação",
  "duracao_total": 20,
  "perfil_alvo": "ATIVO_LEVE",
  "exerciciosIds": ["d05c7856-edeb-4c0a-be7c-e6eb96c28ce8"]
}
```

Testes (Postman - Tests):
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
```

### Caso de Teste 02 - Falha (Perfil Vazio - T5)
URL: `POST http://localhost:3000/API/rotinas`

Body (Request):
```json
{
  "nome": "Treino Indefinido",
  "duracao_total": 20,
  "perfil_alvo": "",
  "exerciciosIds": ["d05c7856-edeb-4c0a-be7c-e6eb96c28ce8"]
}
```

Testes (Postman - Tests):
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

### Caso de Teste 03 - Sucesso (Status Preenchido - T6)
URL: `POST http://localhost:3000/API/usuarios/:id/historico`

Body (Request):
```json
{
  "rotina_id": "6060f9de-6859-4a3d-b132-9b4eb18eebf6",
  "esforco": "FACIL",
  "status_conclusao": "CONCLUIDO"
}
```

Testes (Postman - Tests):
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
```

### Caso de Teste 04 - Falha (Status Vazio - T6)
URL: `POST http://localhost:3000/API/usuarios/:id/historico`

Body (Request):
```json
{
  "rotina_id": "6060f9de-6859-4a3d-b132-9b4eb18eebf6",
  "esforco": "FACIL",
  "status_conclusao": ""
}
```

Testes (Postman - Tests):
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

## 4. Relatório de Execução de Testes de API (Evidências)

**Ambiente:** Local (localhost / Banco Neon)  
**Data de execução:** 18/06/2026

**Atenção Analítica:** Os testes automatizados da API revelaram falhas estruturais (bugs). O sistema aplicou um *fallback* silencioso para "SEDENTARIO" no CT02 e aceitou inserção nula no CT04.

### Resultados por Caso de Teste

| Caso de Teste | Esperado (Expected) | Obtido (Obtained) | Status |
| :--- | :---: | :---: | :---: |
| **CT01 (Perfil Válido)** | 201 | 201 | Status: APROVADO |
| **CT02 (Perfil Inválido)** | 400 | 201 | Status: REPROVADO (Bug) |
| **CT03 (Status Válido)** | 201 | 201 | Status: APROVADO |
| **CT04 (Status Inválido)** | 400 | 201 | Status: REPROVADO (Bug) |

### Resumo Geral (API)

| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 4 | 2 | 2 |

---

## 5. Teste de Interface (Robot Framework)

Na interface do sistema, campos mapeados como obrigatórios pelas regras de negócio utilizam validações de estado no React e propriedades nativas para impedir a submissão de payloads nulos. O teste automatizado simula a interação do usuário deixando as partições vazias intencionalmente para validar que o formulário bloqueie a navegação.

### Tabela de Decisão

Interface 1: Tela de Cadastro de Rotinas (`http://localhost:5173/admin/rotina/nova`)  
Interface 2: Tela de Conclusão de Treino (`http://localhost:5173/treino/concluir`)

| Condição / Regra | CT01 (Sucesso - T5) | CT02 (Bloqueio - T5) | CT03 (Sucesso - T6) | CT04 (Bloqueio - T6) | 
| :--- | :--- | :--- | :--- | :--- |
| R1 - Perfil Alvo selecionado | S | N (Vazio) | - | - | 
| R2 - Status de Treino selecionado | - | - | S | N (Vazio) | 
| Resultado Esperado | Cadastro realizado com sucesso | Formulário retido na tela | Log registrado com sucesso | Formulário retido na tela |

### Implementação dos Testes de interface

Suite de Teste: `particoes_equivalencia.robot`

```robot
*** Settings ***
Library         SeleniumLibrary
Library         String

# Abre o navegador e faz o login apenas uma vez para toda a suíte
Suite Setup     Abrir Navegador e Logar
# Fecha o navegador ao fim de tudo
Suite Teardown  Close Browser

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_ROTINA}       http://localhost:5173/admin/rotina/nova
${URL_TREINO}       http://localhost:5173/treino/concluir
${BROWSER}          chrome

# Elementos Login
${INPUT_EMAIL}      id=email
${INPUT_SENHA}      id=senha
${BTN_LOGIN}        id=btnlogin

# Elementos Rotina
${INPUT_NOME}       id=nomeRotina
${INPUT_DURACAO}    id=duracao
${SELECT_PERFIL}    id=perfilClinico
${BTN_SALVAR_R}     id=btnSalvar

# Elementos Treino
${SELECT_ESFORCO}   id=percepcaoEsforco
${SELECT_STATUS}    id=statusConclusao
${BTN_SALVAR_T}     id=btnSalvarTreino

*** Test Cases ***
CT01 - Deve realizar o cadastro da rotina com o perfil alvo validado
    Dado que o administrador acessa a tela de nova rotina
    E informa o nome da rotina            Treino com Perfil
    E informa a duracao total             20
    E seleciona o perfil alvo             ATIVO_LEVE
    Quando solicitar o salvamento da rotina
    Entao o sistema deve redirecionar para a listagem

CT02 - Deve reter o envio do formulario se o perfil alvo estiver vazio
    Dado que o administrador acessa a tela de nova rotina
    E informa o nome da rotina            Treino Sem Perfil
    E informa a duracao total             20
    E deixa o perfil alvo em branco
    Quando solicitar o salvamento da rotina
    Entao a interface deve reter o envio impedindo o redirecionamento

CT03 - Deve realizar o registro do treino com o status de conclusao validado
    Dado que o idoso acessa a tela de conclusao de treino
    E seleciona a percepcao de esforco    FACIL
    E seleciona o status de conclusao     CONCLUIDO
    Quando solicitar o salvamento do log de treino
    Entao o sistema deve redirecionar para a dashboard

CT04 - Deve reter o envio do log de treino se o status de conclusao estiver vazio
    Dado que o idoso acessa a tela de conclusao de treino
    E seleciona a percepcao de esforco    FACIL
    E deixa o status de conclusao em branco
    Quando solicitar o salvamento do log de treino
    Entao a interface deve reter o envio do log impedindo o redirecionamento

*** Keywords ***
Abrir Navegador e Logar
    Open Browser    ${URL_LOGIN}    ${BROWSER}    options=add_argument("--incognito")
    Maximize Browser Window
    Set Selenium Speed    0.3 seconds  

    # Passa pelo bloqueio de segurança (Login)
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s
    Input Text       ${INPUT_EMAIL}    dsimoess@teste.com
    Input Password   ${INPUT_SENHA}    123456789
    Click Button     ${BTN_LOGIN}
    
    # Aguarda o redirecionamento pós-login concluir
    Sleep    2s

Dado que o administrador acessa a tela de nova rotina
    Go To    ${URL_ROTINA}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s

Dado que o idoso acessa a tela de conclusao de treino
    Go To    ${URL_TREINO}
    Wait Until Element Is Visible    ${SELECT_ESFORCO}    timeout=5s

E informa o nome da rotina
    [Arguments]    ${nome}
    Clear Element Text    ${INPUT_NOME}
    Input Text            ${INPUT_NOME}    ${nome}

E informa a duracao total
    [Arguments]    ${duracao}
    Clear Element Text    ${INPUT_DURACAO}
    Input Text            ${INPUT_DURACAO}    ${duracao}

E seleciona o perfil alvo
    [Arguments]    ${perfil}
    Select From List By Value    ${SELECT_PERFIL}    ${perfil}

E deixa o perfil alvo em branco
    Select From List By Value    ${SELECT_PERFIL}    ${EMPTY}

E seleciona a percepcao de esforco
    [Arguments]    ${esforco}
    Select From List By Value    ${SELECT_ESFORCO}    ${esforco}

E seleciona o status de conclusao
    [Arguments]    ${status}
    Select From List By Value    ${SELECT_STATUS}    ${status}

E deixa o status de conclusao em branco
    Select From List By Value    ${SELECT_STATUS}    ${EMPTY}

Quando solicitar o salvamento da rotina
    Click Button    ${BTN_SALVAR_R}

Quando solicitar o salvamento do log de treino
    Click Button    ${BTN_SALVAR_T}

Entao o sistema deve redirecionar para a listagem
    Location Should Not Be    ${URL_ROTINA}

Entao a interface deve reter o envio impedindo o redirecionamento
    Location Should Be        ${URL_ROTINA}

Entao o sistema deve redirecionar para a dashboard
    Location Should Not Be    ${URL_TREINO}

Entao a interface deve reter o envio do log impedindo o redirecionamento
    Location Should Be        ${URL_TREINO}
```

### Relatório de Execução de Testes de Interface

**Comando de execução utilizado:** `robot particoes_equivalencia.robot`

| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Google Chrome |
| **Ambiente** | Localhost |
| **URL** | `http://localhost:5173` |
| **Data de execução** | 18/06/2026 |

**Evidencias de testes**

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **CT01 - Perfil Válido (T5)** | Redirecionamento para a listagem | Redirecionou com sucesso | Aprovado |
| **CT02 - Perfil Inválido (T5)** | Retenção do formulário na tela | Formulário retido | Aprovado |
| **CT03 - Status Válido (T6)** | Redirecionamento para a dashboard | Redirecionou com sucesso | Aprovado |
| **CT04 - Status Inválido (T6)** | Retenção do formulário na tela | Formulário retido | Aprovado |

<img width="567" height="151" alt="image" src="https://github.com/user-attachments/assets/985da863-7883-42ce-97dc-64b6b92004f9" />


**Resumo geral Interface**

| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 4 | 4 | 0 |

**Conclusão:** Os testes automatizados via Robot Framework ratificam que a obrigatoriedade das partições de dados (Perfil Alvo e Status de Conclusão) está sendo validada com sucesso pelo *client-side*, impedindo o tráfego de cargas nulas para a API.