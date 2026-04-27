Este plano define as metas para os **atributos específicos** de qualidade do sistema **Vida Ativa**, garantindo que as métricas sejam direcionadas a subcaracterísticas mensuráveis.

---

## 1. Metas para Atributos Específicos de Qualidade

### 1.1 Adequação Funcional
*Foco: O quanto as funções atendem às necessidades declaradas.*

* **Atributo: Completude Funcional**
    * **Justificativa:** Garantir que todas as tarefas essenciais para o acompanhamento do idoso estejam presentes.
    * **Meta:** 100% dos Requisitos Funcionais (RF01 a RF16) devem estar implementados e rastreáveis às HUs.
* **Atributo: Correção Funcional**
    * **Justificativa:** Os cálculos de tempo e perfis de atividade devem ser precisos para evitar prescrições erradas.
    * **Meta:** Margem de erro de 0% em cálculos de classificação de perfil e soma de tempo de treino.

### 1.2 Usabilidade
*Foco: Facilidade de aprendizado e operação, vital para o público idoso.*

* **Atributo: Operacionalidade (Facilidade de Uso)**
    * **Justificativa:** O idoso deve conseguir operar o app com o mínimo de esforço cognitivo.
    * **Meta:** 90% dos usuários idosos devem completar o fluxo "Iniciar Treino -> Concluir Treino" sem auxílio na segunda tentativa.
* **Atributo: Proteção contra Erros do Usuário**
    * **Justificativa:** Evitar que o idoso apague dados ou finalize treinos por acidente.
    * **Meta:** 100% das ações críticas (exclusão, encerramento de treino) devem possuir confirmação visual explícita.
* **Atributo: Estética da Interface de Usuário**
    * **Justificativa:** Legibilidade e contraste para usuários com acuidade visual reduzida.
    * **Meta:** 100% das telas devem seguir o contraste mínimo de 4.5:1 para textos (norma WCAG 2.1).

### 1.3 Confiabilidade
*Foco: Capacidade do sistema manter seu nível de desempenho.*

* **Atributo: Maturidade**
    * **Justificativa:** O sistema deve apresentar baixa frequência de falhas em uso contínuo.
    * **Meta:** Taxa de falhas (crashes) inferior a 1% durante as sessões de treino ativas.
* **Atributo: Disponibilidade**
    * **Justificativa:** O idoso deve ter acesso ao treino no momento em que decidir praticar.
    * **Meta:** Disponibilidade do serviço de 99.0% durante o período de testes.

### 1.4 Eficiência de Desempenho
*Foco: Relação entre o desempenho e a quantidade de recursos usados.*

* **Atributo: Comportamento em relação ao Tempo**
    * **Justificativa:** A lentidão pode causar frustração e abandono do tratamento.
    * **Meta:** Tempo de resposta para carregamento de vídeos instrutivos inferior a 2 segundos em conexões 4G/Wi-Fi estáveis.

---

## 2. Metodologia de Validação

### 2.1 Métricas e Medição
As subcaracterísticas serão validadas através de:
1.  **Métrica de Cobertura de Testes:** (Testes aprovados / Total de testes planejados) * 100.
2.  **Métrica de Eficácia na Tarefa:** (Tarefas concluídas com sucesso / Total de tentativas).
3.  **Análise de Logs:** Monitoramento de tempo de resposta e erros de servidor (HTTP 500).

### 2.2 Procedimentos
* **Inspeção de Interface:** Verificação de contraste e tamanho de fonte (Usabilidade).
* **Testes de Caixa-Preta:** Validação das entradas e saídas (Correção Funcional).
* **Simulação de Carga:** Testar o comportamento do player de vídeo sob diferentes condições (Desempenho).