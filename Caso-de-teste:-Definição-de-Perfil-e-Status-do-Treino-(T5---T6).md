# Especificação e Relatório de Testes: Definição de Perfil e Status do Treino (T5 / T6)

**Responsável:** Enã Araújo  
**Foco:** RN-A02 e RN05 – Validação de Obrigatoriedade: Partições de dados estritas para classificação de Rotinas e Histórico de Treinos.

---

## 1. Modelagem de Teste de API - Partição de Equivalência (PE)

Endpoints: `POST /API/rotinas` e `POST /API/usuarios/:id/historico`

### Partições e Fronteiras de Limite
A regra de negócio exige que atributos fundamentais de classificação do sistema não sejam nulos ou vazios. O Perfil Alvo da rotina e o Status de Conclusão do treino devem estar estritamente contidos em partições válidas pré-determinadas.

| ID Borda | Tipo de Partição | Valor Avaliado | Resultado Esperado |
| :---: | :--- | :---: | :--- |
| **PE-01** | Partição Válida (Perfil) | `"ATIVO_LEVE"` | Válido (Sucesso na persistência - *Ref. T5*) |
| **PE-02** | Partição Inválida (Perfil) | `""` (Vazio) | Inválido (Erro de obrigatoriedade - *Ref. T5*) |
| **PE-03** | Partição Válida (Status) | `"CONCLUIDO"` | Válido (Sucesso na persistência - *Ref. T6*) |
| **PE-04** | Partição Inválida (Status) | `""` (Vazio) | Inválido (Erro de obrigatoriedade - *Ref. T6*) |

### Casos de Teste API

#### CT01 - Validação de Perfil de Rotina Existente (Sucesso - T5)
```json
{
  "nome": "Treino de Adaptação",
  "duracao_total": 20,
  "perfil_alvo": "ATIVO_LEVE",
  "exerciciosIds": ["d05c7856-edeb-4c0a-be7c-e6eb96c28ce8"]
}