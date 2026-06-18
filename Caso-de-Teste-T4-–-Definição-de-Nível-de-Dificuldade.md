# T4 - Cadastro e Gerenciamento de Exercícios

## Objetivo

O requisito T4 tem como objetivo permitir que o administrador realize o cadastro, consulta, edição e exclusão de exercícios físicos utilizados na composição das rotinas de treinamento da aplicação.

---

# Implementação

A funcionalidade foi implementada no **ExercicioController**, responsável pelas operações de CRUD dos exercícios.

## Cadastro de Exercícios

```javascript
async cadastrar(req, res) {
    const { nome, descricao, diculdade, contraindicacoes, video_url } = req.body;

    const novoExercicio = await Exercicio.criar({
        nome,
        descricao,
        dificuldade: diculdade || 'FACIL',
        contraindicacoes,
        video_url
    });

    return res.status(201).json({
        mensagem: "Exercício cadastrado com sucesso!",
        exercicio: novoExercicio
    });
}
```

O método recebe os dados enviados pelo frontend, cria um novo exercício no banco de dados e retorna uma mensagem de confirmação.

---

## Atualização de Exercícios

```javascript
const query = `
UPDATE exercicios
SET nome = $1,
    descricao = $2,
    dificuldade = $3,
    contraindicacoes = $4,
    video_url = $5
WHERE id = $6
RETURNING *
`;
```

Essa consulta atualiza todas as informações do exercício selecionado.

---

## Exclusão de Exercícios

Antes de excluir o exercício, o sistema remove os vínculos existentes na tabela intermediária para preservar a integridade referencial do banco de dados.

```javascript
await db.query(
    'DELETE FROM rotina_exercicios WHERE exercicio_id = $1',
    [id]
);
```

---

# Casos de Teste

## Caso de Teste 1 – Cadastro de Exercício

### Entrada

```json
{
  "nome": "Alongamento Cervical",
  "descricao": "Movimento lento do pescoço",
  "dificuldade": "FACIL",
  "contraindicacoes": "Nenhuma",
  "video_url": "https://youtube.com/video"
}
```

### Resultado Esperado

- HTTP 201
- Exercício cadastrado com sucesso.
- Registro salvo no banco.

### Resultado Obtido

✔ Exercício cadastrado corretamente.

---

## Evidência

> Inserir print do cadastro realizado.

**Imagem:**

---

## Caso de Teste 2 – Atualização

### Entrada

Alteração da dificuldade para:

```
MEDIA
```

### Resultado Esperado

Os dados devem ser atualizados no banco.

### Resultado Obtido

✔ Exercício atualizado corretamente.

---

## Evidência

> Inserir print da edição realizada.

**Imagem:**

---

## Caso de Teste 3 – Exclusão

### Requisição

```
DELETE /exercicios/{id}
```

### Resultado Esperado

- Exercício removido.
- Relações removidas da tabela intermediária.
- HTTP 200.

### Resultado Obtido

✔ Exclusão realizada com sucesso.

---

## Evidência

> Inserir print da exclusão.

**Imagem:**

---

# Conclusão

Todos os testes executados apresentaram o comportamento esperado, demonstrando o correto funcionamento das operações de cadastro, edição e exclusão dos exercícios.