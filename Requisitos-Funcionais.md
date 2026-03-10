# Requisitos Funcionais

Esta seção descreve as funcionalidades que o sistema **Vida Ativa** deverá oferecer para permitir o acompanhamento das atividades físicas de idosos, bem como a interação entre familiares e profissionais de saúde.

## Índice

- [RF01 – Cadastro de usuários idosos](#rf01--cadastro-de-usuários-idosos)
- [RF02 – Cadastro de familiares responsáveis](#rf02--cadastro-de-familiares-responsáveis)
- [RF03 – Cadastro de profissionais de saúde](#rf03--cadastro-de-profissionais-de-saúde)
- [RF04 – Realização da avaliação inicial](#rf04--realização-da-avaliação-inicial)
- [RF05 – Classificação do perfil de atividade](#rf05--classificação-do-perfil-de-atividade)
- [RF06 – Cadastro de exercícios](#rf06--cadastro-de-exercícios)
- [RF07 – Gerenciamento de rotinas de treino](#rf07--gerenciamento-de-rotinas-de-treino)
- [RF08 – Disponibilização de planos de atividades](#rf08--disponibilização-de-planos-de-atividades)
- [RF09 – Visualização de exercícios e materiais](#rf09--visualização-de-exercícios-e-materiais)
- [RF10 – Registro de atividades realizadas](#rf10--registro-de-atividades-realizadas)
- [RF11 – Registro de dificuldade do treino](#rf11--registro-de-dificuldade-do-treino)
- [RF12 – Histórico de atividades](#rf12--histórico-de-atividades)
- [RF13 – Acompanhamento de progresso](#rf13--acompanhamento-de-progresso)
- [RF14 – Compartilhamento de informações com familiares](#rf14--compartilhamento-de-informações-com-familiares)
- [RF15 – Envio de lembretes de atividades](#rf15--envio-de-lembretes-de-atividades)
- [RF16 – Acompanhamento geral pelo administrador](#rf16--acompanhamento-geral-pelo-administrador)

---

## RF01 – Cadastro de usuários idosos

O sistema deve permitir o cadastro de usuários idosos contendo informações básicas necessárias para o acompanhamento das atividades físicas.

Exemplos de informações:

- nome  
- idade  
- sexo  
- nível de atividade física  
- limitações físicas informadas  

---

## RF02 – Cadastro de familiares responsáveis

O sistema deve permitir que familiares sejam cadastrados e vinculados a um idoso para acompanhar suas atividades físicas.

Os familiares cadastrados poderão visualizar o progresso e os registros de atividades do idoso.

---

## RF03 – Cadastro de profissionais de saúde

O sistema deve permitir que profissionais da área de saúde se cadastrem na plataforma para acompanhar e orientar atividades físicas dos idosos.

---

## RF04 – Realização da avaliação inicial

O sistema deve apresentar um questionário inicial obrigatório para novos usuários antes do início das atividades físicas.

As respostas do questionário serão utilizadas para classificar o perfil de atividade do usuário.

---

## RF05 – Classificação do perfil de atividade

O sistema deve classificar automaticamente o usuário em um perfil de atividade física com base na avaliação inicial.

Perfis possíveis incluem:

- sedentário  
- ativo leve  
- ativo moderado  

Essa classificação será utilizada para recomendar rotinas de exercícios adequadas.

---

## RF06 – Cadastro de exercícios

O sistema deve permitir que administradores cadastrem exercícios físicos que poderão ser utilizados nas rotinas de treino.

Cada exercício deve conter:

- nome  
- descrição  
- nível de dificuldade  
- possíveis contraindicações  
- material ilustrativo ou vídeo demonstrativo  

---

## RF07 – Gerenciamento de rotinas de treino

O sistema deve permitir que administradores criem rotinas de treino compostas por um conjunto de exercícios.

Cada rotina deve conter:

- lista de exercícios  
- ordem de execução  
- duração total  
- perfil de usuário recomendado  

---

## RF08 – Disponibilização de planos de atividades

O sistema deve permitir que rotinas de treino sejam disponibilizadas aos usuários de acordo com seu perfil de atividade.

O sistema não deve recomendar rotinas incompatíveis com as limitações físicas informadas pelo usuário.

---

## RF09 – Visualização de exercícios e materiais

O sistema deve permitir que o usuário visualize os exercícios da rotina contendo vídeos demonstrativos ou materiais ilustrativos para facilitar a execução.

---

## RF10 – Registro de atividades realizadas

O sistema deve permitir que o usuário registre a realização de uma rotina de treino.

O registro deve conter:

- usuário  
- data  
- rotina realizada  
- status de conclusão  

---

## RF11 – Registro de dificuldade do treino

Após a realização de uma atividade física, o sistema deve permitir que o usuário informe o nível de dificuldade do treino.

Exemplos de níveis:

- fácil  
- moderado  
- difícil  

---

## RF12 – Histórico de atividades

O sistema deve permitir que usuários e familiares visualizem o histórico de atividades físicas realizadas.

---

## RF13 – Acompanhamento de progresso

O sistema deve apresentar indicadores de progresso do usuário ao longo do tempo.

Exemplos:

- dias ativos  
- número de treinos realizados  
- tempo total de atividade física  

---

## RF14 – Compartilhamento de informações com familiares

O sistema deve permitir que familiares vinculados ao idoso visualizem o progresso, atividades realizadas e rotinas de treino recomendadas.

---

## RF15 – Envio de lembretes de atividades

O sistema deve permitir o envio de lembretes ou notificações para incentivar o usuário a realizar suas atividades físicas.

---

## RF16 – Acompanhamento geral pelo administrador

O sistema deve permitir que administradores visualizem informações gerais de uso da plataforma.

Exemplos:

- quantidade de usuários cadastrados  
- número de treinos realizados  
- nível médio de atividade dos usuários  