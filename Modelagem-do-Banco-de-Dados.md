## Vídeo Explicativo

https://youtu.be/Su_YVn5iyfY

---

## Modelo Entidade-Relacionamento

O banco é relacional (MySQL 8.4) e tem 10 tabelas. O diagrama foi feito no [dbdiagram.io](https://dbdiagram.io/d) e o código dele está no repositório, em `database/diagram.dbml`.

[[/images/modelo-er.png|alt=Modelo entidade-relacionamento do sistema]]

## Tabelas

| Tabela | O que guarda |
| ------ | ------------ |
| **users** | Quem faz login no sistema, com o perfil de acesso (`admin` ou `attendant`). |
| **products** | Os produtos vendidos (frango, porco, costela). |
| **product_photos** | As fotos de cada produto (galeria de imagens). |
| **productions** | A abertura do dia: quantas unidades de um produto foram ao forno em uma data e o preço por kg daquele dia. |
| **purchases** | As compras de mercadoria, usadas no relatório de margem. |
| **customers** | Os clientes das encomendas, identificados pelo telefone. |
| **orders** | Os pedidos: venda no balcão ou encomenda, com status e forma de pagamento. |
| **order_items** | As carnes de cada pedido, com unidades, valor da balança e peso calculado. |
| **side_dishes** | Os acompanhamentos (maionese, farofa), com preço por unidade. |
| **order_side_dish** | Tabela pivot: quais acompanhamentos estão em quais pedidos. |

## Relacionamentos e Cardinalidades

| Relacionamento | Tipo | Descrição |
| -------------- | ---- | --------- |
| products → product_photos | 1xN | Um produto tem várias fotos. |
| products → productions | 1xN | Um produto tem uma produção por dia. |
| products → purchases | 1xN | Um produto tem várias compras. |
| products → order_items | 1xN | Um produto aparece em vários itens de pedido. |
| customers → orders | 1xN | Um cliente tem vários pedidos. |
| orders → order_items | 1xN | Um pedido tem vários itens. |
| orders ↔ side_dishes | NxN | Um pedido tem vários acompanhamentos e um acompanhamento está em vários pedidos, pela pivot `order_side_dish`. |

## Como o Banco Cumpre os Requisitos do Projeto

| Requisito | Como é atendido |
| --------- | --------------- |
| **Autenticação e autorização** | Tabela `users`, com `email`, `encrypted_password` e `role`. |
| **CRUD completo** | Tabela `products` (também `side_dishes` e `users`). |
| **Relação 1xN** | `products` → `product_photos`, pela chave estrangeira `product_id`. |
| **Upload de imagens vinculado ao 1xN** | `product_photos` guarda o `file_name` de cada foto enviada para o produto. |
| **Relação NxN** | `orders` ↔ `side_dishes`, pela tabela pivot `order_side_dish`. |

## Padrão de Nomes

- Tudo em inglês, com as tabelas no plural (`products`, `orders`, `side_dishes`).
- Tabela pivot com os modelos no singular e em ordem alfabética: `order_side_dish`.
- Colunas em snake case: `created_at`, `price_per_kg`, `encrypted_password`.
- Chave primária sempre `id`.
- Chaves estrangeiras com o nome da tabela no singular seguido de `_id`: `product_id`, `order_id`, `customer_id`, `side_dish_id`.

## Decisões de Modelagem

- **Preço por kg em `productions`:** o preço muda a cada dia, por isso fica na produção do dia e não no produto.
- **Disponível calculado:** a quantidade disponível não é uma coluna. É sempre calculada como o produzido no dia menos as unidades em pedidos encomendados ou pagos.
- **`customer_id` opcional em `orders`:** a venda no balcão é anônima; só a encomenda exige cliente.
- **`amount` e `weight` opcionais em `order_items`:** na encomenda eles só são preenchidos na retirada, depois da pesagem.
- **`unit_price` na pivot:** guarda o preço do acompanhamento no momento do pedido, para o total de pedidos antigos não mudar se o preço for alterado depois.
- **Exclusão em cascata:** apagar um produto apaga as fotos dele; apagar um pedido apaga os itens e os acompanhamentos dele.

---

# Uso de Inteligência Artificial (Entrega 3)

| Ferramenta | Finalidade | Resultado Obtido |
| ---------- | ---------- | ---------------- |
| **Claude Code (Anthropic)** | Gerar o código do diagrama no formato do dbdiagram.io a partir do `database/schema.sql` e redigir esta página. | Arquivo `database/diagram.dbml` com as 10 tabelas, conferido coluna a coluna contra o schema, e o texto desta página, revisado pela equipe. |

**Exemplo de prompt utilizado:** "vamo fazer o diagrama de banco q e uma das entregas previstas"
