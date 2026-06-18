# Modelagem de Testes - Projeto Vida Ativa

Documentação de testes de caixa-preta elaborada com base nas Regras de Negócio (RN), Requisitos Funcionais (RF) e Histórias de Usuário (US) homologadas no escopo do MVP.

---

## Índice Central de Testes

### Técnica 1: Partição de Equivalência
* [T1 — Feedback do Usuário (Responsável: Brenda Leal)](#t1)
* [T2 — Classificação de Perfil (Responsável: Brenda Leal)](#t2)
* [T3 — Preenchimento de Dados do Exercício (Responsável: Douglas S.)](#t3)
* [T4 — Definição de Nível de Dificuldade (Responsável: Henrique Medeiros.)](#t4)
* [T5 — Definição de Perfil da Rotina (Responsável: Enã Araújo)](#t5)
* [T6 — Status de Conclusão do Treino (Responsável: Enã Araújo)](#t6)
* [T7 — Questionário Inicial de Avaliação (Responsável: Eduardo Lopes)](#t7)
* [T8 — Vínculo de Conta Familiar (Responsável: Eduardo Lopes)](#t8)
* [T9 — Configuração de Lembrete (Responsável: Eduardo Luciano)](#t9)
* [T10 — Aceite do Aviso Médico (Responsável: Eduardo Luciano)](#t10)
* [T11 — Ordem de Execução da Rotina (Responsável: Henrique Medeiros)](#t11)
* [T12 — Registro de Tempo Total (Responsável: Henrique Medeiros)](#t12)

### Técnica 2: Análise de Valor de Borda
* [T13 — Limite Inferior de Duração da Rotina (Responsável: Brenda Leal)](#t13)
* [T14 — Violação do Limite Inferior da Rotina (Responsável: Brenda Leal)](#t14)
* [T15 — Limite Superior de Duração da Rotina (Responsável: Douglas S.)](#t15)
* [T16 — Violação do Limite Superior da Rotina (Responsável: Douglas S.)](#t16)
* [T17 — Limite Mínimo de Exercícios por Rotina (Responsável: Enã Araújo)](#t17)
* [T18 — Violação de Lista de Exercícios Vazia (Responsável: Enã Araújo)](#t18)
* [T19 — Contagem de Dias Ativos: Estado Inicial (Responsável: Eduardo Lopes)](#t19)
* [T20 — Contagem de Dias Ativos: Primeiro Incremento (Responsável: Eduardo Lopes)](#t20)
* [T21 — Contagem de Treinos Realizados: Estado Inicial (Responsável: Eduardo Luciano)](#t21)
* [T22 — Contagem de Treinos Realizados: Primeiro Incremento (Responsável: Eduardo Luciano)](#t22)
* [T23 — Indicador do Admin: Nenhum Usuário (Responsável: Henrique Medeiros)](#t23)
* [T24 — Indicador do Admin: Primeiro Usuário (Responsável: Henrique Medeiros)](#t24)

### Técnica 3: Tabela de Decisão
* [T25 — Acesso Inicial ao Sistema (Responsável: Brenda Leal)](#t25)
* [T26 — Sugestão de Rotina: Perfil Sedentário (Responsável: Brenda Leal)](#t26)
* [T27 — Sugestão de Rotina: Perfil Ativo Leve (Responsável: Douglas S.)](#t27)
* [T28 — Sugestão de Rotina: Perfil Ativo Moderado (Responsável: Douglas S.)](#t28)
* [T29 — Registro Completo de Treino (Responsável: Enã Araújo)](#t29)
* [T30 — Cadastro de Exercício pelo Admin (Responsável: Enã Araújo)](#t30)
* [T31 — Criação de Rotina pelo Admin (Responsável: Eduardo Lopes)](#t31)
* [T32 — Visualização de Dados pelo Familiar (Responsável: Eduardo Lopes)](#t32)
* [T33 — Disparo de Lembrete de Atividade (Responsável: Eduardo Luciano)](#t33)
* [T34 — Exibição de Dashboard Administrativo (Responsável: Eduardo Luciano)](#t34)
* [T35 — Exibição de Restrição por Condição (Responsável: Henrique Medeiros)](#t35)
* [T36 — Exibição de Indicadores de Progresso (Responsável: Henrique Medeiros)](#t36)

---

## Especificações dos Testes

### Partição de Equivalência

<a id="t1"></a>
**T1 — Feedback do Usuário** (Responsável: Brenda Leal)
* **Foco:** RN06 – Feedback do usuário.
* **Entrada Válida:** "Fácil", "Moderado" ou "Difícil".
* **Entrada Inválida:** Formulário vazio ou texto digitado livremente.
* **Resultado Esperado:** O registro do treino só é concluído se a opção pertencer à partição válida.

<a id="t2"></a>
**T2 — Classificação de Perfil** (Responsável: Brenda Leal)
* **Foco:** RN02 – Classificação baseada no questionário.
* **Entrada Válida:** "Sedentário", "Ativo Leve" ou "Ativo Moderado".
* **Entrada Inválida:** Qualquer outra string (ex: "Atleta") ou campo nulo.
* **Resultado Esperado:** O sistema exige uma das três classificações válidas para atribuir as rotinas.

<a id="t3"></a>
**T3 — Preenchimento de Dados do Exercício** (Responsável: Douglas S.)
* **Foco:** RN-A01 e Restrições – Cadastro de exercícios pelo Admin.
* **Entrada Válida:** Campos "Nome" e "Descrição" preenchidos com texto.
* **Entrada Inválida:** Campos obrigatórios em branco.
* **Resultado Esperado:** O sistema bloqueia o salvamento e exige informações para garantir a execução segura.

<a id="t4"></a>
**T4 — Definição de Nível de Dificuldade** (Responsável: Douglas S.)
* **Foco:** Restrições de Exercício – Nível de dificuldade obrigatório.
* **Entrada Válida:** Seleção de um nível de dificuldade no cadastro.
* **Entrada Inválida:** Nenhuma seleção.
* **Resultado Esperado:** O botão de salvar exercício permanece inativo.

<a id="t5"></a>
**T5 — Definição de Perfil da Rotina** (Responsável: Enã Araújo)
* **Foco:** RN-A02 – Perfil recomendado da rotina.
* **Entrada Válida:** Vincular a rotina a "Sedentário", "Ativo Leve" ou "Ativo Moderado".
* **Entrada Inválida:** Tentar salvar a rotina sem vincular a um perfil.
* **Resultado Esperado:** Alerta solicitando a seleção do público-alvo da rotina.

<a id="t6"></a>
**T6 — Status de Conclusão do Treino** (Responsável: Enã Araújo)
* **Foco:** RN05 – Registro de atividades.
* **Entrada Válida:** Status "Concluído" ou "Pendente/Incompleto".
* **Entrada Inválida:** Status vazio no log.
* **Resultado Esperado:** O banco de dados exige um status válido para gravar o registro de execução.

<a id="t7"></a>
**T7 — Questionário Inicial de Avaliação** (Responsável: Eduardo Lopes)
* **Foco:** RN01 e US01 – Avaliação inicial obrigatória.
* **Entrada Válida:** Todas as perguntas obrigatórias respondidas.
* **Entrada Inválida:** Pular perguntas obrigatórias.
* **Resultado Esperado:** Bloqueia a submissão e o acesso às rotinas até que o perfil seja identificado.

<a id="t8"></a>
**T8 — Vínculo de Conta Familiar** (Responsável: Eduardo Lopes)
* **Foco:** US07 – Cadastro e vínculo familiar.
* **Entrada Válida:** ID/E-mail de um idoso já cadastrado no banco de dados.
* **Entrada Inválida:** ID/E-mail inexistente ou erro de digitação.
* **Resultado Esperado:** Erro informando "Usuário não encontrado para vínculo".

<a id="t9"></a>
**T9 — Configuração de Lembrete** (Responsável: Eduardo Luciano)
* **Foco:** RF15 e US04 – Envio de lembretes.
* **Entrada Válida:** Formato de hora válido (HH:MM).
* **Entrada Inválida:** Formato incorreto (ex: 25:99) ou texto.
* **Resultado Esperado:** O sistema não agenda a notificação e pede horário válido.

<a id="t10"></a>
**T10 — Aceite do Aviso Médico** (Responsável: Eduardo Luciano)
* **Foco:** Premissas – Aviso informando que o app não substitui orientação.
* **Entrada Válida:** Checkbox de ciência "Aceito" marcado.
* **Entrada Inválida:** Checkbox desmarcado.
* **Resultado Esperado:** Acesso às rotinas de treino bloqueado.

<a id="t11"></a>
**T11 — Ordem de Execução da Rotina** (Responsável: Henrique Medeiros)
* **Foco:** RN-A02 – Ordem de execução.
* **Entrada Válida:** Numeração sequencial inteira (1, 2, 3...).
* **Entrada Inválida:** Letras ou duplicidade (ex: dois exercícios marcados como nº 1).
* **Resultado Esperado:** O Admin é impedido de salvar a rotina com ordem inválida.

<a id="t12"></a>
**T12 — Registro de Tempo Total** (Responsável: Henrique Medeiros)
* **Foco:** RN07 – Indicadores de evolução.
* **Entrada Válida:** Valores numéricos positivos de tempo armazenado.
* **Entrada Inválida:** Valores negativos em caso de erro de timer.
* **Resultado Esperado:** O sistema ignora métricas de tempo negativas para os indicadores.

---

### Análise de Valor de Borda

<a id="t13"></a>
**T13 — Limite Inferior de Duração da Rotina** (Responsável: Brenda Leal)
* **Foco:** RN04 e RN-A02 – Limite de 10 a 30 minutos.
* **Teste:** Configurar duração total da rotina para 10 minutos.
* **Resultado Esperado:** Válido. O sistema permite salvar.

<a id="t14"></a>
**T14 — Violação do Limite Inferior da Rotina** (Responsável: Brenda Leal)
* **Foco:** RN04 e RN-A02 – Limite de 10 a 30 minutos.
* **Teste:** Configurar duração total da rotina para 9 minutos.
* **Resultado Esperado:** Inválido. Sistema bloqueia criação por segurança.

<a id="t15"></a>
**T15 — Limite Superior de Duração da Rotina** (Responsável: Douglas S.)
* **Foco:** RN04 e RN-A02 – Limite de 10 a 30 minutos.
* **Teste:** Configurar duração total da rotina para 30 minutos.
* **Resultado Esperado:** Válido. O sistema permite salvar.

<a id="t16"></a>
**T16 — Violação do Limite Superior da Rotina** (Responsável: Douglas S.)
* **Foco:** RN04 e RN-A02 – Limite de 10 a 30 minutos.
* **Teste:** Configurar duração total da rotina para 31 minutos.
* **Resultado Esperado:** Inválido. Sistema emite erro alertando o limite de 30 minutos para idosos.

<a id="t17"></a>
**T17 — Limite Mínimo de Exercícios por Rotina** (Responsável: Enã Araújo)
* **Foco:** RN-A02 – Lista de exercícios.
* **Teste:** Admin adiciona 1 exercício na lista da rotina.
* **Resultado Esperado:** Válido. A rotina pode existir com no mínimo um exercício.

<a id="t18"></a>
**T18 — Violação de Lista de Exercícios Vazia** (Responsável: Enã Araújo)
* **Foco:** RN-A02 – Lista de exercícios.
* **Teste:** Admin tenta salvar uma rotina com 0 exercícios na lista.
* **Resultado Esperado:** Inválido. Sistema exige pelo menos um exercício.

<a id="t19"></a>
**T19 — Contagem de Dias Ativos: Estado Inicial** (Responsável: Eduardo Lopes)
* **Foco:** RN07 e RF13 – Acompanhamento de progresso.
* **Teste:** Usuário recém-cadastrado (0 dias ativos).
* **Resultado Esperado:** O painel exibe "0" sem erros de cálculo.

<a id="t20"></a>
**T20 — Contagem de Dias Ativos: Primeiro Incremento** (Responsável: Eduardo Lopes)
* **Foco:** RN07 e RF13 – Acompanhamento de progresso.
* **Teste:** Usuário completa atividades no primeiro dia.
* **Resultado Esperado:** O contador altera de 0 para 1.

<a id="t21"></a>
**T21 — Contagem de Treinos Realizados: Estado Inicial** (Responsável: Eduardo Luciano)
* **Foco:** RN07 e RF13 – Número de treinos.
* **Teste:** Verificação da dashboard com 0 treinos realizados.
* **Resultado Esperado:** O painel exibe o contador zerado.

<a id="t22"></a>
**T22 — Contagem de Treinos Realizados: Primeiro Incremento** (Responsável: Eduardo Luciano)
* **Foco:** RN07 e RF13 – Número de treinos.
* **Teste:** Finalização com status de conclusão (RN05) do primeiro treino.
* **Resultado Esperado:** O contador de treinos realizados altera de 0 para 1.

<a id="t23"></a>
**T23 — Indicador do Admin: Nenhum Usuário** (Responsável: Henrique Medeiros)
* **Foco:** RN-A03 e RF16 – Quantidade de usuários cadastrados.
* **Teste:** Acesso ao painel do admin com o banco de dados de usuários vazio (0).
* **Resultado Esperado:** Painel exibe 0 usuários cadastrados sem falhas de carregamento.

<a id="t24"></a>
**T24 — Indicador do Admin: Primeiro Usuário** (Responsável: Henrique Medeiros)
* **Foco:** RN-A03 e RF16 – Quantidade de usuários cadastrados.
* **Teste:** Inserção do primeiro cadastro de idoso.
* **Resultado Esperado:** O dashboard atualiza o limite inferior, indo de 0 para 1.

---

### Tabela de Decisão

<a id="t25"></a>
**T25 — Acesso Inicial ao Sistema** (Responsável: Brenda Leal)
* **Foco:** RN01 e Premissas.

| Questionário (RN01) | Aceite do Aviso Médico | Resultado Esperado |
| :--- | :--- | :--- |
| Realizado | Aceito | **Acesso Liberado** às rotinas. |
| Pendente | Aceito | **Bloqueado:** Redireciona ao questionário. |
| Realizado | Rejeitado | **Bloqueado:** Exige aceite para prosseguir. |

<a id="t26"></a>
**T26 — Sugestão de Rotina: Perfil Sedentário** (Responsável: Brenda Leal)
* **Foco:** RN02 e RN03.

| Perfil do Idoso | Rotina é para Sedentário? | Rotina tem Contraindicação? | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| Sedentário | Sim | Não | **Exibe Rotina.** |
| Sedentário | Sim | Sim | **Oculta Rotina** (RN03 bloqueia). |

<a id="t27"></a>
**T27 — Sugestão de Rotina: Perfil Ativo Leve** (Responsável: Douglas S.)
* **Foco:** RN02 e RN03.

| Perfil do Idoso | Rotina é para Ativo Leve? | Rotina tem Contraindicação? | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| Ativo Leve | Sim | Não | **Exibe Rotina.** |
| Ativo Leve | Não | Não | **Oculta Rotina.** |

<a id="t28"></a>
**T28 — Sugestão de Rotina: Perfil Ativo Moderado** (Responsável: Douglas S.)
* **Foco:** RN02 e RN03.

| Perfil do Idoso | Rotina é para Moderado? | Rotina tem Contraindicação? | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| Ativo Moderado | Sim | Não | **Exibe Rotina.** |
| Ativo Moderado | Sim | Sim | **Oculta Rotina.** |

<a id="t29"></a>
**T29 — Registro Completo de Treino** (Responsável: Enã Araújo)
* **Foco:** RN05 e RN06.

| Treino Finalizado? | Dificuldade Avaliada? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Registra** data, rotina e status (RN05). |
| Sim | Não | **Bloqueia** e exige feedback. |

<a id="t30"></a>
**T30 — Cadastro de Exercício pelo Admin** (Responsável: Enã Araújo)
* **Foco:** RN-A01 e Restrições.

| Nome/Desc. Preenchidos? | Dificuldade Inserida? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Cadastro Salvo.** |
| Sim | Não | **Erro:** Dificuldade obrigatória. |
| Não | Sim | **Erro:** Nome/Desc obrigatórios. |

<a id="t31"></a>
**T31 — Criação de Rotina pelo Admin** (Responsável: Eduardo Lopes)
* **Foco:** RN-A02 e RN04.

| Duração entre 10 e 30m? | Possui Exercícios? | Perfil Definido? | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| Sim | Sim | Sim | **Rotina Publicada.** |
| Não | Sim | Sim | **Bloqueio:** Violação de duração (RN04). |
| Sim | Não | Sim | **Bloqueio:** Sem exercícios. |

<a id="t32"></a>
**T32 — Visualização de Dados pelo Familiar** (Responsável: Eduardo Lopes)
* **Foco:** RF14 e US07.

| Conta Cadastrada? | Vinculada ao Idoso? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Acesso Liberado** ao progresso e histórico. |
| Sim | Não | **Sem Acesso** a dados de terceiros. |

<a id="t33"></a>
**T33 — Disparo de Lembrete de Atividade** (Responsável: Eduardo Luciano)
* **Foco:** RF15 e US04.

| Horário Configurado Atingido? | Treino do Dia Concluído? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Não | **Envia Notificação** de incentivo. |
| Sim | Sim | **Não envia** (Já realizou). |

<a id="t34"></a>
**T34 — Exibição de Dashboard Administrativo** (Responsável: Eduardo Luciano)
* **Foco:** RN-A03, RF16 e US10.

| Sistema Ativo? | Usuário é Admin? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Mostra Dashboard** (Nº Usuários, Treinos, etc). |
| Sim | Não | **Acesso Negado.** |

<a id="t35"></a>
**T35 — Exibição de Restrição por Condição** (Responsável: Henrique Medeiros)
* **Foco:** RN01 e RN03.

| Usuário relatou limitação? | Exercício possui a contraindicação? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Oculta Exercício** (Incompatível). |
| Sim | Não | **Exibe Exercício.** |

<a id="t36"></a>
**T36 — Exibição de Indicadores de Progresso** (Responsável: Henrique Medeiros)
* **Foco:** RN07, RF13 e US05.

| Possui Dias Ativos? | Realizou Treinos? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Gera Gráficos/Estatísticas** (Dias, Treinos, Tempo). |
| Não | Não | **Exibe Painel Zerado** ("Comece seu primeiro treino"). |