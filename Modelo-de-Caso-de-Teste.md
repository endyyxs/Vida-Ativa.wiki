# Modelagem de Testes – Projeto Vida Ativa

Documentação de testes de caixa-preta baseada em RN, RF e US do MVP.

---

# Índice

**Partição de Equivalência**

T1 a T12

**Análise de Valor de Borda**

T13 a T24

**Tabela de Decisão**

T25 a T36

---

# Modelo de Caso de Teste

**Identificação**
- ID do Teste:
- Técnica:
  - ( ) Partição de Equivalência
  - ( ) Valor de Borda
  - ( ) Tabela de Decisão
- Responsável:

---

**Objetivo**

Descrever o objetivo do teste.

---

**Referências**

- RN:
- RF:
- US:

---

**Entradas**

- Válidas:
- Inválidas:

---

**Passos**

1. 
2. 
3. 

---

**Resultado Esperado**

Descrever o comportamento correto do sistema.

---

**Tipo**

- ( ) Aceite
- ( ) Falha

---


# PARTIÇÃO DE EQUIVALÊNCIA

**T1 – Feedback do Usuário**
- Técnica: Partição de Equivalência  
- Responsável: Brenda Leal  
- Objetivo: Validar feedback (RN06)  
- Referência: RN06  
- Entradas:  
  - Válidas: Fácil, Moderado, Difícil  
  - Inválidas: vazio, texto livre  
- Passos:
  1. Finalizar treino  
  2. Inserir feedback  
  3. Concluir  
- Resultado: Só aceita valores válidos  
- Tipo: Aceite  

---

**T2 – Classificação de Perfil**
- Técnica: Partição de Equivalência  
- Responsável: Brenda Leal  
- Objetivo: Validar perfil (RN02)  
- Referência: RN02  
- Entradas:
  - Válidas: Sedentário, Ativo Leve, Moderado  
  - Inválidas: outros valores  
- Passos:
  1. Preencher questionário  
  2. Submeter  
- Resultado: Apenas perfis válidos aceitos  
- Tipo: Aceite  

---

**T3 – Dados do Exercício**
- Técnica: Partição  
- Responsável: Douglas S.  
- Objetivo: Validar cadastro (RN-A01)  
- Referência: RN-A01  
- Entradas:
  - Válidas: campos preenchidos  
  - Inválidas: campos vazios  
- Passos:
  1. Acessar cadastro  
  2. Inserir dados  
- Resultado: Bloqueia sem dados  
- Tipo: Falha  

---

**T4 – Nível de Dificuldade**
- Técnica: Partição  
- Responsável: Douglas S.  
- Objetivo: Validar obrigatoriedade  
- Referência: Restrição exercício  
- Entradas:
  - Válidas: nível selecionado  
  - Inválidas: não selecionado  
- Resultado: Botão desabilitado  
- Tipo: Falha  

---

**T5 – Perfil da Rotina**
- Técnica: Partição  
- Responsável: Enã Araújo  
- Objetivo: Validar vínculo de perfil  
- Referência: RN-A02  
- Resultado: Exige perfil  
- Tipo: Falha  

---

**T6 – Status do Treino**
- Técnica: Partição  
- Responsável: Enã Araújo  
- Objetivo: Validar status (RN05)  
- Resultado: Exige status válido  
- Tipo: Aceite  

---

**T7 – Questionário Inicial**
- Técnica: Partição  
- Responsável: Eduardo Lopes  
- Objetivo: Validar preenchimento (RN01)  
- Resultado: Bloqueia se incompleto  
- Tipo: Falha  

---

**T8 – Vínculo Familiar**
- Técnica: Partição  
- Responsável: Eduardo Lopes  
- Objetivo: Validar vínculo (US07)  
- Resultado: Erro se inexistente  
- Tipo: Falha  

---

**T9 – Lembrete**
- Técnica: Partição  
- Responsável: Eduardo Luciano  
- Objetivo: Validar formato de horário  
- Resultado: Rejeita inválido  
- Tipo: Falha  

---

**T10 – Aviso Médico**
- Técnica: Partição  
- Responsável: Eduardo Luciano  
- Objetivo: Validar aceite obrigatório  
- Resultado: Bloqueia acesso  
- Tipo: Falha  

---

**T11 – Ordem da Rotina**
- Técnica: Partição  
- Responsável: Henrique Medeiros  
- Objetivo: Validar ordem  
- Resultado: Impede duplicidade  
- Tipo: Falha  

---

**T12 – Tempo Total**
- Técnica: Partição  
- Responsável: Henrique Medeiros  
- Objetivo: Validar tempo  
- Resultado: Ignora negativo  
- Tipo: Aceite  

---

# ANÁLISE DE VALOR DE BORDA

**T13 – Duração da Rotina (Limite Inferior - 1)**

* Técnica: Valor de Borda
* Responsável: Brenda Leal
* Objetivo: Verificar se o sistema rejeita duração abaixo do mínimo permitido.
* Referência: RN04

**Limites**

* Inferior: 10 min
* Superior: 30 min

**Entrada**

* 9 minutos

**Passos**

1. Acessar criação de rotina.
2. Informar duração de 9 minutos.
3. Salvar.

**Resultado Esperado**
Sistema bloqueia o cadastro e informa que a duração mínima é 10 minutos.

**Tipo**

* Falha

---

**T14 – Duração da Rotina (Limite Inferior)**

* Técnica: Valor de Borda
* Responsável: Brenda Leal
* Objetivo: Validar o menor valor permitido.
* Referência: RN04

**Entrada**

* 10 minutos

**Passos**

1. Criar rotina.
2. Informar 10 minutos.
3. Salvar.

**Resultado Esperado**
Rotina criada com sucesso.

**Tipo**

* Aceite

---

**T15 – Duração da Rotina (Limite Inferior + 1)**

* Técnica: Valor de Borda
* Responsável: Douglas S.
* Objetivo: Validar valor imediatamente acima do mínimo.
* Referência: RN04

**Entrada**

* 11 minutos

**Resultado Esperado**
Rotina criada com sucesso.

**Tipo**

* Aceite

---

**T16 – Duração da Rotina (Limite Superior - 1)**

* Técnica: Valor de Borda
* Responsável: Douglas S.
* Objetivo: Validar valor imediatamente abaixo do máximo.
* Referência: RN04

**Entrada**

* 29 minutos

**Resultado Esperado**
Rotina criada com sucesso.

**Tipo**

* Aceite

---

**T17 – Duração da Rotina (Limite Superior)**

* Técnica: Valor de Borda
* Responsável: Enã Araújo
* Objetivo: Validar o maior valor permitido.
* Referência: RN04

**Entrada**

* 30 minutos

**Resultado Esperado**
Rotina criada com sucesso.

**Tipo**

* Aceite

---

**T18 – Duração da Rotina (Limite Superior + 1)**

* Técnica: Valor de Borda
* Responsável: Enã Araújo
* Objetivo: Verificar rejeição acima do limite máximo.
* Referência: RN04

**Entrada**

* 31 minutos

**Resultado Esperado**
Sistema exibe erro e impede o cadastro.

**Tipo**

* Falha

---

**T19 – Quantidade de Exercícios (Limite Inferior - 1)**

* Técnica: Valor de Borda
* Responsável: Eduardo Lopes
* Objetivo: Validar quantidade mínima de exercícios.
* Referência: RN-A02

**Entrada**

* 0 exercícios

**Resultado Esperado**
Sistema bloqueia a criação da rotina.

**Tipo**

* Falha

---

**T20 – Quantidade de Exercícios (Limite Inferior)**

* Técnica: Valor de Borda
* Responsável: Eduardo Lopes
* Objetivo: Validar menor quantidade permitida.
* Referência: RN-A02

**Entrada**

* 1 exercício

**Resultado Esperado**
Sistema permite salvar a rotina.

**Tipo**

* Aceite

---

**T21 – Dias Ativos (Limite Inferior)**

* Técnica: Valor de Borda
* Responsável: Eduardo Luciano
* Objetivo: Validar valor inicial do progresso.
* Referência: RF Progresso

**Entrada**

* 0 dias ativos

**Resultado Esperado**
Sistema apresenta progresso zerado.

**Tipo**

* Aceite

---

**T22 – Dias Ativos (Limite Inferior + 1)**

* Técnica: Valor de Borda
* Responsável: Eduardo Luciano
* Objetivo: Validar primeiro incremento do progresso.
* Referência: RF Progresso

**Entrada**

* 1 dia ativo

**Resultado Esperado**
Sistema atualiza corretamente o progresso.

**Tipo**

* Aceite

---

**T23 – Treinos Concluídos (Limite Inferior)**

* Técnica: Valor de Borda
* Responsável: Henrique Medeiros
* Objetivo: Validar estado inicial.
* Referência: RF Dashboard

**Entrada**

* 0 treinos

**Resultado Esperado**
Dashboard exibe 0 treinos realizados.

**Tipo**

* Aceite

---

**T24 – Treinos Concluídos (Limite Inferior + 1)**

* Técnica: Valor de Borda
* Responsável: Henrique Medeiros
* Objetivo: Validar primeiro treino registrado.
* Referência: RF Dashboard

**Entrada**

* 1 treino concluído

**Resultado Esperado**
Dashboard exibe 1 treino realizado.

**Tipo**

* Aceite


# TABELA DE DECISÃO

**T25 – Acesso Inicial**
- Responsável: Brenda Leal  
- Objetivo: Validar acesso (RN01)  

| Questionário | Aceite | Resultado |
|--------------|--------|----------|
| Sim | Sim | Acesso |
| Não | Sim | Bloqueado |
| Sim | Não | Bloqueado |

---

**T26 – Perfil Sedentário**
- Responsável: Brenda Leal  

| Perfil | Contraindicação | Resultado |
|--------|----------------|----------|
| Sedentário | Não | Exibe |
| Sedentário | Sim | Oculta |

---

**T27 – Ativo Leve**
- Responsável: Douglas S.  

| Perfil | Compatível | Resultado |
|--------|-----------|----------|
| Sim | Sim | Exibe |
| Sim | Não | Oculta |

---

**T28 – Moderado**
- Responsável: Douglas S.  

| Perfil | Contraindicação | Resultado |
|--------|----------------|----------|
| Sim | Não | Exibe |
| Sim | Sim | Oculta |

---

**T29 – Registro Treino**
- Responsável: Enã Araújo  

| Finalizado | Feedback | Resultado |
|------------|----------|----------|
| Sim | Sim | Registra |
| Sim | Não | Bloqueia |

---

**T30 – Cadastro Exercício**
- Responsável: Enã Araújo  

| Dados | Dificuldade | Resultado |
|------|------------|----------|
| Sim | Sim | Salva |
| Sim | Não | Erro |
| Não | Sim | Erro |

---

**T31 – Criação Rotina**
- Responsável: Eduardo Lopes  

| Duração | Exercícios | Perfil | Resultado |
|--------|-----------|--------|----------|
| OK | OK | OK | Publica |
| Inválido | OK | OK | Bloqueia |

---

**T32 – Familiar**
- Responsável: Eduardo Lopes  

| Conta | Vínculo | Resultado |
|------|--------|----------|
| Sim | Sim | Acesso |
| Sim | Não | Negado |

---

**T33 – Lembrete**
- Responsável: Eduardo Luciano  

| Horário | Treino | Resultado |
|--------|--------|----------|
| Atingido | Não | Envia |
| Atingido | Sim | Não envia |

---

**T34 – Dashboard**
- Responsável: Eduardo Luciano  

| Sistema | Admin | Resultado |
|--------|------|----------|
| Sim | Sim | Mostra |
| Sim | Não | Negado |

---

**T35 – Restrição**
- Responsável: Henrique Medeiros  

| Limitação | Contraindicação | Resultado |
|----------|----------------|----------|
| Sim | Sim | Oculta |
| Sim | Não | Exibe |

---

**T36 – Progresso**
- Responsável: Henrique Medeiros  

| Ativo | Treinos | Resultado |
|------|--------|----------|
| Sim | Sim | Mostra |
| Não | Não | Zerado |

---