Esta seção apresenta e descreve as Regras de Negócio que orientam o funcionamento do sistema, definindo as condições, restrições e diretrizes necessárias para garantir a execução adequada das funcionalidades do projeto.

---

### RN01 – Avaliação inicial obrigatória
- Descrição: Todo usuário deve realizar um questionário inicial antes de iniciar atividades físicas.
- Objetivo: identificar limitações físicas e nível de atividade.
- Impacto: HU01

### RN02 – Classificação do perfil do usuário
- Descrição: Com base na avaliação inicial, o usuário será classificado em um perfil de atividade.
- Objetivo: Essa classificação define quais rotinas de treino serão recomendadas.
-  Impacto: HU01, HU02

### RN03 – Restrição de exercícios por condição
- Descrição: Os exercícios sugeridos pelo sistema não devem ser compatíveis com as limitações físicas informadas pelo usuário.
- Objetivo: Garantir a segurança do usuário, evitando a recomendação de exercícios que possam causar desconforto, lesões ou agravar condições físicas existentes.
- Impacto: HU02


### RN04 – Limitação de duração do treino
- Descrição: As rotinas de treino disponibilizadas devem possuir duração entre **10 e 30 minutos**, visando garantir segurança e aderência do público idoso.
- Objetivo: Disponibilizar treinos adequados à capacidade física do público-alvo, promovendo a prática regular de exercícios de forma segura e acessível.
- Impacto: HU02, HU09

### RN05 – Registro de atividades
- Descrição: Toda execução de treino deve ser registrada contendo: usuário, data, rotina executada, status de conclusão.
- Objetivo: Permitir o acompanhamento das atividades realizadas, gerando histórico para análise de progresso e monitoramento do engajamento dos usuários.
- Impacto: HU03

### RN06 – Feedback do usuário
- Descrição: O usuário deve avaliar o nível de dificuldade da atividade após a realização do treino.
- Objetivo: Coletar informações sobre a percepção do usuário em relação aos exercícios, auxiliando na avaliação da adequação das rotinas propostas.
- Impacto: HU03

### RN07 – Acompanhamento de progresso
- Descrição: O usuário deve deve ter acesso aos indicadores básicos.
- Objetivo: Permitir que o usuário acompanhe sua evolução ao longo do tempo, incentivando a continuidade das atividades físicas.
- Impacto: HU03, HU05

---

## Regras de Negócio – Administração (MVP)

### RN-A01 – Gerenciamento de exercícios

- Descrição: O administrador deve ser responsável por cadastrar, editar e remover exercícios disponíveis para composição das rotinas.
Cada exercício cadastrado deve conter informações suficientes para garantir execução segura.
- **Objetivo:** garantir que os exercícios disponibilizados no aplicativo sejam adequados ao público idoso.
- Impacto: HU08


### RN-A02 – Gerenciamento de rotinas de treino

- Descrição: O administrador deve poder criar e gerenciar rotinas de treino compostas por um conjunto de exercícios. Cada rotina deve definir: lista de exercícios, ordem de execução duração total da rotina, perfil de usuário recomendado (sedentário, ativo leve, ativo moderado).
- Objetivo: disponibilizar rotinas de treino organizadas e adequadas ao perfil dos usuários.
- Impacto: HU09


### RN-A03 – Acompanhamento de uso pelos usuários

- Descrição: O administrador deve ter acesso a informações gerais de uso pelos usuários, incluindo indicadores básicos como: quantidade de usuários cadastrados, número de treinos realizados e nível médio de atividade dos usuários.  
- Objetivo: permitir o acompanhamento do uso das rotinas pelos usuários.
- Impacto: HU10

## Restrições

- Descrição: Cada exercício deve conter informações suficientes para garantir execução segura, incluindo: nome do exercício, descrição da execução, nível de dificuldade e contraindicações quando aplicável.
- Impacto: HU08

---

## Premissas

- Descrição: O aplicativo não substitui orientação médica ou fisioterapêutica. Todos os treinos devem apresentar aviso informando essa condição ao usuário.
- Impacto: HU11