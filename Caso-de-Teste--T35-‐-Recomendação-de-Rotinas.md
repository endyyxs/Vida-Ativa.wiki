# T35 - Recomendação Inteligente de Rotinas

## Objetivo

O requisito T35 tem como objetivo recomendar apenas rotinas compatíveis com o perfil clínico e as limitações físicas cadastradas para cada usuário, evitando indicar exercícios que possam representar riscos à saúde.

---

# Implementação

A funcionalidade foi implementada no método **buscarRecomendadas()** do **RotinaController**.

---

## Validação do usuário

```javascript
if (!usuarioId) {
    return res.status(400).json({
        error: "O ID do usuário é obrigatório."
    });
}
```

O sistema verifica se o identificador do usuário foi informado antes de iniciar a busca.

---

## Consulta do perfil clínico

```javascript
const resUsuario = await db.query(
'SELECT perfil_clinico, limitacoes_fisicas FROM usuarios WHERE id = $1',
[usuarioId]
);
```

O perfil clínico e as limitações físicas cadastradas são recuperados diretamente do banco de dados.

---

## Busca das rotinas

```javascript
WHERE r.perfil_alvo = $1
```

A consulta retorna apenas rotinas destinadas ao perfil clínico do usuário.

---

## Filtro de segurança

```javascript
const rotinasSeguras = rotinasDoPerfil.filter(rotina => {

    const todasContraindicacoes =
        rotina.contraindicacoes_exercicios.join(',');

    const possuiRisco = limitacoes.some(lim =>
        todasContraindicacoes.includes(lim));

    return !possuiRisco;
});
```

Esse trecho remove da lista todas as rotinas que contenham exercícios contraindicados para as limitações físicas cadastradas pelo usuário.

---

# Casos de Teste

## Caso de Teste 1 – Usuário sem limitações

### Dados

Perfil Clínico

```
SEDENTARIO
```

Limitações

```
Nenhuma
```

### Resultado Esperado

Todas as rotinas compatíveis com o perfil devem ser retornadas.

### Resultado Obtido

✔ Rotinas retornadas corretamente.

---

## Evidência

> Inserir print do retorno da consulta.

**Imagem:**

---

## Caso de Teste 2 – Usuário com limitações físicas

### Dados

Limitação cadastrada

```
JOELHO
```

Exercício contraindicado

```
JOELHO
```

### Resultado Esperado

A rotina contendo exercícios incompatíveis não deve ser recomendada.

### Resultado Obtido

✔ Rotina filtrada corretamente.

---

## Evidência

> Inserir print demonstrando a rotina sendo removida da lista.

**Imagem:**

---

## Caso de Teste 3 – Usuário inexistente

### Requisição

```
GET /rotinas/recomendadas?usuarioId=9999
```

### Resultado Esperado

```
HTTP 404
Usuário não encontrado.
```

### Resultado Obtido

✔ O sistema retornou a mensagem de erro corretamente.

---

## Evidência

> Inserir print do retorno da API.

**Imagem:**

---

# Conclusão

Os testes comprovaram que o mecanismo de recomendação respeita o perfil clínico e as limitações físicas cadastradas, retornando apenas rotinas seguras para cada usuário.