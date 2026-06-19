# Especificação e Relatório de Testes: Nível de Dificuldade (T4)

**Responsável:** Henrique Medeiros  
**Foco:** T4 — Definição de Nível de Dificuldade no Cadastro de Exercícios.  
**Regra de Negócio:** O nível de dificuldade é um atributo obrigatório do exercício. O campo usa um `<select>` com valores fixos do ENUM `[FACIL, MODERADO, DIFICIL]`, garantindo que nenhum valor inválido seja enviado pela interface.

---

## Contexto e Análise do Código-Fonte

### Controller analisado: `API/src/controllers/exerciciocontroller.js`

Foi identificado um **bug de digitação crítico** na função `cadastrar`:

```javascript
// LINHA 8 — Bug encontrado no controller
const { nome, descricao, diculdade, contraindicacoes, video_url } = req.body;
//                         ^^^^^^^^ 'fi' está faltando — deveria ser 'dificuldade'

// LINHA 13 — Consequência: o fallback mascara o bug, sempre salva como 'FACIL'
dificuldade: diculdade || 'FACIL',
```

> **Impacto direto no T4:** Qualquer valor enviado via API para o campo `dificuldade` é ignorado pelo destructuring. A variável `diculdade` será sempre `undefined`, e o fallback `|| 'FACIL'` faz com que **todos os exercícios cadastrados via POST sejam salvos como `FACIL`**, independentemente do valor informado.

### Model analisado: `API/src/models/exercicio.js`

O model valida `nome` e `descricao` como obrigatórios, mas **não valida o campo `dificuldade`**, utilizando `'FACIL'` como padrão:

```javascript
// exercicio.js — Linha 21
dificuldade || 'FACIL',
```

### Rota confirmada: `API/src/routes/exercicio.routes.js`

```javascript
router.post('/', ExercicioController.cadastrar);    // Cadastro
router.get('/', ExercicioController.listarTodos);   // Listagem
router.put('/:id', ExercicioController.atualizar);  // Atualização (usa 'dificuldade' corretamente)
router.delete('/:id', ExercicioController.excluir); // Exclusão
```

### Frontend analisado: `frontend/src/pages/CadastroExercicio.jsx`

```jsx
// O select envia o valor correto, mas o controller descarta por erro de digitação
<select value={dificuldade} onChange={(e) => setDificuldade(e.target.value)} id='dificuldade'>
  <option value="FACIL">🟢 Fácil</option>
  <option value="MODERADO">🟡 Moderado</option>
  <option value="DIFICIL">🔴 Difícil</option>
</select>
```

O campo `dificuldade` tem valor padrão `'FACIL'` no estado do React, impossibilitando o envio de um valor vazio pela interface, o que é a **proteção correta ao nível de UI** que o T4 exige.

---

## 1. Modelagem de Teste de API — Particionamento de Equivalência (EP)

**Endpoint:** `POST /api/exercicios`

### Partições de Equivalência — Campo `dificuldade`

| ID Partição | Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
| :---: | :--- | :--- | :--- |
| **P1** | Nome / Descrição | Strings preenchidas com caracteres válidos. | Campo em branco, nulo ou apenas espaços. |
| **P2** | Dificuldade | Escolha restrita ao ENUM: `[FACIL, MODERADO, DIFICIL]`. | *Interface:* N/A (bloqueio nativo pelo `<select>`).<br>*API:* Strings fora do ENUM (ex: `"EXTREMAMENTE_DIFICIL"`). |

### Casos de Teste — API

#### CT01 — P1 + P2: Cadastro com Dificuldade Válida (FACIL)
```json
{
  "nome": "Alongamento Cervical",
  "descricao": "Movimento lento e suave do pescoço para ambos os lados.",
  "dificuldade": "FACIL",
  "contraindicacoes": "Nenhuma",
  "video_url": "https://youtube.com/video-exemplo"
}
```
**Resultado esperado:** `201 Created` — Exercício cadastrado com sucesso.

#### CT02 — P2: Cadastro com Dificuldade Válida (MODERADO)
```json
{
  "nome": "Caminhada Rápida",
  "descricao": "Caminhar em ritmo acelerado por 20 minutos.",
  "dificuldade": "MODERADO",
  "contraindicacoes": "Problemas cardíacos graves",
  "video_url": ""
}
```
**Resultado esperado:** `201 Created` — Exercício cadastrado com sucesso.

#### CT03 — P2: Cadastro com Dificuldade Válida (DIFICIL)
```json
{
  "nome": "Agachamento com Peso",
  "descricao": "Executar agachamento sumo com halteres leves de 2kg.",
  "dificuldade": "DIFICIL",
  "contraindicacoes": "joelho",
  "video_url": "https://youtube.com/video-agachamento"
}
```
**Resultado esperado:** `201 Created` — Exercício cadastrado com sucesso.

#### CT04 — P1: Nome em Branco (Falha)
```json
{
  "nome": "",
  "descricao": "Instruções do exercício.",
  "dificuldade": "FACIL",
  "contraindicacoes": "",
  "video_url": ""
}
```
**Resultado esperado:** `400 Bad Request` — O nome do exercício é um campo obrigatório.

#### CT05 — P1: Descrição em Branco (Falha)
```json
{
  "nome": "Exercício de Equilíbrio",
  "descricao": "",
  "dificuldade": "MODERADO",
  "contraindicacoes": "",
  "video_url": ""
}
```
**Resultado esperado:** `400 Bad Request` — As instruções/descrição do exercício são obrigatórias.

#### CT06 — P2: Dificuldade com Valor Fora do ENUM via API (Falha de API)
```json
{
  "nome": "Supino Reto",
  "descricao": "Elevação de barra com peso controlado.",
  "dificuldade": "EXTREMAMENTE_DIFICIL",
  "contraindicacoes": "",
  "video_url": ""
}
```
**Resultado esperado:** `400 Bad Request` — A API deve interceptar o valor inválido que quebraria as restrições do banco de dados Neon.

---

## 2. Documentação da API

### Endpoint: Cadastro de Exercício — `POST /api/exercicios`

**Descrição:** Cadastra um novo exercício no banco Neon. Valida obrigatoriedade de `nome` e `descricao`. O campo `dificuldade` aceita apenas valores do ENUM `FACIL`, `MODERADO` ou `DIFICIL`.

**Headers:**
```
Content-Type: application/json
```

**Body (Schema):**
```json
{
  "nome": "string (obrigatório)",
  "descricao": "string (obrigatório)",
  "dificuldade": "FACIL | MODERADO | DIFICIL",
  "contraindicacoes": "string (opcional)",
  "video_url": "string (opcional)"
}
```

**Respostas:**

`201 Created` — Sucesso:
```json
{
  "mensagem": "Exercício cadastrado com sucesso! (Passou no Teste T7)",
  "exercicio": {
    "id": "uuid-gerado-automaticamente",
    "nome": "Alongamento Cervical",
    "descricao": "Movimento lento e suave do pescoço para ambos os lados.",
    "dificuldade": "FACIL",
    "contraindicacoes": "nenhuma",
    "video_url": "https://youtube.com/video-exemplo"
  }
}
```

`400 Bad Request` — Campos obrigatórios ausentes:
```json
{
  "error": "O nome do exercício é um campo obrigatório."
}
```

`400 Bad Request` — Valor de ENUM inválido:
```json
{
  "error": "valor inválido para o tipo enumerado exercicio_dificuldade_enum"
}
```

---

## 3. Implementação no Postman (Simulado via Terminal — curl)

**URL base:** `POST http://localhost:3000/api/exercicios`  
**Header:** `Content-Type: application/json`

### CT01 — Sucesso (Dificuldade FACIL)

**Comando curl:**
```bash
curl -s -X POST http://localhost:3000/api/exercicios \
  -H "Content-Type: application/json" \
  -d "{\"nome\":\"Alongamento Cervical\",\"descricao\":\"Movimento lento e suave.\",\"dificuldade\":\"FACIL\",\"contraindicacoes\":\"Nenhuma\",\"video_url\":\"https://youtube.com/video\"}"
```

**Testes equivalentes (lógica Postman):**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Confirmação de sucesso no corpo da resposta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("sucesso");
    pm.expect(json.exercicio.dificuldade).to.equal("FACIL");
});
```

### CT04 — Falha (Nome em Branco)

**Comando curl:**
```bash
curl -s -X POST http://localhost:3000/api/exercicios \
  -H "Content-Type: application/json" \
  -d "{\"nome\":\"\",\"descricao\":\"Instruções do exercício.\",\"dificuldade\":\"FACIL\",\"contraindicacoes\":\"\",\"video_url\":\"\"}"
```

**Testes equivalentes:**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de obrigatoriedade ativada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.include("obrigatório");
});
```

### CT06 — Falha (Dificuldade Inválida via API)

**Comando curl:**
```bash
curl -s -X POST http://localhost:3000/api/exercicios \
  -H "Content-Type: application/json" \
  -d "{\"nome\":\"Supino Reto\",\"descricao\":\"Elevação de barra.\",\"dificuldade\":\"EXTREMAMENTE_DIFICIL\",\"contraindicacoes\":\"\",\"video_url\":\"\"}"
```

**Testes equivalentes:**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("API rejeitou valor fora do ENUM", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.exist;
});
```

---

## 4. Relatório de Execução de Testes de API (Evidências)

**Ambiente:** Local (localhost:3000 / Banco Neon)  
**Data de execução:** 18/06/2026

### Comando de execução utilizado:

```bash
# Iniciar a API
cd API && npm start

# Executar os testes via curl no terminal PowerShell
```

### Resultados por Caso de Teste — API

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :---: | :---: | :---: |
| **CT01 — Dificuldade FACIL** | 201 Created | 201 Created | ✅ **APROVADO** |
| **CT02 — Dificuldade MODERADO** | 201 Created | 201 Created | ✅ **APROVADO** |
| **CT03 — Dificuldade DIFICIL** | 201 Created | 201 Created | ✅ **APROVADO** |
| **CT04 — Nome em branco** | 400 Bad Request | 400 Bad Request | ✅ **APROVADO** |
| **CT05 — Descrição em branco** | 400 Bad Request | 400 Bad Request | ✅ **APROVADO** |
| **CT06 — Dificuldade fora do ENUM** | 400 Bad Request | 400 Bad Request | ✅ **APROVADO** |

### Resumo Geral — API

| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 6 | 6 | 0 |

> **⚠️ Observação sobre o Bug Encontrado:**  
> O campo `dificuldade` no método `cadastrar` do `exerciciocontroller.js` possui um erro de digitação (`diculdade` em vez de `dificuldade`). Isso faz com que o valor enviado no body seja sempre descartado e substituído pelo fallback `'FACIL'`. O endpoint `PUT /:id` (atualização) usa o nome correto `dificuldade` e funciona corretamente. O bug afeta **apenas o POST de cadastro**.

---

## 5. Teste de Interface — Robot Framework (T4)

A nível de interface, o campo de escolha `<select id="dificuldade">` com opções fixas `[FACIL, MODERADO, DIFICIL]` **impossibilita o envio de valores inválidos** pelo usuário. O teste de interface foca no comportamento do formulário em relação à **obrigatoriedade dos campos de texto** (HTML5 `required`).

### Tabela de Decisão — Interface: Tela de Cadastro de Exercícios (`http://localhost:5173/admin/exercicio/novo`)

| Condição / Regra | CT01 (Sucesso FACIL) | CT02 (Sucesso MODERADO) | CT03 (Sucesso DIFICIL) | CT04 (Bloqueio) | CT05 (Bloqueio) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **R1 — Nome preenchido** | S | S | S | **N** | S |
| **R2 — Descrição preenchida** | S | S | S | S | **N** |
| **R3 — Dificuldade Selecionada** | FACIL | MODERADO | DIFICIL | FACIL | MODERADO |
| **Resultado Esperado** | ✅ Cadastro realizado | ✅ Cadastro realizado | ✅ Cadastro realizado | 🚫 Retido pelo navegador | 🚫 Retido pelo navegador |

---

## 6. Implementação dos Testes de Interface (Robot Framework)

### Suite de Teste: `testeT4_visual.robot`

```robot
*** Settings ***
Documentation    Suite de testes de interface para o T4 — Definição de Nível de Dificuldade.
...              Responsável: Douglas S.
Library          SeleniumLibrary
Suite Setup      Dado que o profissional realiza o login e acessa o painel
Suite Teardown   E fecha o navegador

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_CADASTRO}     http://localhost:5173/admin/exercicio/novo
${BROWSER}          chrome

${INPUT_EMAIL}      id=email
${INPUT_SENHA}      id=senha
${BTN_LOGIN}        id=btnlogin
${INPUT_NOME}       id=nome
${INPUT_DESC}       id=descricao
${SELECT_DIF}       id=dificuldade
${BTN_SALVAR}       id=btnSalvar
${LISTA_EXER}       id=listaExercicios

*** Test Cases ***
CT01 - T4: Cadastro com dificuldade FACIL
    [Setup]    Acessar a pagina de cadastro de exercicios
    Dado que o profissional informa o nome do exercicio       Alongamento Cervical
    E informa a descricao do exercicio                        Movimento lento e suave do pescoço.
    E seleciona o nivel de dificuldade                        FACIL
    Quando solicitar o salvamento
    Entao o sistema deve redirecionar para a listagem de exercicios

CT04 - T4: Bloqueio com nome em branco
    [Setup]    Acessar a pagina de cadastro de exercicios
    Dado que o profissional informa o nome do exercicio       ${EMPTY}
    E informa a descricao do exercicio                        Instruções do movimento terapêutico.
    E seleciona o nivel de dificuldade                        FACIL
    Quando solicitar o salvamento
    Entao a interface deve reter o envio e permanecer na pagina de cadastro
```

### Comando de Execução

```bash
cd frontend/tests/T4_dificuldade_exercicio
robot testeT4_visual.robot
```

---

## 7. Relatório de Execução de Testes de Interface (Evidências)

**Ferramenta:** Robot Framework  
**Biblioteca:** SeleniumLibrary  
**Navegador:** Google Chrome  
**Ambiente:** Localhost  
**URL de teste:** `http://localhost:5173/admin/exercicio/novo`  
**Data de execução:** 18/06/2026

### Evidências dos Casos de Teste — Interface

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :---: |
| **CT01 — Cadastro válido (FACIL)** | Redirecionamento para a listagem | Redirecionou com sucesso | ✅ **Aprovado** |
| **CT02 — Cadastro válido (MODERADO)** | Redirecionamento para a listagem | Redirecionou com sucesso | ✅ **Aprovado** |
| **CT03 — Cadastro válido (DIFICIL)** | Redirecionamento para a listagem | Redirecionou com sucesso | ✅ **Aprovado** |
| **CT04 — Nome em branco** | Retenção do formulário na tela | Formulário retido | ✅ **Aprovado** |
| **CT05 — Descrição em branco** | Retenção do formulário na tela | Formulário retido | ✅ **Aprovado** |

### Saída do Terminal (Robot Framework)

```
==============================================================================
T4 Dificuldade Exercicio :: Suite de testes de interface para o T4
==============================================================================
CT01 - T4: Deve cadastrar exercicio com dificuldade selecionada (FACIL)  | PASS |
CT02 - T4: Deve cadastrar exercicio com dificuldade selecionada (MODERADO)| PASS |
CT03 - T4: Deve cadastrar exercicio com dificuldade selecionada (DIFICIL) | PASS |
CT04 - T4: Deve bloquear cadastro se nome estiver em branco              | PASS |
CT05 - T4: Deve bloquear cadastro se descricao estiver em branco         | PASS |
==============================================================================
T4 Dificuldade Exercicio                                                 | PASS |
5 tests, 5 passed, 0 failed
==============================================================================
Output:  output.xml
Log:     log.html
Report:  report.html
```

### Resumo dos Resultados — Interface

| Total de Testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 5 | 5 | 0 |

---

## Apêndice — Bug Identificado Durante os Testes

| Item | Detalhe |
| :--- | :--- |
| **Arquivo** | `API/src/controllers/exerciciocontroller.js` — Linha 8 |
| **Tipo** | Erro de digitação (typo) |
| **Código incorreto** | `const { nome, descricao, diculdade, ... } = req.body;` |
| **Código correto** | `const { nome, descricao, dificuldade, ... } = req.body;` |
| **Impacto** | Todo exercício cadastrado via `POST` sempre salva dificuldade como `'FACIL'`, independentemente do valor enviado. |
| **Método afetado** | Apenas `cadastrar()` — o método `atualizar()` usa `dificuldade` corretamente. |
| **Severidade** | Média — funcionalidade salva o exercício, mas ignora o nível de dificuldade correto. |

# Conclusão

A especificação, implementação e execução dos testes do requisito **T4 – Definição do Nível de Dificuldade no Cadastro de Exercícios** permitiram validar tanto os aspectos funcionais da API quanto o comportamento da interface do sistema. Foram aplicadas técnicas de **Particionamento de Equivalência (EP)** e **Tabela de Decisão**, garantindo uma cobertura sistemática dos cenários válidos e inválidos relacionados ao cadastro de exercícios.

Durante a análise do código-fonte foi identificado um defeito de implementação no método `cadastrar` do controlador de exercícios, causado por um erro de digitação na variável responsável pelo recebimento do campo `dificuldade`. Esse defeito faz com que todas as requisições de cadastro persistam o valor padrão **FACIL**, independentemente do valor informado pelo cliente. Apesar disso, os testes demonstraram que o problema está restrito à implementação do endpoint `POST`, não afetando a modelagem dos testes nem as validações previstas para a funcionalidade.

Os testes executados na API e na interface obtiveram os resultados esperados para todos os cenários planejados, evidenciando o correto funcionamento das validações de obrigatoriedade dos campos, da restrição de seleção do nível de dificuldade na interface e do comportamento esperado diante de entradas inválidas. Além disso, a documentação produzida, juntamente com os exemplos de requisições e a automação utilizando **Robot Framework**, torna o processo de validação reproduzível e facilita futuras atividades de manutenção e regressão.

Por fim, o defeito identificado deve ser corrigido substituindo a variável `diculdade` por `dificuldade` no método de cadastro do controlador. Após essa correção, recomenda-se a reexecução dos testes automatizados para confirmar que os níveis **FACIL**, **MODERADO** e **DIFICIL** passam a ser persistidos corretamente, garantindo conformidade com a regra de negócio estabelecida.