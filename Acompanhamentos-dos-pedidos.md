## Vídeo Explicativo

[CLIQUE AQUI_](https://youtu.be/HzFrIoG797E)

---

## Pull Request da Entrega

**PR de avaliação:** [#9 – Acompanhamentos dos pedidos (relação NxN com Ajax)](https://github.com/mfnzr/projeto-backend/pull/9) (`feature/acompanhamentos-pedido` → `feature/galeria-imagens`)

---

## Descrição Geral

Na loja, quem encomenda um frango ou uma costela quase sempre leva junto um **acompanhamento**: maionese, farofa, vinagrete, arroz. Agora, na tela de cada pedido, o atendente adiciona e remove os acompanhamentos, e a lista de pedidos mostra o que vai em cada um.

Assim, na hora da retirada, a equipe já sabe o que precisa separar além das carnes. Os acompanhamentos são cadastrados uma vez pelo administrador e reaproveitados em todos os pedidos.

A funcionalidade usa a relação **NxN** entre `orders` e `side_dishes`: um pedido pode ter vários acompanhamentos e um acompanhamento pode estar em vários pedidos. A ligação fica na tabela `order_side_dishes`.

Adicionar e remover são feitos com **Ajax**: o navegador manda a requisição em segundo plano, o servidor responde em **JSON** e a lista é atualizada sem recarregar a página.

---

## O que foi entregue

| Requisito | Como foi atendido |
| --------- | ----------------- |
| **Registro da relação** | Na tela do pedido, o atendente escolhe o acompanhamento e clica em **Adicionar**. O registro vai para `order_side_dishes`. |
| **Remoção da relação** | Cada acompanhamento do pedido tem um botão **Remover**, que apaga só a ligação. O pedido e o acompanhamento continuam existindo. |
| **Visualização da relação** | Lista de acompanhamentos na tela do pedido (`/orders/{id}`) e a coluna **Acompanhamentos** na lista de pedidos (`/orders`). |
| **Remoção de registro com dependências** | O acompanhamento que está em algum pedido não pode ser excluído: o controller avisa ("Não é possível excluir um acompanhamento que está em pedidos") e o banco também barra, pela chave estrangeira. |
| **Ajax** | Adicionar e remover usam `fetch` com `async/await`, e o servidor responde JSON. Dá para ver as requisições na aba **Network** do DevTools. |
| **Sem repetição** | O mesmo acompanhamento não entra duas vezes no mesmo pedido: o model valida e o banco tem um índice `UNIQUE`. |
| **Pedido fechado** | Só dá para mudar os acompanhamentos de pedidos **encomendados**. Pedidos retirados ou cancelados não mudam. |
| **Testes automatizados** | Unitários (models e relações), de integração (controller e acesso) e de aceitação (Ajax pelo navegador). |

---

## Controle de Acesso

| Ação | Rota | Visitante | Atendente | Administrador |
| ---- | ---- | :-------: | :-------: | :-----------: |
| Ver os acompanhamentos do pedido | `GET /orders/{id}` | ➡️ login | ✅ | ✅ |
| Adicionar acompanhamento | `POST /orders/{order_id}/side-dishes` | ➡️ login | ✅ | ✅ |
| Remover acompanhamento | `DELETE /orders/{order_id}/side-dishes/{side_dish_id}` | ➡️ login | ✅ | ✅ |
| Excluir um acompanhamento do cadastro | `DELETE /admin/side-dishes/{id}` | ➡️ login | ➡️ área do usuário | ✅ (se não estiver em pedidos) |

As rotas novas ficam no grupo `auth` de `config/routes.php`, junto com as rotas de pedidos, porque o atendente é quem registra os pedidos no balcão.

---

## Conceitos

### Relação NxN (muitos para muitos)

Acontece quando um registro de uma tabela pode se ligar a vários registros de outra, e vice-versa. Um pedido tem vários acompanhamentos e a farofa aparece em vários pedidos. No modelo relacional, essa relação não cabe em uma coluna de nenhuma das duas tabelas. Por isso se cria uma **tabela associativa** (ou tabela pivô), com uma chave estrangeira para cada lado. Aqui, essa tabela é a `order_side_dishes`.

> **Referência:** ELMASRI, R.; NAVATHE, S. B. *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson, 2018. Capítulo 3 (cardinalidade M:N dos relacionamentos) e Capítulo 9 (mapeamento de relacionamentos binários M:N para uma nova relação).

### Índice `UNIQUE`: nossa aplicação usa? Por quê?

Um índice único faz o banco recusar dois registros com o mesmo valor nas colunas indexadas. **Sim, a aplicação usa**, no par `(order_id, side_dish_id)` da tabela `order_side_dishes`:

```sql
UNIQUE KEY uq_order_side_dishes_order_id_side_dish_id (order_id, side_dish_id)
```

O motivo é que não faz sentido a mesma farofa aparecer duas vezes no mesmo pedido. O model já confere isso antes de salvar, mas o índice garante a regra também no banco, mesmo que alguém insira direto pelo SQL ou que duas requisições cheguem ao mesmo tempo. O mesmo índice também deixa mais rápida a busca pelos acompanhamentos de um pedido.

> **Referência:** ELMASRI, R.; NAVATHE, S. B. *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson, 2018. Capítulo 6 (restrições de chave com `UNIQUE` em SQL) e Capítulo 17 (estruturas de indexação).

### Ajax

Ajax (*Asynchronous JavaScript and XML*) é a técnica de usar JavaScript para fazer requisições HTTP **sem recarregar a página**. O script envia a requisição, recebe a resposta (hoje quase sempre em JSON, apesar do "XML" no nome) e altera só a parte da página que mudou. No projeto, o arquivo `public/assets/js/order_side_dishes.js` faz isso com a função `fetch`.

> **Referência:** FLANAGAN, D. *JavaScript: O Guia Definitivo*. 6. ed. Porto Alegre: Bookman, 2013. Capítulo 18 (HTTP com scripts).

### Requisição síncrona e assíncrona

| | Síncrona | Assíncrona |
| - | -------- | ---------- |
| Execução | O código **para e espera** a resposta antes de seguir. | O código **segue rodando**, e a resposta é tratada quando chegar. |
| Página | Fica travada (não rola e não responde a cliques) enquanto espera. | Continua usável durante a requisição. |
| Exemplo | Envio de formulário comum: o navegador espera e carrega uma página nova. | O `fetch` do botão **Adicionar**: a página fica onde está e só a lista muda. |

> **Referência:** FLANAGAN, D. *JavaScript: O Guia Definitivo*. 6. ed. Porto Alegre: Bookman, 2013. Capítulo 18, seção 18.1 (requisições síncronas e assíncronas com `XMLHttpRequest`).

### JSON

JSON (*JavaScript Object Notation*) é um formato de texto para trocar dados, baseado na escrita de objetos do JavaScript. Ele tem **objetos** (`{ "chave": valor }`), **arrays** (`[ ... ]`) e valores do tipo texto (entre aspas duplas), número, `true`/`false` e `null`. No PHP, `json_encode` transforma um array em JSON; no JavaScript, `response.json()` transforma o texto em objeto.

Resposta do servidor ao adicionar a farofa:

```json
{
    "side_dish": {
        "id": 2,
        "name": "Farofa",
        "price": "R$ 8,00"
    }
}
```

> **Referência:** FLANAGAN, D. *JavaScript: O Guia Definitivo*. 6. ed. Porto Alegre: Bookman, 2013. Capítulo 6, seção 6.9 (serialização de objetos com JSON).

### Estados da requisição (`readyState`)

No objeto `XMLHttpRequest`, que é a forma clássica de fazer Ajax, a propriedade `readyState` diz em que etapa a requisição está:

| Valor | Constante | Significado |
| :---: | --------- | ----------- |
| 0 | `UNSENT` | O objeto foi criado, mas o `open()` ainda não foi chamado. |
| 1 | `OPENED` | O `open()` foi chamado e a requisição está configurada. |
| 2 | `HEADERS_RECEIVED` | O `send()` foi chamado e os cabeçalhos da resposta chegaram. |
| 3 | `LOADING` | O corpo da resposta está sendo recebido. |
| 4 | `DONE` | A requisição terminou (com sucesso ou com erro). |

O `fetch`, usado no projeto, não expõe o `readyState`. Ele devolve uma *promise*: o `await fetch(...)` termina quando os cabeçalhos chegam (equivalente ao estado 2), e o `await response.json()` termina quando o corpo foi todo lido (equivalente ao estado 4).

> **Referência:** FLANAGAN, D. *JavaScript: O Guia Definitivo*. 6. ed. Porto Alegre: Bookman, 2013. Capítulo 18, seção 18.1.2 (recuperando a resposta e os valores de `readyState`).

### Async, Promise e Await

- **Promise:** objeto que representa um resultado que **ainda vai chegar**. Ela começa *pendente* e termina *resolvida* (deu certo) ou *rejeitada* (deu erro). O `fetch` devolve uma promise.
- **`async`:** colocado antes de uma função, faz ela sempre devolver uma promise e permite usar `await` dentro dela.
- **`await`:** pausa **só aquela função** até a promise terminar e entrega o resultado. O resto da página continua funcionando.

```js
async function sendRequest(url, formData) {
  const response = await fetch(url, { method: "POST", headers: { Accept: "application/json" }, body: formData });
  const data = await response.json();
  ...
}
```

> **Referência:** FLANAGAN, D. *JavaScript: The Definitive Guide*. 7. ed. Sebastopol: O'Reilly, 2020. Capítulo 13 (JavaScript assíncrono: seções 13.2 *Promises* e 13.3 *async e await*).

---

## Banco de Dados

```sql
CREATE TABLE order_side_dishes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    side_dish_id INT NOT NULL,
    UNIQUE KEY uq_order_side_dishes_order_id_side_dish_id (order_id, side_dish_id),
    CONSTRAINT fk_order_side_dishes_order_id
        FOREIGN KEY (order_id) REFERENCES orders (id) ON DELETE CASCADE,
    CONSTRAINT fk_order_side_dishes_side_dish_id
        FOREIGN KEY (side_dish_id) REFERENCES side_dishes (id)
) ENGINE=InnoDB;
```

```
orders (1) ──< order_side_dishes >── (1) side_dishes
```

| Coluna | O que guarda |
| ------ | ------------ |
| `id` | Identificador da ligação. O `Model` do framework apaga registros pelo `id`. |
| `order_id` | O pedido (FK para `orders`). |
| `side_dish_id` | O acompanhamento (FK para `side_dishes`). |

As duas chaves estrangeiras têm comportamentos diferentes de propósito:

| FK | Ao excluir o pai | Por quê |
| -- | ---------------- | ------- |
| `order_id` | `ON DELETE CASCADE`: as ligações saem junto com o pedido. | Sem o pedido, a ligação não tem mais sentido. |
| `side_dish_id` | `RESTRICT` (padrão): o banco **impede** a exclusão do acompanhamento. | Apagar a farofa do cadastro mudaria pedidos que já foram feitos. |

---

## Como Funciona

### Arquivos envolvidos

| Arquivo | Papel |
| ------- | ----- |
| `app/Models/OrderSideDish.php` | Model da ligação: valida se o pedido e o acompanhamento existem e se o par não está repetido; `order()` e `sideDish()` (`belongsTo`). |
| `app/Models/Order.php` | Ganhou `sideDishes()` (`belongsToMany`) e `sideDishNames()`, usado na lista de pedidos. |
| `app/Models/SideDish.php` | Ganhou `orders()` (`belongsToMany`) e `hasOrders()`. |
| `app/Controllers/OrderSideDishesController.php` | Ações `create` e `destroy`, que respondem JSON. |
| `app/views/order_side_dishes/*.json.php` | Montam o JSON de resposta (`create`, `destroy` e `error`). |
| `app/Controllers/OrdersController.php` | O `show` passa os acompanhamentos do pedido e a lista para o select. |
| `app/Controllers/SideDishesController.php` | O `destroy` recusa a exclusão de acompanhamento que está em pedidos. |
| `app/views/orders/show.phtml` | Lista, select e botões **Adicionar** e **Remover**. |
| `app/views/orders/index.phtml` | Coluna **Acompanhamentos**. |
| `public/assets/js/order_side_dishes.js` | O Ajax: `fetch` + `async/await` e a atualização da lista. |

### Relação do framework: `BelongsToMany`

`core/Database/ActiveRecord/BelongsToMany.php` recebe o model de origem, a classe relacionada, a tabela pivô e as duas chaves estrangeiras:

```php
// Order.php
public function sideDishes(): BelongsToMany
{
    return $this->belongsToMany(SideDish::class, 'order_side_dishes', 'order_id', 'side_dish_id');
}

// SideDish.php (o caminho inverso)
public function orders(): BelongsToMany
{
    return $this->belongsToMany(Order::class, 'order_side_dishes', 'side_dish_id', 'order_id');
}
```

- **`get()`** monta um `SELECT` juntando as três tabelas (`orders`, `side_dishes` e `order_side_dishes`). Ele filtra pelo `id` do pedido e devolve uma lista de objetos `SideDish`.
- **`count()`** faz a mesma junção, mas devolve só a quantidade.
- Ao acessar `$order->sideDishes`, o `__get` do `Model` vê que o método `sideDishes()` devolve um `BelongsToMany` e chama o `get()` automaticamente.

O `BelongsToMany` só **lê** a relação. Para gravar e apagar a ligação foi criado o model `OrderSideDish`, que trata a tabela pivô como um model comum (`save()` e `destroy()`).

### 1. Registro da relação

1. O atendente escolhe o acompanhamento no select e clica em **Adicionar**.
2. O `order_side_dishes.js` monta um `FormData` com `side_dish_id` e faz `fetch` `POST` para `/orders/{order_id}/side-dishes`, com o cabeçalho `Accept: application/json`.
3. O `OrderSideDishesController::create` busca o pedido. Se ele não existir (404) ou não estiver encomendado (422), responde um JSON com `error`.
4. Cria o `OrderSideDish` e chama `save()`, que valida o pedido, o acompanhamento e a repetição. Se falhar, responde 422 com a mensagem.
5. Se der certo, responde o JSON com `id`, `name` e `price` do acompanhamento.
6. O JavaScript cria o `<li>` com o nome, o preço e o botão **Remover**, e o coloca na lista.

### 2. Visualização da relação

1. O `OrdersController::show` faz `$orderSideDishes = $order->sideDishes` (`BelongsToMany::get()`).
2. A view percorre a lista e mostra `nome - R$ preço`. Se a lista estiver vazia, aparece "Nenhum acompanhamento.".
3. Na lista de pedidos, a coluna **Acompanhamentos** usa `$order->sideDishNames()`, que junta os nomes com vírgula.

### 3. Remoção da relação

1. O botão **Remover** de cada item guarda a URL em `data-url`.
2. O JavaScript faz `fetch` `POST` com `_method=DELETE` para `/orders/{order_id}/side-dishes/{side_dish_id}`. O framework lê o `_method` e trata a requisição como `DELETE`.
3. O `OrderSideDishesController::destroy` busca a ligação por `order_id` **e** `side_dish_id`. Se não achar, responde 404.
4. Apaga **só a ligação** (`$orderSideDish->destroy()`) e responde `{ "side_dish_id": 2 }`.
5. O JavaScript remove o `<li>`. Se a lista ficou vazia, mostra de novo "Nenhum acompanhamento.".

**Registros com dependências:** ao tentar excluir do cadastro um acompanhamento que está em pedidos, o `SideDishesController::destroy` confere `$sideDish->hasOrders()` e mostra "Não é possível excluir um acompanhamento que está em pedidos". Se alguém tentar direto no banco, o MySQL recusa com o erro 1451 (FK com `RESTRICT`).

### 4. Funcionalidade em Ajax

O `public/assets/js/order_side_dishes.js` é carregado só na tela do pedido. A função `sendRequest` concentra a parte do Ajax:

```js
async function sendRequest(url, formData) {
  const response = await fetch(url, {
    method: "POST",
    headers: { Accept: "application/json" },
    body: formData,
  });

  const data = await response.json();

  if (!response.ok) {
    message.textContent = data.error;
    return null;
  }

  message.textContent = "";
  return data;
}
```

- `response.ok` é verdadeiro para os códigos 200 a 299. Nos erros (404 e 422), a mensagem do JSON aparece embaixo do select.
- No PHP, o JSON é montado pelo `renderJson` do framework, que lê a view `.json.php`, define `Content-Type: application/json` e faz `json_encode`.

**No DevTools:** abra a aba **Network**, filtre por **Fetch/XHR** e clique em **Adicionar**. Aparece o `POST side-dishes` com o status, o *payload* (`side_dish_id`) e a resposta em JSON.

---

## Decisões de Implementação

- **Model para a tabela pivô:** o `BelongsToMany` do framework só lê. O `OrderSideDish` grava e apaga a ligação com o mesmo `save()`, `destroy()` e `validates()` dos outros models.
- **Validação em duas camadas:** o model confere pedido, acompanhamento e repetição para dar uma mensagem clara, e o banco garante as mesmas regras com FK e `UNIQUE`.
- **CASCADE em um lado e RESTRICT no outro:** excluir um pedido limpa as ligações; excluir um acompanhamento que está em uso é proibido.
- **Rotas de atendente:** os acompanhamentos fazem parte do pedido, então ficam com as rotas de pedidos, no grupo `auth`, e não na área admin.
- **Sem service:** não há arquivo nem regra fora do model, então não foi criado service. Foi usado só model, controller e view, como nas outras entregas.
- **JavaScript separado:** o Ajax fica em um arquivo próprio, carregado só na tela do pedido, sem bibliotecas externas.

---

## Como Testar

```
./run db:reset
./run db:populate
```

O populate já cria os 3 pedidos de exemplo com um acompanhamento cada.

1. Entre como atendente (`fulano@example.com` / `123456`) e abra **Pedidos**. A coluna **Acompanhamentos** mostra o que vai em cada pedido.
2. Abra um pedido (ícone de olho), abra o DevTools na aba **Network** e adicione um acompanhamento. A lista muda sem recarregar a página, e a requisição aparece no DevTools.
3. Tente adicionar o mesmo acompanhamento de novo e veja a mensagem de erro.
4. Remova um acompanhamento.
5. Entre como administrador (`admin@example.com` / `123456`), vá em **Gerenciar acompanhamentos** e tente excluir um acompanhamento que está em algum pedido.

No banco (`./run db:console`):

```sql
SELECT * FROM order_side_dishes;

-- o segundo INSERT igual é recusado pelo índice UNIQUE (erro 1062)
INSERT INTO order_side_dishes (order_id, side_dish_id) VALUES (2, 4);
INSERT INTO order_side_dishes (order_id, side_dish_id) VALUES (2, 4);

-- pedido inexistente: recusado pela FK (erro 1452)
INSERT INTO order_side_dishes (order_id, side_dish_id) VALUES (999, 1);

-- acompanhamento em uso (a Farofa está no pedido 2): recusado pela FK (erro 1451)
DELETE FROM side_dishes WHERE id = 2;
```

### Testes automatizados

```
./run test          # PHPUnit
./run test:browser  # Codeception
```

| Tipo | Arquivo | O que verifica |
| ---- | ------- | -------------- |
| Unitário (models) | `tests/Unit/Models/OrderSideDishes/OrderSideDishTest.php` | Validações, repetição (no model e no `UNIQUE`), FK recusando pedido inexistente, `belongsToMany` nos dois sentidos, `count()`, `belongsTo`, `sideDishNames()`, `hasOrders()`, cascata ao excluir o pedido e `RESTRICT` ao excluir o acompanhamento. |
| Integração (controller) | `tests/Integration/Controllers/OrderSideDishesControllerTest.php` | JSON de sucesso e de erro no `create` e no `destroy`, pedido inexistente, pedido retirado, acompanhamentos na tela e na lista de pedidos e exclusão bloqueada no cadastro. |
| Integração (acesso) | `tests/Integration/Access/AuthenticatedAccessTest.php` | Visitante não autenticado não consegue adicionar nem remover acompanhamentos (vai para `/login`). |
| Aceitação | `tests/Acceptance/Orders/OrderSideDishesCest.php` | Pelo navegador: adicionar e remover com Ajax (confere que a página **não recarregou**), ver a relação no pedido e na lista, repetido recusado e exclusão de acompanhamento em uso bloqueada. |

Nos testes de aceitação, antes do clique é guardada uma marca na página (`window.semRecarregar = true`). Depois do clique, o teste confere que a marca continua lá, o que prova que a lista mudou por Ajax e não por um recarregamento.

---

# Uso de Inteligência Artificial (Entrega 4.4)

| Ferramenta | Finalidade | Resultado Obtido |
| ---------- | ---------- | ---------------- |
| **Claude Code (Anthropic)** | Copiloto: responder dúvidas sobre o framework (`BelongsToMany`, `renderJson`) e sobre Ajax, e revisar o código, os testes e a documentação. | Dúvidas esclarecidas; sugestões avaliadas pela equipe. |

**Exemplos de prompts utilizados:**

**Análise crítica:**
