# Especificação e Relatório de Testes: Cadastro de Exercício (T3)

**Responsável:** Douglas S.  
**Foco:** RN-A01 e Restrições – Consistência, Obrigatoriedade e Validação de Tipos no Cadastro de Exercícios pelo Administrador.

---

## 1. Modelagem de Teste de API - Particionamento de Equivalência (EP)

Endpoint:  `POST /API/exercicios`

### Partições de Equivalência - Campos do Formulário
| ID Partição | Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
| :---: | :--- | :--- | :--- |
| **P1** | Nome / Descrição | Strings preenchidas com caracteres válidos. | Campo em branco, nulo ou preenchido apenas com espaços. |
| **P2** | Dificuldade | Escolha restrita ao ENUM: `[FACIL, MODERADO, DIFICIL]`. | *Interface:* N/A (Bloqueio nativo).<br>*API:* Strings vazias ou valores fora do ENUM (Ex: `"MUITO_DIFICIL"`). |
| **P3** | Biotipo / Perfil | Escolha restrita ao ENUM: `[SEDENTARIO, ATIVO_LEVE]`. | *Interface:* N/A (Bloqueio nativo).<br>*API:* Valores fora do escopo clínico aceito. |

### Casos de Teste 

#### CT01 - Partição P1, P2 e P3: Inserção de Dados Válidos (Sucesso)
```json
{
  "nome": "Agachamento Livre",
  "descricao": "Mantenha os pés alinhados aos ombros e desça o quadril.",
  "dificuldade": "FACIL",
  "contraindicacoes": "Dores agudas nos joelhos",
  "video_url": "[https://youtube.comexemplo](https://youtube.com/)"
}
```

Resultado esperado: Exercício atualizado/cadastrado com sucesso no banco Neon.

#### CT02 - Partição P1: Campo Obrigatório em Branco (Falha)
```json
{
  "nome": "",
  "descricao": "Executar o movimento com halteres leves.",
  "dificuldade": "MODERADO",
  "contraindicacoes": "",
  "video_url": ""
}
```
Resultado esperado: O sistema bloqueia o salvamento e exige as informações obrigatórias.

CT03 - Partição P2: Valor de Escolha Inválido via Requisição Directa (Falha de API)
```json
{
  "nome": "Desenvolvimento de Ombros",
  "descricao": "Elevação vertical de halteres.",
  "dificuldade": "EXTREMAMENTE_DIFICIL",
  "contraindicacoes": "",
  "video_url": ""
}
```
Resultado esperado: A API intercepta o valor inválido que quebraria as restrições do banco de dados e recusa a requisição.

## 2. Documentação da API
Endpoint: Cadastro de Exercício POST /exercicios/
# Descrição: Atualiza os dados de um exercício no sistema. Garante que campos de texto não sejam nulos e que seleções sigam os padrões clínicos estritos da base de dados Neon.

Requisição
Headers: Content-Type: application/json

Body:

```json
{
  "nome": "string",
  "descricao": "string",
  "dificuldade": "string",
  "contraindicacoes": "string",
  "video_url": "string"
}
```
Respostas
200 - Sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Exercício Cadastrado com sucesso!"
}
```
400 - Requisição Inválida (Campos nulos ou ENUM incorreto)

```json
{
  "status": "erro",
  "mensagem": "Erro ao salvar alterações: O campo nome é obrigatório ou o valor fornecido é inválido."
}
```
## 3. Implementação no Postman
URL: POST http://localhost:3000/API/exercicios/

Headers: Content-Type = application/json

#Caso de Teste 01 - Sucesso (Dados Válidos)
Body (Request):
```json
{
  "nome": "Abdominal Supra",
  "descricao": "Deitado de costas, flexione o tronco contraindo o abdômen.",
  "dificuldade": "FACIL",
  "contraindicacoes": "Hérnia de disco ativa",
  "video_url": "[https://video.com](https://video.com)"
}
```
Testes (Postman - Tests):
```
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Confirmação de sucesso no corpo da resposta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("sucesso");
});
```
#Caso de Teste 02 - Falha (Nome em Branco)
#Body (Request):
```json
{
  "nome": "",
  "descricao": "Instruções do exercício.",
  "dificuldade": "FACIL",
  "contraindicacoes": "",
  "video_url": ""
}
```
Testes (Postman - Tests):
```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de obrigatoriedade ativada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("obrigatório");
});
```
#Caso de Teste 03 - Falha (Dificulade em Branco)
#Body (Request):
```json
{
  "nome": "Triceps testa",
  "descricao": "Instruções do exercício.",
  "dificuldade": "",
  "contraindicacoes": "",
  "video_url": "https://video.com](https://video.com)"
}
```
Testes (Postman - Tests):
```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de obrigatoriedade ativada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("obrigatório");
});
```
#Caso de Teste 04 - Falha (Descrição em Branco)
#Body (Request):
```json
{
  "nome": "Triceps testa",
  "descricao": "",
  "dificuldade": "FACIL",
  "contraindicacoes": "",
  "video_url": "https://video.com](https://video.com)"
}
```
Testes (Postman - Tests):
```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de obrigatoriedade ativada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("obrigatório");
});
```
#Caso de Teste 05 - Falha (Video em Branco)
#Body (Request):
```json
{
  "nome": "Triceps testa",
  "descricao": "Instruções do exercício.",
  "dificuldade": "FACIL",
  "contraindicacoes": "",
  "video_url": ""
}
```
Testes (Postman - Tests):
```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de obrigatoriedade ativada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("obrigatório");
});
```
## 4. Relatório de Execução de Testes (Evidências)
Ambiente: Local (localhost / Banco Neon)

Data de execução: 15/06/2026

#Resultados por Caso de Teste
CT01 (Dados Válidos): Expected 200 | Obtained 200 | Status: APROVADO 

CT02 (Nome em branco): Expected 400 | Obtained 400 | Status: APROVADO 

CT03 (Dificuldade inválida na API): Expected 400 | Obtained 400 | Status: APROVADO 

CT04 (Descrição em branco): Expected 400 | Obtained 400 | Status: APROVADO 

CT05 (Video inválida na API): Expected 400 | Obtained 400 | Status: APROVADO 

Resumo Geral

|Total de Testes | Aprovados | Reprovados
|-- | -- | --
|5 | 5 | 0


## 5. Teste de Interface (Robot)
A nível de interface, os campos de escolha (<select>) impossibilitam o envio de dados inválidos (como a dificuldade "EXTREMAMENTE_DIFICIL" do caso CT03), blindando o usuário. Logo, o teste foca no comportamento do formulário diante do bloqueio de campos de texto vazios de forma nativa.

Tabela de Decisão

### Interface: Tela de Cadastro de Exercícios (`http://localhost:5173/admin/exercicios/`)

| Condição / Regra | CT01 (Sucesso) | CT02 (Bloqueio) |
| :--- | :---: | :---: |
| **R1 - Nome preenchido** | S | N |
| **R2 - Descrição preenchida** | S | S |
| **R3 - Dificuldade Selecionada** | S | S |
| **Resultado Esperado** | Cadastro realizado com sucesso | Formulário retido pelo navegador (HTML5) |

---

## 2. Implementação dos testes (Robot Framework)

### Suite de Teste: `cadastro_exercicio.robot`
```robot
*** Settings ***
Library         SeleniumLibrary
Suite Setup     Dado que o administrador realiza o login e acessa a tela de cadastro
Suite Teardown  E fecha o navegador

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_CADASTRO}     http://localhost:5173/admin/exercicio/novo
${BROWSER}          chrome

# Elementos da Tela de Login
${INPUT_EMAIL}      id=email
${INPUT_SENHA}      id=senha
${BTN_LOGIN}        id=btnlogin

# Elementos da Tela de Cadastro
${INPUT_NOME}       id=nome
${INPUT_DESC}       id=descricao
${SELECT_DIF}       id=dificuldade
${BTN_SALVAR}       id=btnSalvar
${LISTA_EXER}       id=listaExercicios

*** Test Cases ***
CT01 - Deve realizar o cadastro de um exercicio com dados validos
    [Setup]    Acessar a pagina de cadastro de exercicios
    Dado que o administrador informa o nome do exercicio       Agachamento Livre teste
    E informa a descricao do exercicio                         Mantenha os pés alinhados e desça o quadril.
    E seleciona a dificuldade                                  FACIL
    Quando solicitar o salvamento
    Entao o sistema deve redirecionar para a listagem de exercicios

CT02 - Deve reter o envio do formulario se o nome estiver em branco
    [Setup]    Acessar a pagina de cadastro de exercicios
    Dado que o administrador informa o nome do exercicio       ${EMPTY}
    E informa a descricao do exercicio                         Executar o movimento com halteres leves.
    E seleciona a dificuldade                                  MODERADO
    Quando solicitar o salvamento
    Entao a interface deve reter o envio impedindo o redirecionamento

CT03 - Deve reter o envio do formulario se a descricao estiver em branco
    [Setup]    Acessar a pagina de cadastro de exercicios
    Dado que o administrador informa o nome do exercicio       Triceps Testa
    E informa a descricao do exercicio                         ${EMPTY}
    E seleciona a dificuldade                                  FACIL
    Quando solicitar o salvamento
    Entao a interface deve reter o envio impedindo o redirecionamento

*** Keywords ***
Dado que o administrador realiza o login e acessa a tela de cadastro
    Open Browser    ${URL_LOGIN}    ${BROWSER}    options=add_argument("--incognito")
    Maximize Browser Window
    Set Selenium Speed    0.5 seconds  
    
    # Preenche o Login
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s
    Input Text     ${INPUT_EMAIL}    dsimoess@teste.com
    Input Password    ${INPUT_SENHA}    123456789
    
    # Clica no Login
    Wait Until Element Is Visible    ${BTN_LOGIN}    timeout=10s
    Click Button    ${BTN_LOGIN}
    
    #  Aguarda a Dashboard/Home carregar 100% na tela
    Wait Until Element Is Visible    id=nomeApp    timeout=10s

Acessar a pagina de cadastro de exercicios
    # Se já estiver na página de cadastro , não  clica de novo
    ${PAST_URL}=    Get Location
    IF    '${PAST_URL}' != '${URL_CADASTRO}'
        Wait Until Element Is Visible    id=exercicio    timeout=5s
        Click Element                    id=exercicio
        Wait Until Element Is Visible    id=btnExercicio    timeout=5s
        Click Element                    id=btnExercicio
    END
    
    # Aguarda o input principal da tela aparecer
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=10s
    
    # Aguarda  a URL mudar para a do cadastro para garantir a navegação
    Wait Until Location Is    ${URL_CADASTRO}    timeout=10s
    
    # Espera React renderizar os inputs 
    Sleep    1s
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=10s

Dado que o administrador informa o nome do exercicio
    [Arguments]    ${nome}
    Run Keyword If    '${nome}' == '${EMPTY}'    Clear Element Text    ${INPUT_NOME}
    Run Keyword If    '${nome}' != '${EMPTY}'    Input Text             ${INPUT_NOME}    ${nome}

E informa a descricao do exercicio
    [Arguments]    ${descricao}
    Run Keyword If    '${descricao}' == '${EMPTY}'    Clear Element Text    ${INPUT_DESC}
    Run Keyword If    '${descricao}' != '${EMPTY}'    Input Text             ${INPUT_DESC}    ${descricao}

E seleciona a dificuldade
    [Arguments]    ${dificuldade}
    Select From List By Value    ${SELECT_DIF}    ${dificuldade}

Quando solicitar o salvamento
    Click Button    ${BTN_SALVAR}

Entao o sistema deve redirecionar para a listagem de exercicios
    Wait Until Element Is Visible    ${LISTA_EXER}    timeout=10s

Entao a interface deve reter o envio impedindo o redirecionamento
    Location Should Be    ${URL_CADASTRO}

E fecha o navegador
    Close Browser
```
## 3. Relatório de Execução de Testes
Comando de execução utilizado: robot cadastro_exercicio.robot


|Item | Valor
|-- | --
|Ferramenta | Robot Framework
|Biblioteca | SeleniumLibrary
|Navegador | Google Chrome
|Ambiente | Localhost
|URL | http://localhost:5173/admin/exercicio/novo
|Data de execução | 15/06/2026


### Evidências dos Casos de Teste (Interface)
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :---: |
| **CT01 - Cadastro válido** | Redirecionamento para a listagem | Redirecionou com sucesso | **Aprovado**  |
| **CT02 - Nome em branco** | Retenção do formulário na tela | Formulário retido | **Aprovado**  |
| **CT03 - Descrição em branco** | Retenção do formulário na tela | Formulário retido | **Aprovado**  |

<img width="727" height="250" alt="image" src="https://github.com/user-attachments/assets/c65cf3df-ee7f-4449-92d1-cd1a2588d2a8" />


### Resumo dos Resultados (Interface)
| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 3 | 3 | 0 |

#### Conclusão
A suíte de testes do Cadastro de Exercícios (T3) atingiu 100% de aprovação, validando com sucesso a regra RN-A01 tanto na API quanto na Interface. O backend barrou corretamente as requisições inválidas (Status 400), garantindo a integridade do banco Neon, enquanto a interface em React reteve com eficácia os formulários incompletos. O sistema encontra-se estável, seguro e homologado para esta funcionalidade.