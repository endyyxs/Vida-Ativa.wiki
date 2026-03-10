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