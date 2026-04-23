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

# VALOR DE BORDA
**T13 – Limite Inferior (10 min)**
- Técnica: Valor de Borda  
- Responsável: Brenda Leal  
- Objetivo: Validar limite mínimo (RN04)  
- Entrada: 10  
- Passos:
  1. Criar rotina  
  2. Inserir 10 min  
- Resultado: Aceito  
- Tipo: Aceite  

---

**T14 – Abaixo do Limite (9 min)**
- Técnica: Valor de Borda  
- Responsável: Brenda Leal  
- Objetivo: Validar violação  
- Entrada: 9  
- Resultado: Bloqueado  
- Tipo: Falha  

---

**T15 – Limite Superior (30 min)**
- Técnica: Valor de Borda  
- Responsável: Douglas S.  
- Objetivo: Validar limite máximo  
- Entrada: 30  
- Resultado: Aceito  
- Tipo: Aceite  

---

**T16 – Acima do Limite (31 min)**
- Técnica: Valor de Borda  
- Responsável: Douglas S.  
- Objetivo: Validar violação  
- Entrada: 31  
- Resultado: Erro  
- Tipo: Falha  

---

**T17 – Mínimo Exercícios (1)**
- Técnica: Valor de Borda  
- Responsável: Enã Araújo  
- Objetivo: Validar mínimo  
- Entrada: 1 exercício  
- Resultado: Aceito  
- Tipo: Aceite  

---

**T18 – Lista Vazia (0)**
- Técnica: Valor de Borda  
- Responsável: Enã Araújo  
- Objetivo: Validar erro  
- Entrada: 0  
- Resultado: Bloqueado  
- Tipo: Falha  

---

**T19 – Dias Ativos (0)**
- Técnica: Valor de Borda  
- Responsável: Eduardo Lopes  
- Objetivo: Estado inicial  
- Resultado: Mostra 0  
- Tipo: Aceite  

---

**T20 – Dias Ativos (1)**
- Técnica: Valor de Borda  
- Responsável: Eduardo Lopes  
- Objetivo: Incremento  
- Resultado: Atualiza  
- Tipo: Aceite  

---

**T21 – Treinos (0)**
- Técnica: Valor de Borda  
- Responsável: Eduardo Luciano  
- Objetivo: Estado inicial  
- Resultado: Mostra 0  
- Tipo: Aceite  

---

**T22 – Treinos (1)**
- Técnica: Valor de Borda  
- Responsável: Eduardo Luciano  
- Objetivo: Incremento  
- Resultado: Atualiza  
- Tipo: Aceite  

---

**T23 – Usuários (0)**
- Técnica: Valor de Borda  
- Responsável: Henrique Medeiros  
- Objetivo: Estado inicial  
- Resultado: Mostra 0  
- Tipo: Aceite  

---

**T24 – Usuários (1)**
- Técnica: Valor de Borda  
- Responsável: Henrique Medeiros  
- Objetivo: Incremento  
- Resultado: Atualiza  
- Tipo: Aceite  

---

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