_Esta seção descreve as funcionalidades que o sistema **Vida Ativa** deverá oferecer para permitir o acompanhamento das atividades físicas de idosos, bem como a interação entre familiares e profissionais de saúde._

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

# Matriz de Rastreabilidade: Requisitos x Justificativas (HU/RN)

Esta seção apresenta os Requisitos Funcionais (RF) correlacionados às Histórias de Usuário (US) e Regras de Negócio (RN) que justificam sua existência no sistema **Vida Ativa**.

| ID | Requisito Funcional | Descrição Técnica | Justificativa (HU / RN) |
| :--- | :--- | :--- | :--- |
| **RF01** | Cadastro de Idosos | O sistema deve capturar dados básicos e limitações físicas no registro inicial. | **HU01** / **RN01** |
| **RF02** | Cadastro de Familiares | Permitir vínculo entre a conta do familiar e o perfil do idoso. | **HU07** |
| **RF03** | Cadastro de Profissionais | Módulo de registro para especialistas em saúde e administradores. | **Persona 3** |
| **RF04** | Avaliação Inicial | Interface de questionário obrigatório antes do acesso ao primeiro treino. | **HU01** / **RN01** |
| **RF05** | Classificação Automática | Algoritmo que define o perfil (Sedentário, Ativo, etc.) via respostas. | **RN02** |
| **RF06** | Gestão de Exercícios | Interface para upload de vídeos, descrições e contraindicações. | **HU08** / **RN-A01** |
| **RF07** | Gestão de Rotinas | Ferramenta para agrupar exercícios em sequências de 10 a 30 min. | **HU09** / **RN04** / **RN-A02** |
| **RF08** | Recomendação de Planos | Filtragem de treinos baseada no perfil e limitações do usuário. | **HU02** / **RN03** |
| **RF09** | Player de Exercícios | Exibição de vídeos e instruções durante a execução do treino. | **HU02** / **HU06** |
| **RF10** | Log de Execução | Gravação de data, hora e status de conclusão após o treino. | **HU03** / **RN05** |
| **RF11** | Feedback de Esforço | Coleta da percepção de dificuldade (Escala de percepção subjetiva). | **HU03** / **RN06** |
| **RF12** | Histórico de Atividades | Listagem cronológica de treinos para idosos e familiares. | **HU05** / **RN07** |
| **RF13** | Dashboard de Progresso | Exibição visual de dias ativos e tempo total acumulado. | **HU05** / **RN07** |
| **RF14** | Painel do Familiar | Acesso restrito aos dados do idoso vinculado para supervisão. | **HU05** / **HU06** |
| **RF15** | Sistema de Notificações | Disparo de alertas push baseados em horários pré-definidos. | **HU04** |
| **RF16** | Relatórios Adm | Visão macro de engajamento e métricas globais para gestão técnica. | **HU10** / **RN-A03** |