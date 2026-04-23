# Modelagem de Testes

Bem-vindo à documentação de testes de caixa-preta do projeto Vida Ativa. Utilize o índice abaixo para navegar pelas especificações.

---

## 📋 Modelo de Caso de Teste
*(Padrão utilizado para documentação dos testes nesta página)*

Para garantir a rastreabilidade e o entendimento, todos os testes a seguir estão estruturados no seguinte formato:
* **ID do Teste:** Identificador único (ex: T1, T2).
* **Foco / Cenário:** A Regra de Negócio (RN) associada e o contexto do usuário.
* **Entradas:** Os dados inseridos ou as condições do sistema.
* **Resultado Esperado:** O comportamento exato que o sistema deve apresentar em caso de sucesso ou falha.

---

## 🗂️ Índice Central de Testes

### 🔀 Técnica 1: Partição de Equivalência
* [T1 — Feedback do Usuário (Dificuldade)](#t1)
* [T2 — Cadastro de Novo Exercício (Admin)](#t2)
* [T3 — Validação de Idade no Cadastro de Idosos](#t3)
* [T4 — Inserção de Peso para Cálculo de IMC](#t4)
* [T5 — Inserção de Altura para Cálculo de IMC](#t5)
* [T6 — Formato de E-mail no Login](#t6)
* [T7 — Validação de Força da Senha](#t7)
* [T8 — Frequência Semanal de Treinos (Meta)](#t8)
* [T9 — Filtro de Busca de Exercícios](#t9)
* [T10 — Seleção de Categoria de Mobilidade](#t10)
* [T11 — Inserção de CPF do Cuidador](#t11)
* [T12 — Avaliação do App na Loja (Feedback)](#t12)

### 📏 Técnica 2: Análise de Valor de Borda
* [T13 — Duração da Rotina de Treino (Limites)](#t13)
* [T14 — Quantidade de Exercícios por Rotina](#t14)
* [T15 — Tempo de Descanso entre Séries](#t15)
* [T16 — Limite de Idade para Perfil "Ativo Avançado"](#t16)
* [T17 — Tamanho da Fonte (Acessibilidade)](#t17)
* [T18 — Peso Máximo Suportado (IMC)](#t18)
* [T19 — Histórico de Treinos Offline](#t19)
* [T20 — Duração do Aquecimento](#t20)
* [T21 — Deslogamento por Inatividade](#t21)
* [T22 — Tamanho do Upload de Laudo Médico](#t22)
* [T23 — Meta de Hidratação Diária](#t23)
* [T24 — Caracteres da Descrição do Exercício (Admin)](#t24)

### 📊 Técnica 3: Tabela de Decisão
* [T25 — Acesso aos Treinos (Termo Médico)](#t25)
* [T26 — Sugestão de Rotinas Seguras](#t26)
* [T27 — Emissão de Alerta de Frequência Cardíaca](#t27)
* [T28 — Desbloqueio de Conquista (Gamificação)](#t28)
* [T29 — Envio de SMS de Emergência (Cuidador)](#t29)
* [T30 — Disparo de Alerta de Sedentarismo](#t30)
* [T31 — Validação de Login no Sistema](#t31)
* [T32 — Geração de Relatório de Saúde Mensal](#t32)
* [T33 — Permissão para Pular Aquecimento](#t33)
* [T34 — Lembrete de Hidratação Baseado no Clima](#t34)
* [T35 — Vínculo de Conta com Cuidador/Familiar](#t35)
* [T36 — Acesso a Conteúdo de Treino Avançado](#t36)

---

## 📝 Especificações dos Testes

### 🔀 Partição de Equivalência

<a id="t1"></a>
#### T1 — Partição de Equivalência: Feedback do Usuário
* **Foco:** RN06 – Feedback do usuário após o treino.
* **Cenário:** O idoso terminou o treino e avalia a dificuldade.
* **Entrada Válida:** "Fácil", "Moderado" ou "Difícil".
* **Entrada Inválida:** Formulário vazio ou texto livre.
* **Resultado Esperado:** O sistema conclui o registro apenas com entradas válidas.

<a id="t2"></a>
#### T2 — Partição de Equivalência: Cadastro de Novo Exercício (Admin)
* **Foco:** RN-A01 – Restrições de Cadastro de Exercício.
* **Cenário:** Administrador cadastrando exercício.
* **Entrada Válida:** Nome + Descrição + Nível de dificuldade preenchidos.
* **Entrada Inválida:** Qualquer campo obrigatório em branco.
* **Resultado Esperado:** Bloqueia o cadastro e exige preenchimento.

<a id="t3"></a>
#### T3 — Partição de Equivalência: Validação de Idade
* **Foco:** RN07 – Público-alvo do sistema.
* **Cenário:** Novo usuário no cadastro.
* **Entrada Válida:** Inteiros entre 60 e 120.
* **Entrada Inválida:** Menores que 60, texto ou números negativos.
* **Resultado Esperado:** Recusa o cadastro informando a idade mínima de 60 anos.

<a id="t4"></a>
#### T4 — Partição de Equivalência: Inserção de Peso para IMC
* **Foco:** RN08 – Atualização de medidas físicas.
* **Cenário:** Usuário atualizando peso no perfil.
* **Entrada Válida:** Numéricos positivos > 0.
* **Entrada Inválida:** 0, negativos ou caracteres especiais.
* **Resultado Esperado:** Rejeita atualização e exibe erro de formato.

<a id="t5"></a>
#### T5 — Partição de Equivalência: Inserção de Altura para IMC
* **Foco:** RN08 – Atualização de medidas físicas.
* **Cenário:** Usuário preenchendo a altura em metros.
* **Entrada Válida:** Decimais entre 1.00 e 2.50.
* **Entrada Inválida:** Valores irreais (ex: 0.50, 3.00) ou texto.
* **Resultado Esperado:** Exibe mensagem solicitando uma altura válida.

<a id="t6"></a>
#### T6 — Partição de Equivalência: Formato de E-mail no Login
* **Foco:** RN14 – Autenticação de usuários.
* **Cenário:** Preenchimento do campo e-mail.
* **Entrada Válida:** Formato padrão com "@" e domínio (ex: usuario@email.com).
* **Entrada Inválida:** Ausência de "@", domínio incompleto (ex: usuario.com).
* **Resultado Esperado:** Bloqueia a tentativa de login e pede formato correto.

<a id="t7"></a>
#### T7 — Partição de Equivalência: Validação de Força da Senha
* **Foco:** RN15 – Segurança de conta.
* **Cenário:** Criação de senha no cadastro.
* **Entrada Válida:** Mínimo de 8 caracteres, contendo letras e números.
* **Entrada Inválida:** Menos de 8 caracteres ou apenas números (ex: 12345).
* **Resultado Esperado:** Impede a criação e indica as regras de senha.

<a id="t8"></a>
#### T8 — Partição de Equivalência: Frequência Semanal de Treinos
* **Foco:** RN16 – Definição de metas.
* **Cenário:** Idoso escolhendo quantos dias quer treinar na semana.
* **Entrada Válida:** Inteiros de 1 a 7.
* **Entrada Inválida:** 0, ou números maiores que 7.
* **Resultado Esperado:** Aceita apenas dias correspondentes a uma semana real.

<a id="t9"></a>
#### T9 — Partição de Equivalência: Filtro de Busca de Exercícios
* **Foco:** RN17 – Navegação na biblioteca.
* **Cenário:** Usuário buscando exercícios por categoria.
* **Entrada Válida:** Categorias existentes ("Força", "Alongamento", "Equilíbrio").
* **Entrada Inválida:** Termos não catalogados ou caracteres especiais.
* **Resultado Esperado:** Para entradas inválidas, exibe "Nenhum exercício encontrado".

<a id="t10"></a>
#### T10 — Partição de Equivalência: Seleção de Categoria de Mobilidade
* **Foco:** RN18 – Acessibilidade de perfil.
* **Cenário:** Configuração de auxílio de locomoção.
* **Entrada Válida:** "Cadeirante", "Usa Bengala", "Mobilidade Total".
* **Entrada Inválida:** Textos soltos que fujam da seleção.
* **Resultado Esperado:** O sistema adapta as rotinas sugeridas com base na entrada válida selecionada.

<a id="t11"></a>
#### T11 — Partição de Equivalência: Inserção de CPF do Cuidador
* **Foco:** RN19 – Vínculo familiar.
* **Cenário:** Idoso adicionando CPF do seu cuidador no app.
* **Entrada Válida:** 11 dígitos numéricos válidos.
* **Entrada Inválida:** Letras, < 11 dígitos ou CPF com dígito verificador incorreto.
* **Resultado Esperado:** Retorna erro de "CPF Inválido".

<a id="t12"></a>
#### T12 — Partição de Equivalência: Avaliação do App na Loja
* **Foco:** RN20 – Feedback da plataforma.
* **Cenário:** Modal interno pedindo nota ao app.
* **Entrada Válida:** 1 a 5 estrelas.
* **Entrada Inválida:** 0 estrelas (não selecionou nenhuma).
* **Resultado Esperado:** O botão de "Enviar Avaliação" permanece desabilitado até receber entrada válida.

---

### 📏 Análise de Valor de Borda

<a id="t13"></a>
#### T13 — Valor de Borda: Duração da Rotina de Treino
* **Foco:** RN04 e RN-A02 – Limites de segurança do treino (10 a 30 min).
* **Testes:**
  * 9 min → **Inválido** (Erro: Mínimo 10 min).
  * 10 min → **Válido**.
  * 30 min → **Válido**.
  * 31 min → **Inválido** (Erro: Máximo 30 min).

<a id="t14"></a>
#### T14 — Valor de Borda: Quantidade de Exercícios por Rotina
* **Foco:** RN09 – Uma rotina deve ter de 3 a 8 exercícios.
* **Testes:**
  * 2 exercícios → **Inválido** (Botão desabilitado).
  * 3 exercícios → **Válido**.
  * 8 exercícios → **Válido**.
  * 9 exercícios → **Inválido** (Bloqueia adição).

<a id="t15"></a>
#### T15 — Valor de Borda: Tempo de Descanso entre Séries
* **Foco:** RN10 – Tempo entre 45 e 120 segundos.
* **Testes:**
  * 44s → **Inválido** (Descanso insuficiente).
  * 45s → **Válido**.
  * 120s → **Válido**.
  * 121s → **Inválido** (Excede limite).

<a id="t16"></a>
#### T16 — Valor de Borda: Limite de Idade para Perfil "Ativo Avançado"
* **Foco:** RN11 – Perfil sem laudo extra mantido até 75 anos.
* **Testes:**
  * 75 anos → **Válido** (Mantém status).
  * 76 anos → **Inválido/Condicional** (Rebaixa para Ativo Leve).

<a id="t17"></a>
#### T17 — Valor de Borda: Tamanho da Fonte (Acessibilidade)
* **Foco:** RN21 – Escala de zoom (1.0x a 2.0x).
* **Testes:**
  * 0.9x → **Inválido** (Fora do range).
  * 1.0x → **Válido**.
  * 2.0x → **Válido**.
  * 2.1x → **Inválido** (Interface bloqueia ampliação extra).

<a id="t18"></a>
#### T18 — Valor de Borda: Peso Máximo Suportado (IMC)
* **Foco:** RN08 – Limite do banco de dados para peso (300kg).
* **Testes:**
  * 300kg → **Válido** (Salva perfil).
  * 301kg → **Inválido** (Exige contato com suporte).

<a id="t19"></a>
#### T19 — Valor de Borda: Histórico de Treinos Offline
* **Foco:** RN22 – Armazenamento local sem internet (Máx 30 dias).
* **Testes:**
  * 30 dias sem sync → **Válido** (Dados armazenados).
  * 31 dias sem sync → **Inválido/Condicional** (Exclui dados do dia 1 para gravar o novo).

<a id="t20"></a>
#### T20 — Valor de Borda: Duração do Aquecimento
* **Foco:** RN23 – Regra médica de aquecimento (3 a 10 minutos).
* **Testes:**
  * 2 min → **Inválido** (Risco de lesão).
  * 3 min → **Válido**.
  * 10 min → **Válido**.
  * 11 min → **Inválido** (Muito longo para aquecimento).

<a id="t21"></a>
#### T21 — Valor de Borda: Deslogamento por Inatividade
* **Foco:** RN24 – Segurança de sessão (15 minutos inativo).
* **Testes:**
  * 14m 59s → **Válido** (Sessão mantida).
  * 15m 00s → **Inválido/Condicional** (Encerra sessão e pede senha).

<a id="t22"></a>
#### T22 — Valor de Borda: Tamanho do Upload de Laudo Médico
* **Foco:** RN25 – Limite de arquivo (Máx 5MB).
* **Testes:**
  * 5.0 MB → **Válido** (Upload concluído).
  * 5.1 MB → **Inválido** (Erro: "Arquivo excede 5MB").

<a id="t23"></a>
#### T23 — Valor de Borda: Meta de Hidratação Diária
* **Foco:** RN26 – Consumo máximo seguro (5000ml).
* **Testes:**
  * 5000 ml → **Válido** (Registra consumo).
  * 5001 ml → **Inválido** (Dispara alerta de consumo hídrico excessivo).

<a id="t24"></a>
#### T24 — Valor de Borda: Caracteres da Descrição do Exercício
* **Foco:** RN-A03 – Banco de dados (Admin - Máx 500 caracteres).
* **Testes:**
  * 500 chars → **Válido** (Salva exercício).
  * 501 chars → **Inválido** (Trava digitação / Erro de limite).

---

### 📊 Tabela de Decisão

<a id="t25"></a>
#### T25 — Tabela de Decisão: Acesso aos Treinos (Termo Médico)
* **Foco:** RN01 e RN02 – Fluxo de triagem.

| Questionário (RN01) | Aceitou Aviso | Resultado Esperado do Sistema |
| :--- | :--- | :--- |
| Realizado | Sim | **Acesso Liberado** |
| Realizado | Não | **Bloqueado:** Exibe termo. |
| Pendente | Sim | **Bloqueado:** Exibe questionário. |
| Pendente | Não | **Bloqueado:** Exibe aviso e questionário. |

<a id="t26"></a>
#### T26 — Tabela de Decisão: Sugestão de Rotinas Seguras
* **Foco:** RN02 e RN03 – Restrições físicas.

| Perfil (RN02) | Tem Contraindicação? | Resultado Esperado do Sistema |
| :--- | :--- | :--- |
| Sedentário | Não | **Exibir Rotina** de nível sedentário. |
| Sedentário | Sim | **Ocultar Rotina** (Segurança). |
| Ativo Leve | Não | **Exibir Rotina** de ativo leve. |
| Qualquer | Sim | **Ocultar Rotina** (Restrição anula perfil). |

<a id="t27"></a>
#### T27 — Tabela de Decisão: Emissão de Alerta de Frequência Cardíaca
* **Foco:** RN12 – Monitoramento em tempo real.

| Relógio Conectado | BPM > 120? | Resultado Esperado do Sistema |
| :--- | :--- | :--- |
| Sim | Sim | **Alerta Crítico:** Pausa o treino. |
| Sim | Não | **Sem Alerta:** Treino normal. |
| Não | N/A | **Aviso:** "Dispositivo não conectado." |

<a id="t28"></a>
#### T28 — Tabela de Decisão: Desbloqueio de Conquista (Gamificação)
* **Foco:** RN13 – Incentivo de uso.

| Treino 100% | Avaliou Dificuldade? | 3 dias seguidos? | Resultado Esperado do Sistema |
| :--- | :--- | :--- | :--- |
| Sim | Sim | Sim | **Ganha Medalha** de Sequência. |
| Sim | Sim | Não | **Salva Treino** sem medalha. |
| Sim | Não | Sim | **Pendente:** Pede feedback. |
| Não | N/A | N/A | **Sem Ação.** |

<a id="t29"></a>
#### T29 — Tabela de Decisão: Envio de SMS de Emergência
* **Foco:** RN27 – Segurança do Idoso.

| BPM > 130 (2 min)? | Clicou "Estou Bem"? | Cuidador Cadastrado? | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| Sim | Não | Sim | **Envia SMS** com localização. |
| Sim | Sim | Sim | **Cancela Alerta.** |
| Sim | Não | Não | **Alerta Sonoro** no celular do idoso. |

<a id="t30"></a>
#### T30 — Tabela de Decisão: Disparo de Alerta de Sedentarismo
* **Foco:** RN28 – Retenção de usuários.

| Dias Inativo | Notificações Ativas? | Resultado Esperado |
| :--- | :--- | :--- |
| > 3 dias | Sim | **Dispara Push:** "Sentimos sua falta". |
| > 3 dias | Não | **Apenas registra** no log interno. |
| < 3 dias | Sim/Não | **Nenhuma ação.** |

<a id="t31"></a>
#### T31 — Tabela de Decisão: Validação de Login no Sistema
* **Foco:** RN14 – Autenticação.

| E-mail Correto? | Senha Correta? | Conta Bloqueada? | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| Sim | Sim | Não | **Login Aprovado.** |
| Sim | Não | Não | **Erro:** "Credenciais Inválidas". |
| Sim | Sim | Sim | **Erro:** "Conta Suspensa. Contate o Suporte". |

<a id="t32"></a>
#### T32 — Tabela de Decisão: Geração de Relatório Mensal
* **Foco:** RN29 – Exportação de dados médicos.

| Completou 1 mês? | Fez >1 Treino? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Gera PDF** e libera download. |
| Sim | Não | **Gera Aviso:** "Dados insuficientes". |
| Não | Sim/Não | **Botão Desabilitado.** |

<a id="t33"></a>
#### T33 — Tabela de Decisão: Permissão para Pular Aquecimento
* **Foco:** RN30 – Segurança climática e etária.

| Idade > 75 anos? | Temperatura Local < 15°C? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Bloqueia Botão** "Pular Aquecimento". |
| Sim | Não | **Bloqueia Botão** (Regra de idade impera). |
| Não | Não | **Permite Pular** (Exibe aviso de risco). |

<a id="t34"></a>
#### T34 — Tabela de Decisão: Lembrete de Hidratação Baseado no Clima
* **Foco:** RN31 – Prevenção de desidratação.

| Finalizou Treino? | Clima Local > 30°C? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Notificação Extra:** "Beba 500ml agora". |
| Sim | Não | **Notificação Padrão:** "Beba 250ml". |
| Não | Sim/Não | **Sem notificação** (Segue timer diário). |

<a id="t35"></a>
#### T35 — Tabela de Decisão: Vínculo de Conta com Cuidador
* **Foco:** RN19 – Autorização de compartilhamento de dados.

| Cuidador Aceitou Convite? | Idoso Confirmou no App? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim | Sim | **Vínculo Ativo:** Compartilha dados. |
| Sim | Não | **Pendente:** Aguardando idoso. |
| Não | N/A | **Vínculo Inativo.** |

<a id="t36"></a>
#### T36 — Tabela de Decisão: Acesso a Conteúdo Premium
* **Foco:** RN32 – Monetização/Plano Avançado.

| Plano Ativo? | Perfil é "Ativo"? | Resultado Esperado |
| :--- | :--- | :--- |
| Sim (Premium) | Sim | **Libera Acesso** aos vídeos avançados. |
| Sim (Premium) | Não (Sedentário)| **Bloqueia Treinos,** libera apenas Dicas Nutricionais. |
| Não (Grátis) | Sim/Não | **Exibe Paywall** (Tela de compra). |

---
*[Voltar ao topo](#modelagem-de-testes)*