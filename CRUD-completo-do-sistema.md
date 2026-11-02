## Vídeo Explicativo

[CLIQUE AQUI](https://youtu.be/9ECA-38VcpM)

---

## Pull Request da Entrega

**PR de avaliação:** [#6 – CRUD completo do sistema](https://github.com/mfnzr/projeto-backend/pull/6) (`feature/crud-completo` → `main`)

---

## O que foi entregue

| Requisito | Como foi atendido |
| --------- | ----------------- |
| **CRUD dos cadastros** | Usuários, acompanhamentos, clientes, produção do dia e compras: listar, visualizar, criar, editar e excluir. |
| **Pedidos (encomendas)** | Cadastro de pedidos por cliente com os produtos e quantidades, edição enquanto estiver encomendado, cancelamento e retirada. |
| **Vendas no balcão** | Registro da venda com os produtos do dia, a quantidade, o valor mostrado na balança e a forma de pagamento (dinheiro, Pix ou cartão). |
| **Retirada de pedido** | A retirada vira uma venda ligada ao pedido, com as quantidades do pedido; o atendente informa só o valor da balança. O pedido passa para "Retirado". |
| **Disponível do dia** | Para cada produto, o disponível é a produção do dia menos as unidades encomendadas e as vendidas no balcão. Pedidos cancelados devolvem as unidades. |
| **Relatório de margem** | Vendas x compras em um período, com margem total, por unidade e por kg. Restrito ao administrador. |
| **Paginação** | Todas as listagens são paginadas (10 por página), inclusive a de produtos. |
| **Validações** | Novas regras de e-mail, inteiro positivo, valor positivo e data, além das regras de negócio de cada recurso. |
| **Testes automatizados** | Testes unitários, de integração (controllers e acesso) e de aceitação para todos os recursos. |

---

## Controle de Acesso

| Recurso | Rota | Atendente | Administrador |
| ------- | ---- | :-------: | :-----------: |
| Clientes | `/customers` | ✅ | ✅ |
| Produção do dia | `/productions` | ✅ | ✅ |
| Compras | `/purchases` | ✅ | ✅ |
| Pedidos | `/orders` | ✅ | ✅ |
| Vendas | `/sales` | ✅ | ✅ |
| Produtos | `/admin/products` | ➡️ área do usuário | ✅ |
| Acompanhamentos | `/admin/side-dishes` | ➡️ área do usuário | ✅ |
| Usuários | `/admin/users` | ➡️ área do usuário | ✅ |
| Relatório de margem | `/admin/reports` | ➡️ área do usuário | ✅ |

O visitante não logado é redirecionado para o login em todas as rotas. O controle continua sendo feito pelos middlewares `auth` e `admin` da entrega anterior, aplicados aos grupos de rotas em `config/routes.php`.

---

## Como Funciona

### Rotas do CRUD

Todos os recursos seguem as mesmas 7 ações do CRUD de produtos:

| Ação | Método | Rota (exemplo com clientes) |
| ---- | ------ | --------------------------- |
| `index` | `GET` | `/customers` |
| `show` | `GET` | `/customers/{id}` |
| `new` | `GET` | `/customers/new` |
| `create` | `POST` | `/customers` |
| `edit` | `GET` | `/customers/{id}/edit` |
| `update` | `PUT` | `/customers/{id}` |
| `destroy` | `DELETE` | `/customers/{id}` |

Os pedidos têm também `PUT /orders/{id}/cancel`, que muda o status para cancelado.

### Regras de cada recurso

| Recurso | Model | Regras |
| ------- | ----- | ------ |
| Usuários | `User` | Nome, e-mail válido e único, perfil `admin` ou `attendant`; senha com confirmação no cadastro. O administrador não pode excluir o próprio usuário. |
| Acompanhamentos | `SideDish` | Nome obrigatório e único; preço maior que zero. |
| Clientes | `Customer` | Nome obrigatório; telefone com DDD (10 ou 11 números) e único. Cliente com pedidos não pode ser excluído. |
| Produção do dia | `Production` | Produto existente, data válida, quantidade inteira positiva e preço por kg positivo. Só uma produção por produto em cada data. |
| Compras | `Purchase` | Produto existente, data válida, quantidade inteira positiva e valor total positivo. O preço por kg é opcional; quando informado, o peso é calculado. |
| Pedidos | `Order` + `OrderItem` | Cliente existente e pelo menos um produto. Cada produto precisa ter produção hoje e a quantidade não pode passar do disponível. Só pedidos encomendados podem ser editados ou cancelados, e pedido retirado não pode ser excluído. |
| Vendas | `Sale` + `SaleItem` | Forma de pagamento válida e pelo menos um produto. Cada produto precisa ter produção na data da venda, quantidade inteira positiva e valor da balança positivo. Na venda de balcão, a quantidade não pode passar do disponível. |
| Produtos | `Product` | Agora não pode ser excluído se tiver produções, compras, pedidos ou vendas registrados. |

### Disponível do dia

O método `Production::available()` calcula quantas unidades ainda podem ser vendidas ou encomendadas:

```
disponível = quantidade produzida
           − unidades em pedidos não cancelados do dia
           − unidades vendidas no balcão no dia
```

As vendas de retirada não entram na conta, porque essas unidades já foram descontadas quando o pedido foi feito. Ao editar um pedido, as unidades que ele já tinha são somadas de volta ao disponível, para o pedido não bloquear a si mesmo.

### Venda e peso pela balança

Na loja, a balança mostra o **valor** a pagar, e não o peso. Por isso o atendente digita o valor, e o `Sale::save()` calcula o peso de cada item:

```
peso (kg) = valor da balança ÷ preço por kg da produção do dia
```

O peso fica salvo em `sale_items.weight` (com 3 casas decimais) e é usado no relatório de margem.

### Retirada do pedido

1. Na tela do pedido, o atendente clica em retirar e é levado para `GET /sales/new?order_id={id}`.
2. O formulário já vem com os produtos e quantidades do pedido, que não podem ser alterados.
3. O atendente informa o valor da balança de cada produto e a forma de pagamento.
4. Ao salvar, a venda é gravada com o `order_id` e o pedido passa para o status `picked_up` (Retirado).

### Relatório de margem

Em `GET /admin/reports?from=AAAA-MM-DD&to=AAAA-MM-DD` (o padrão é do dia 1º do mês até hoje):

- `SaleItem::totalsBetween()` soma quantidade, valor e peso das vendas do período;
- `Purchase::totalsBetween()` soma quantidade, valor e peso das compras do período;
- o `ReportsController` calcula a **margem total** (vendas − compras), a **margem por unidade** e a **margem por kg**. Na margem por kg, só entram as compras que têm preço por kg informado.

Datas inválidas ou data inicial depois da final voltam para o período padrão com uma mensagem de erro.

---

## Decisões de Implementação

- **Itens gravados junto com o pedido e a venda:** `Order` e `Sale` recebem os itens do formulário (`setQuantities` / `setItems`), validam tudo no `validates()` e, no `save()`, apagam os itens antigos e gravam os novos. Assim o controller continua simples e as regras ficam no model, como no CRUD de produtos.
- **Disponível calculado, não armazenado:** o disponível não é uma coluna no banco. Ele é calculado a partir da produção, dos pedidos e das vendas, então não tem como ficar desatualizado.
- **Cancelamento em vez de exclusão:** cancelar o pedido muda só o status, mantendo o histórico, e as unidades voltam para o disponível porque pedidos cancelados não entram na conta.
- **Exclusão protegida:** produtos com movimentações, clientes com pedidos e pedidos já retirados não podem ser excluídos, para não deixar vendas e relatórios sem referência.
- **Valores com a mesma data da produção:** a venda usa o preço por kg da produção do dia em que foi feita, então editar uma venda antiga não usa o preço de hoje.
- **Paginação do framework:** as listagens usam o `paginate()` do `Model`, com 10 registros por página.

---

## Como Testar

```
./run db:reset
./run db:populate
```

O populate cria, além dos usuários, produtos, acompanhamentos, clientes, produções do dia, compras, pedidos e vendas de exemplo.

| Perfil | E-mail | Senha |
| ------ | ------ | ----- |
| Administrador | admin@example.com | 123456 |
| Atendente | fulano@example.com | 123456 |

### Testes automatizados

```
./run test          # PHPUnit
./run test:browser  # Codeception
```

| Tipo | Arquivos | O que verifica |
| ---- | -------- | -------------- |
| Unitário | `tests/Unit/Models/*` | Validações e regras de cada model: disponível, uma produção por dia, peso pela balança, totais do relatório, exclusão protegida |
| Unitário | `tests/Unit/Lib/Validations/FieldValidationsTest.php` | Validações de e-mail, inteiro positivo, valor positivo e data |
| Integração | `tests/Integration/Controllers/*` | As ações de cada controller, inclusive com dados inválidos, cancelamento e retirada de pedido |
| Integração | `tests/Integration/Access/*` | Acesso de visitante, atendente e administrador em cada rota |
| Aceitação | `tests/Acceptance/*` | Fluxos completos pela interface: cadastros, pedido, venda no balcão, retirada, relatório e bloqueio do atendente na área administrativa |

---

# Uso de Inteligência Artificial (CRUD completo)

| Ferramenta | Finalidade | Resultado Obtido |
| ---------- | ---------- | ---------------- |
| **Claude Code (Anthropic)** | Copiloto no desenvolvimento do backend: explicar o framework, indicar o que precisava ser feito e revisar os controllers, models e rotas escritos pela equipe. | _A preencher pela equipe._ |
| **Claude Code (Anthropic)** | Gerar as views, o `schema.sql`, o populate e os testes automatizados. | _A preencher pela equipe._ |
| **Claude Code (Anthropic)** | Apoio com Git e GitHub: commits, Pull Request e esta página da wiki. | _A preencher pela equipe._ |

**Exemplos de prompts utilizados:**

- Você vai ser meu copiloto pra fazer o crud do sistema, não quero respostas prontas ou que você mexa em codigo so me aponte como funciona cada coisa e responda minhas duvidas
- COmo  que funciona o regex do validates de customer

**Análise crítica:**

- O crud foi desenvolvido de maneira ágil, a IA ajudou muito como copilota no desenvolvimento, foi muito simples desenvolver com ela por conta da facilidade de tirar duvidas quando o claude code está vendo o código e entende o contexto, também é simples entender o framework pois a IA ensina o conceito e a prática, o código foi mantido de maneira simples e legivel, nós não gostamos muito de ternários então optamos pela simplicidade e legibilidade
