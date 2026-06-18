Este plano de qualidade define os critérios utilizados para avaliar a qualidade do sistema de acompanhamento de atividades físicas para idosos. O documento tem como base a norma ISO/IEC 25010 e estabelece metas, métricas e métodos de validação para garantir que o sistema atenda aos requisitos de segurança, usabilidade, confiabilidade e desempenho.

---

# 1. Adequação Funcional

Avalia se as funcionalidades implementadas atendem às necessidades dos usuários.

## a) Adequação

### Meta de qualidade
Pelo menos 85% dos usuários devem conseguir realizar suas atividades dentro do sistema.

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
O sistema é considerado "Disponível" quando a API responde a requisições HTTP internas válidas com códigos de status na faixa `2xx` ou `3xx`, mantendo essa capacidade em 99.9% das verificações locais em simulação contínua.

### Como confirmar que a meta foi atingida
Monitoramento do tempo em que o sistema permanece disponível.

### Métrica utilizada
Disponibilidade = (Tempo operacional / Tempo total observado) × 100

## c) Recuperabilidade

### Meta de qualidade
Em caso de interrupção ou perda interna de conexão com a instância de banco de dados (Neon), o mecanismo de reconexão automática da aplicação (*retry logic*) deve restabelecer o estado operacional sem intervenção humana em até **30 segundos** (Ambiente de Teste: Localhost / Servidor de Homologação Dedicado).

### Como confirmar que a meta foi atingida
Simulação controlada de queda do serviço do banco de dados durante a execução de requisições de API simultâneas.

### Métrica utilizada
Tempo médio de recuperação.

---

# 3. Segurança da Informação

Avalia a proteção dos dados pessoais dos usuários.

## a) Confidencialidade

### Meta de qualidade
Zero (0) endpoints restritos de administração (`/API/admin/*`) ou dados de usuários devem expor payloads ou responder com `200 OK` quando requisitados sem um Bearer JWT token válido no Header.

### Como confirmar que a meta foi atingida
Execução de testes de injeção e requisições diretas não autenticadas via Postman/Insomnia.

### Métrica utilizada
Número de acessos indevidos.


## b) Integridade

### Meta de qualidade
Impedir 100% das tentativas de persistência de dados contendo payloads corrompidos, tipos inválidos ou strings vazias em colunas críticas (`NOT NULL`) no banco de dados.

### Como confirmar que a meta foi atingida
Execução de testes negativos de validação de esquema de banco de dados e testes de borda (BVA) na API.

### Métrica utilizada
Número de inconsistências encontradas.


## c) Autenticidade

### Meta de qualidade
Garantir que 100% dos tokens de autenticação gerados utilizem algoritmos de criptografia robustos e possuam tempo de expiração definido em conformidade com as políticas de sessão segura.

### Como confirmar que a meta foi atingida
Inspeção estrita do middleware de autenticação e validação do payload decodificado dos tokens JWT em ambiente de desenvolvimento.

### Métrica utilizada
Taxa de autenticação válida.

---

# 4. Usabilidade

Avalia a facilidade de uso para o público idoso.

## a) Facilidade de Aprendizagem

### Meta de qualidade
Pelo menos 80% dos idosos avaliados devem concluir o fluxo principal (Visualizar Treino do Dia) em menos de 3 minutos e sem errar elementos de clique em sua primeira tentativa.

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
O tempo de processamento interno da API para renderizar o payload de treinos não deve exceder **2 segundos** sob carga de até 50 requisições simultâneas. (Ambiente de Teste: Localhost / Conexão em Rede Cabeada Local para isolar latência externa).

### Como confirmar que a meta foi atingida
Execução de testes de carga simulando concorrência local por meio do Apache Benchmark (ab) ou k6.

### Métrica utilizada
Tempo médio de resposta.

## b) Utilização de Recursos

### Meta de qualidade
A execução do bundle do Front-end em execução contínua no navegador não deve apresentar vazamentos de memória (*Memory Leaks*), mantendo o consumo de Heap estável abaixo de **150MB** em repouso. (Ambiente de Teste: Google Chrome DevTools / Performance Monitor executado localmente).

### Como confirmar que a meta foi atingida
Análise do perfil de alocação de memória (*Memory Allocation Timeline*) via DevTools durante a navegação cíclica prolongada entre telas.

### Métrica utilizada
Percentual médio de utilização dos recursos.

---

# 6. Manutenibilidade

Avalia a facilidade de manutenção e evolução do sistema.

## a) Modularização

### Meta de qualidade
Manter o índice de acoplamento de código baixo, garantindo que o índice de duplicação de linhas de código estrutural seja estritamente inferior a 5%.

### Como confirmar que a meta foi atingida
Análise estática de código utilizando ferramentas de qualidade de software como SonarQube ou pacotes de linting equivalentes.

### Métrica utilizada
Índice de duplicação inferior a 5%.

## b) Testabilidade

### Meta de qualidade
Alcançar uma cobertura de testes de unidade (*Unit Tests*) mínima de 80% nos serviços responsáveis pelo cálculo de cargas e regras clínicas de treino.

### Como confirmar que a meta foi atingida
Geração de relatórios nativos de cobertura de código (*Code Coverage Report*) via Jest ou Vitest após a execução completa da suíte de testes.

### Métrica utilizada
Cobertura de código.

---

# 7. Segurança das Pessoas

Avalia os riscos relacionados à saúde dos usuários.

## a) Prevenção de Riscos

### Meta de qualidade
Zero (0) treinos recomendados pelo sistema podem conter exercícios sinalizados na lista de contraindicações ou limitações físicas cadastradas na ficha do usuário.

### Como confirmar que a meta foi atingida
**Recomendação de Teste (Ação de Controle):** Construir testes de integração automatizados baseados em tabelas de decisão. Forçar payloads com perfis de teste de idosos hipertensos ou com artrose grave e verificar se a API barra ou expurga os exercícios proibidos (como exercícios de alta intensidade ou impacto articular vertical).

### Métrica utilizada
Número de recomendações inadequadas.

## b) Aviso de Responsabilidade

### Meta de qualidade
100% dos treinos carregados na tela do usuário devem obrigatoriamente exibir o termo de aviso legal de acompanhamento profissional de forma visível e impeditiva de avanço sem leitura prévia no primeiro acesso.

### Como confirmar que a meta foi atingida
**Recomendação de Teste (Ação de Controle):** Executar testes automatizados de UI (Robot Framework) que validem a presença e visibilidade (`Element Should Be Visible`) do container com o texto do aviso legal em diferentes resoluções de tela de smartphones antes de permitir o clique no botão "Iniciar Treino".

### Métrica utilizada
Percentual de telas de treino contendo o aviso.

---

# 8. Portabilidade

Avalia a capacidade do sistema funcionar em diferentes dispositivos.

## a) Adaptabilidade

### Meta de qualidade
100% dos elementos interativos do aplicativo devem adaptar-se dinamicamente (Design Responsivo), apresentando ausência total de quebras de layout ou transbordo de componentes em telas com larguras que variam de 360px a 430px.

### Como confirmar
Testes de interface automatizados utilizando emuladores de dispositivos integrados à suíte de testes de interface.

### Métrica utilizada
Taxa de conformidade multiplataforma.


## b) Escalabilidade

### Meta de qualidade
A arquitetura do software de banco de dados e as consultas ORM (Prisma) devem processar requisições concorrentes locais mantendo o crescimento estável de consumo de tempo de execução linear e sem estourar o limite de conexões simultâneas do pool local.

### Como confirmar que a meta foi atingida
Testes de escalabilidade local aumentando incrementalmente os threads de conexão via ferramentas de simulação de carga.

### Métrica utilizada
Quantidade máxima de usuários simultâneos suportados.