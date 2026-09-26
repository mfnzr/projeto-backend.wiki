## Vídeo Explicativo

https://youtu.be/rq0mh3_dc_o

---

## Visão Geral do Projeto

O sistema é o backend de gestão de uma loja de carnes assadas. As peças saem do forno em fornadas ao longo do dia e são vendidas por unidade, mas o valor cobrado depende do peso de cada peça, com preço por kg definido a cada dia.

Em pequenos comércios desse tipo, o controle de quanto foi para o forno, quanto já foi vendido ou encomendado e quanto ainda está disponível costuma ser feito de forma manual. O sistema centraliza essas informações em uma API REST que alimenta a tela usada no balcão: o atendente registra a produção do dia, as vendas, as encomendas (feitas no balcão ou pelo WhatsApp), as retiradas e as compras, e o gerente acompanha o resultado por meio de relatórios de margem.

## Perfis de Usuário

- **Atendente:** opera o balcão. Abre o dia, registra vendas, encomendas, retiradas, cancelamentos de encomenda e compras.
- **Gerente:** responsável pela gestão da loja. Emite relatórios e mantém o cadastro de produtos e de usuários.

> O **Cliente** aparece nos diagramas como ator externo: ele interage com o atendente (no balcão ou pelo WhatsApp), mas não opera o sistema.

---

## Requisitos Funcionais

| Identificador | RF01 |
| ------------- | ---- |
| **Nome** | Fazer Login |
| **Descrição** | Permite que o usuário acesse o sistema com usuário e senha, liberando as funcionalidades correspondentes ao seu perfil. |
| **Atores** | Atendente e Gerente. |

| Identificador | RF02 |
| ------------- | ---- |
| **Nome** | Manter Produtos |
| **Descrição** | Permite cadastrar, editar, consultar e excluir os produtos vendidos na loja, com nome e foto exibidos no grid do balcão. |
| **Atores** | Gerente. |

| Identificador | RF03 |
| ------------- | ---- |
| **Nome** | Abrir o Dia |
| **Descrição** | Permite registrar a produção do dia, informando para cada produto a quantidade de unidades que foi ao forno e o preço por kg do dia. O sistema sugere o preço por kg do último dia e recalcula a quantidade disponível. |
| **Atores** | Atendente. |

| Identificador | RF04 |
| ------------- | ---- |
| **Nome** | Consultar Disponibilidade |
| **Descrição** | Exibe o grid de produtos com foto, preço por kg do dia e quantidade disponível, atualizado após cada venda, encomenda ou cancelamento. |
| **Atores** | Atendente e Gerente. |

| Identificador | RF05 |
| ------------- | ---- |
| **Nome** | Registrar Venda no Balcão |
| **Descrição** | Permite montar um pedido em rascunho, adicionando produtos e quantidades. O sistema só aceita quantidade menor ou igual ao disponível e, se o cliente desistir, o rascunho é cancelado sem gravar nada e sem alterar o estoque. Ao finalizar, o pedido é gravado com status **Pago** e o disponível é baixado. |
| **Atores** | Atendente. |

| Identificador | RF06 |
| ------------- | ---- |
| **Nome** | Registrar Pesagem |
| **Descrição** | Permite informar, para cada item do pedido, o valor lido na balança (equipamento externo ao sistema). O sistema calcula o peso de cada item (valor ÷ preço por kg do dia) e o valor total do pedido. |
| **Atores** | Atendente. |

| Identificador | RF07 |
| ------------- | ---- |
| **Nome** | Registrar Pagamento |
| **Descrição** | Permite selecionar a forma de pagamento (dinheiro, cartão ou PIX) e finalizar o pedido, gravando o valor e o peso de cada item. |
| **Atores** | Atendente. |

| Identificador | RF08 |
| ------------- | ---- |
| **Nome** | Registrar Encomenda |
| **Descrição** | Permite registrar uma encomenda feita no balcão ou pelo WhatsApp. O cliente é identificado pelo telefone: se já estiver cadastrado, o nome é preenchido automaticamente; senão, é cadastrado na hora. O pedido é gravado com status **Encomendado** e as unidades já são baixadas do disponível. |
| **Atores** | Atendente. |

| Identificador | RF09 |
| ------------- | ---- |
| **Nome** | Registrar Retirada de Encomenda |
| **Descrição** | Permite listar as encomendas do dia com status Encomendado, localizar a encomenda pelo nome ou telefone do cliente e finalizar a retirada com pesagem e pagamento. O status muda para **Pago** sem baixar o estoque novamente. |
| **Atores** | Atendente. |

| Identificador | RF10 |
| ------------- | ---- |
| **Nome** | Cancelar Encomenda |
| **Descrição** | Permite cancelar uma encomenda com status Encomendado, mudando o status para **Cancelado** e devolvendo as unidades ao disponível. |
| **Atores** | Atendente. |

| Identificador | RF11 |
| ------------- | ---- |
| **Nome** | Registrar Compra |
| **Descrição** | Permite registrar a entrada de mercadoria, informando produto, quantidade de unidades, valor total pago e, opcionalmente, o preço por kg pago. Quando o preço por kg é informado, o sistema calcula o peso comprado. |
| **Atores** | Atendente. |

| Identificador | RF12 |
| ------------- | ---- |
| **Nome** | Emitir Relatório |
| **Descrição** | Permite gerar um relatório para um intervalo de datas com o total de saídas (unidades, valor e peso), o total de entradas (unidades, valor e peso, quando houver preço por kg) e a margem total, por unidade e por kg. |
| **Atores** | Gerente. |

| Identificador | RF13 |
| ------------- | ---- |
| **Nome** | Gerenciar Usuários |
| **Descrição** | Permite cadastrar e editar os usuários do sistema, definindo o perfil de acesso de cada um (Atendente ou Gerente). |
| **Atores** | Gerente. |

---

## Requisitos Não Funcionais

### Requisitos de Processo

| Identificador | RNF01 |
| ------------- | ----- |
| **Nome** | Organização em Camadas |
| **Descrição** | O backend será desenvolvido em PHP puro, sem framework, com o código organizado em camadas (rotas, controllers, services e acesso a dados), evitando que a ausência de framework resulte em um script único e difícil de manter. |

### Requisitos de Produto

#### Arquitetura e Interoperabilidade

| Identificador | RNF02 |
| ------------- | ----- |
| **Nome** | API REST |
| **Descrição** | O sistema deve seguir a arquitetura REST, retornando dados em formato JSON, para ser consumido pela tela do balcão ou por qualquer outro frontend. |

#### Confiabilidade

| Identificador | RNF03 |
| ------------- | ----- |
| **Nome** | Integridade do Estoque |
| **Descrição** | O disponível de um produto nunca pode ficar negativo. As operações que alteram o disponível (venda, encomenda e cancelamento) devem ser atômicas, inclusive quando dois atendentes registram pedidos do mesmo produto ao mesmo tempo. |

#### Segurança

| Identificador | RNF04 |
| ------------- | ----- |
| **Nome** | Senhas Criptografadas |
| **Descrição** | As senhas dos usuários devem ser armazenadas apenas como hash (bcrypt), nunca em texto puro. |

| Identificador | RNF05 |
| ------------- | ----- |
| **Nome** | Controle de Acesso |
| **Descrição** | O sistema deve implementar controle de acesso baseado em perfil, restringindo os relatórios e os cadastros de produtos e usuários ao Gerente. |

| Identificador | RNF06 |
| ------------- | ----- |
| **Nome** | Auditoria |
| **Descrição** | Operações críticas, como abertura do dia, finalização de pedidos, cancelamento de encomendas e registro de compras, devem gerar registros de auditoria contendo o usuário responsável, data, horário e ação realizada. |

#### Escalabilidade

| Identificador | RNF07 |
| ------------- | ----- |
| **Nome** | Novas Unidades |
| **Descrição** | A arquitetura deve permitir a inclusão de novas lojas/unidades no futuro sem necessidade de redesenho. |

## Requisitos Técnicos

| Categoria | Detalhes |
| --------- | -------- |
| **Tecnologias Utilizadas** | **PHP 8+ (sem framework):** roteamento, regras de negócio e acesso a dados. <br>**MongoDB:** banco não relacional orientado a documentos. <br>**Composer:** autoload PSR-4 e bibliotecas pontuais (ex.: JWT). <br>**password_hash / password_verify:** funções nativas do PHP para hash de senhas (bcrypt). |
| **Justificativa** | O uso de PHP sem framework tem caráter didático: implementar manualmente o roteamento, a conexão com o banco e a autenticação reforça a compreensão de como uma API REST funciona por baixo dos panos. O MongoDB foi escolhido pela flexibilidade de esquema e porque cada pedido pode ser armazenado como um único documento com seus itens (valor e peso por item) e seu status, sem espalhar a informação em várias tabelas. |

---

# Impacto Esperado

A implementação do sistema substitui o controle manual da produção e das vendas por uma plataforma centralizada. Os principais impactos esperados dividem-se em três pilares:

### 1. Controle da Produção e do Disponível

- **Disponível em tempo real:** cada venda, encomenda e cancelamento atualiza na hora a quantidade disponível, e o atendente vê no grid o que ainda tem para vender.
- **Encomenda garantida:** as unidades encomendadas saem do disponível no momento do pedido, evitando que uma peça já prometida seja vendida no balcão.

### 2. Atendimento Ágil e sem Erros

- **Encomendas centralizadas:** pedidos do balcão e do WhatsApp ficam no mesmo lugar, com o cliente identificado pelo telefone e a lista de encomendas do dia sempre à mão.
- **Valor correto:** o preço por kg do dia e o cálculo automático do peso a partir do valor da balança reduzem erros de conta no caixa.

### 3. Gestão Baseada em Números

- **Margem visível:** o relatório cruza entradas (compras) e saídas (vendas) do período e mostra a margem total, por unidade e por kg.
- **Segurança e rastreabilidade:** o controle de acesso por perfil e o registro de auditoria das operações críticas mostram quem fez o quê e quando.

---

# Uso de Inteligência Artificial (Entrega 1)

| Ferramenta | Finalidade | Resultado Obtido |
| ---------- | ---------- | ---------------- |
| **Claude (Anthropic)** | Reestruturação da Wiki no padrão da disciplina e adequação da descrição e dos requisitos aos diagramas de atividades. | Wiki dividida em páginas (Home, Descrição, Diagrama de Atividades, Mantenedores e barra lateral), requisitos padronizados em tabelas, descrição reescrita de acordo com os fluxos do sistema e separação dos diagramas em uma imagem por fluxo. |
