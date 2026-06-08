Este plano de qualidade define os critérios utilizados para avaliar a qualidade do sistema de acompanhamento de atividades físicas para idosos. O documento tem como base a norma ISO/IEC 25010 e estabelece metas, métricas e métodos de validação para garantir que o sistema atenda aos requisitos de segurança, usabilidade, confiabilidade e desempenho.

---

# 1. Adequação Funcional

Avalia se as funcionalidades implementadas atendem às necessidades dos usuários.

## a) Adequação

### Meta de qualidade
Pelo menos 85% dos usuários devem considerar que o sistema atende às suas necessidades.

### Como confirmar que a meta foi atingida
Aplicação de questionários de satisfação.

### Métrica utilizada
Taxa de adequação = (Usuários satisfeitos / Usuários avaliados) × 100

## b) Completude

### Meta de qualidade 
100% das funcionalidades essenciais definidas nos requisitos devem ser implementadas.

### Como confirmar que a meta foi atingida
Comparação entre requisitos e funcionalidades desenvolvidas.

### Métrica utilizada
Completude = (Funcionalidades implementadas / Funcionalidades especificadas) × 100

## c) Correção

### Meta de qualidade
95% das funcionalidades devem executar sem erros.

### Como confirmar que a meta foi atingida
Execução de testes funcionais.

### Métrica utilizada
Taxa de correção = (Execuções sem falha / Total de execuções) × 100

---

# 2. Confiabilidade

Avalia a capacidade do sistema de operar corretamente durante sua utilização.

## a) Ocorrência de Falhas

### Meta de qualidade
Taxa de falhas inferior a 5%.

### Como confirmar que a meta foi atingida
Testes repetitivos das funcionalidades principais.

### Métrica utilizada
Taxa de falhas = Número de falhas / Número de execuções

## b) Disponibilidade

### Meta de qualidade
Disponibilidade mínima de 99%.

### Como confirmar que a meta foi atingida
Monitoramento do tempo em que o sistema permanece disponível.

### Métrica utilizada
Disponibilidade = (Tempo operacional / Tempo total observado) × 100

## c) Recuperabilidade

### Meta de qualidade
Recuperação em até 5 minutos após falhas.

### Como confirmar que a meta foi atingida
Simulação de falhas controladas.

### Métrica utilizada
Tempo médio de recuperação.

---

# 3. Segurança da Informação

Avalia a proteção dos dados pessoais dos usuários.

## a) Confidencialidade

### Meta de qualidade
Somente usuários autenticados podem acessar dados pessoais.

### Como confirmar que a meta foi atingida
Testes de controle de acesso.

### Métrica utilizada
Número de acessos indevidos.


## b) Integridade

### Meta de qualidade
Os dados dos usuários não devem sofrer alterações indevidas.

### Como confirmar que a meta foi atingida
Testes de validação e consistência.

### Métrica utilizada
Número de inconsistências encontradas.


## c) Autenticidade

### Meta de qualidade
100% das funcionalidades protegidas devem exigir autenticação.

### Como confirmar que a meta foi atingida
Testes de login e autorização.

### Métrica utilizada
Taxa de autenticação válida.

---

# 4. Usabilidade

Avalia a facilidade de uso para o público idoso.

## a) Facilidade de Aprendizagem

### Meta de qualidade
80% dos usuários devem conseguir utilizar as funcionalidades básicas sem auxílio.

### Como confirmar que a meta foi atingida
Testes de usabilidade.

### Métrica utilizada
Taxa de sucesso nas tarefas.

## b) Acessibilidade

### Meta de qualidade
Interfaces com textos legíveis, botões adequados e navegação simplificada.

### Como confirmar que a meta foi atingida
Avaliação com usuários idosos.

### Métrica utilizada
Percentual de conformidade com os requisitos de acessibilidade.

---

# 5. Desempenho e Eficiência

Avalia o tempo de resposta e o uso dos recursos do sistema.

## a) Tempo de Resposta

### Meta de qualidade
As operações principais devem responder em até 2 segundos.

### Como confirmar que a meta foi atingida
Testes de desempenho.

### Métrica utilizada
Tempo médio de resposta.

## b) Utilização de Recursos

### Meta de qualidade
Consumo de recursos compatível com dispositivos móveis.

### Como confirmar que a meta foi atingida
Monitoramento de CPU e memória.

### Métrica utilizada
Percentual médio de utilização dos recursos.

---

# 6. Manutenibilidade

Avalia a facilidade de manutenção e evolução do sistema.

## a) Modularização

### Meta de qualidade
Código organizado em módulos independentes.

### Como confirmar que a meta foi atingida
Revisão de arquitetura e código.

### Métrica utilizada
Índice de duplicação inferior a 5%.

## b) Testabilidade

### Meta de qualidade
Cobertura mínima de 80% dos testes automatizados.

### Como confirmar que a meta foi atingida
Execução da suíte de testes.

### Métrica utilizada
Cobertura de código.

---

# 7. Segurança das Pessoas

Avalia os riscos relacionados à saúde dos usuários.

## a) Prevenção de Riscos

### Meta de qualidade
O sistema não deve recomendar exercícios incompatíveis com as limitações informadas pelo usuário.

### Como confirmar que a meta foi atingida
Testes de validação das regras de negócio RN03.

### Métrica utilizada
Número de recomendações inadequadas.


## b) Aviso de Responsabilidade

### Meta de qualidade
100% dos treinos devem exibir o aviso de que o aplicativo não substitui orientação médica ou fisioterapêutica.

### Como confirmar que a meta foi atingida
Testes de interface.

### Métrica utilizada
Percentual de telas de treino contendo o aviso.

---

# 8. Portabilidade

Avalia a capacidade do sistema funcionar em diferentes dispositivos.

## a) Adaptabilidade

### Meta de qualidade
O sistema deve funcionar corretamente em smartphones Android e iOS.

### Como confirmar
Testes em diferentes dispositivos.

### Métrica utilizada
Taxa de conformidade multiplataforma.


## b) Escalabilidade

### Meta de qualidade
O sistema deve suportar crescimento da quantidade de usuários sem degradação significativa.

### Como confirmar que a meta foi atingida
Testes de carga.

### Métrica utilizada
Quantidade máxima de usuários simultâneos suportados.