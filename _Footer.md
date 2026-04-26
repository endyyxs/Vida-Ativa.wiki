# Análise e Controle de Risco de Produto

## Sistema de acompanhamento de idosos com fisioterapia e educação física

O sistema permite que profissionais de fisioterapia e educação física cadastrem exercícios para pacientes idosos, utilizando vídeos e imagens ilustrativas, além do acompanhamento da execução das atividades, tempo de realização e comunicação por chat.

A análise FMEA foi aplicada para identificar possíveis modos de falha do produto, considerando riscos relacionados ao uso do sistema e impactos diretos na segurança e acompanhamento dos pacientes.

---

# Tabela FMEA

| ID | Função do Sistema | Modo de Falha | Efeito da Falha | Causa Potencial | Severidade | Ocorrência | Detecção | RPN | Ação Recomendada |
|---|---|---|---|---|---:|---:|---:|---:|---|
| F1 | Cadastro de exercícios | Exercício incompatível com condição do idoso | Lesão ou agravamento clínico | Falta de validação por perfil clínico | 10 | 6 | 4 | 240 | Validar perfil clínico antes da liberação |
| F2 | Upload de vídeos | Vídeo corrompido ou indisponível | Execução incorreta do exercício | Falha no upload | 8 | 5 | 4 | 160 | Validar formato e reprodução automática |
| F3 | Registro de execução | Exercício realizado não é salvo | Perda de acompanhamento clínico | Falha de persistência no banco | 8 | 5 | 5 | 200 | Teste de persistência e backup |
| F4 | Sistema de chat | Mensagem não enviada | Falta de orientação ao paciente | Falha de sincronização | 7 | 6 | 5 | 210 | Teste de entrega e confirmação |
| F5 | Controle de acesso | Paciente acessa área restrita | Alteração indevida de informações | Falha de autenticação | 9 | 4 | 3 | 108 | Reforçar regras de permissão |

---

# Matriz FMEA

## Alto Risco

- F1 – Exercício incompatível com condição do idoso
- F3 – Registro de execução não salvo
- F4 – Falha no sistema de chat

## Médio Risco

- F2 – Vídeo corrompido

## Baixo Risco

- F5 – Falha no controle de acesso

---

# Controle de Risco

## TF1 – Validação de exercício por perfil clínico

### Modo de falha controlado

F1 – Exercício incompatível com condição do idoso

### Descrição sucinta do teste

Verificar se o sistema impede o cadastro ou atribuição de exercícios incompatíveis com a idade, limitação física ou condição clínica do paciente.

---

## TF2 – Teste de integridade de vídeo

### Modo de falha controlado

F2 – Vídeo corrompido ou indisponível

### Descrição sucinta do teste

Validar se o vídeo enviado pelo profissional pode ser reproduzido corretamente após o upload e permanece acessível ao paciente.

---

## TF3 – Teste de persistência de execução

### Modo de falha controlado

F3 – Registro de execução não salvo

### Descrição sucinta do teste

Confirmar se o sistema salva corretamente a confirmação de realização do exercício e o tempo registrado pelo paciente.

---

## TF4 – Teste de entrega de mensagens

### Modo de falha controlado

F4 – Falha no sistema de chat

### Descrição sucinta do teste

Garantir que mensagens trocadas entre profissional e paciente sejam entregues corretamente e fiquem registradas no histórico.

---

## TF5 – Teste de controle de acesso

### Modo de falha controlado

F5 – Falha no controle de acesso

### Descrição sucinta do teste

Verificar se apenas profissionais autenticados conseguem cadastrar, editar ou excluir exercícios e conteúdos do sistema.