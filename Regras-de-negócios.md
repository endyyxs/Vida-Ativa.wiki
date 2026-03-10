# Regras de Negócio – MVP

## RN01 – Avaliação inicial obrigatória
Todo usuário deve realizar um questionário inicial antes de iniciar atividades físicas.

Objetivo: identificar limitações físicas e nível de atividade.

---

## RN02 – Classificação do perfil do usuário
Com base na avaliação inicial, o usuário será classificado em um perfil de atividade.

Exemplo:
- sedentário
- ativo leve
- ativo moderado

Essa classificação define quais rotinas de treino serão recomendadas.

---

## RN03 – Restrição de exercícios por condição
O sistema não deve sugerir exercícios incompatíveis com as limitações físicas informadas pelo usuário.

---

## RN04 – Limitação de duração do treino
As rotinas de treino disponibilizadas devem possuir duração entre **10 e 30 minutos**, visando garantir segurança e aderência do público idoso.

---

## RN05 – Registro de atividades
Toda execução de treino deve ser registrada contendo:

- usuário
- data
- rotina executada
- status de conclusão

---

## RN06 – Feedback do usuário
Após a realização do treino, o usuário deve avaliar o nível de dificuldade da atividade.

Exemplo:
- fácil
- moderado
- difícil

---

## RN07 – Acompanhamento de progresso
O sistema deve apresentar indicadores básicos de evolução do usuário.

Exemplo:
- dias ativos
- treinos realizados
- tempo total de atividade

---

# Regras de Negócio – Administração (MVP)

## RN-A01 – Gerenciamento de exercícios

O administrador deve ser responsável por cadastrar, editar e remover exercícios disponíveis para composição das rotinas.

Cada exercício cadastrado deve conter informações suficientes para garantir execução segura.

**Objetivo:** garantir que os exercícios disponibilizados no aplicativo sejam adequados ao público idoso.

---

## RN-A02 – Gerenciamento de rotinas de treino

O administrador deve poder criar e gerenciar rotinas de treino compostas por um conjunto de exercícios.

Cada rotina deve definir:

- lista de exercícios  
- ordem de execução  
- duração total da rotina  
- perfil de usuário recomendado (sedentário, ativo leve, ativo moderado)

**Objetivo:** disponibilizar rotinas de treino organizadas e adequadas ao perfil dos usuários.

---

## RN-A03 – Acompanhamento de uso pelos usuários

O administrador deve ter acesso a informações gerais de uso pelos usuários, incluindo indicadores básicos como:

- quantidade de usuários cadastrados  
- número de treinos realizados  
- nível médio de atividade dos usuários  

**Objetivo:** permitir o acompanhamento do uso das rotinas pelos usuários.

# Restrições

Cada exercício deve conter informações suficientes para garantir execução segura, incluindo:

- nome do exercício
- descrição da execução
- nível de dificuldade
- contraindicações quando aplicável

---

# Premissas

O aplicativo não substitui orientação médica ou fisioterapêutica.

Todos os treinos devem apresentar aviso informando essa condição ao usuário.