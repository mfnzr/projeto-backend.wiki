## Vídeo Explicativo

> **Apresentado em sala de aula.** O conteúdo desta entrega foi apresentado presencialmente, por isso não há vídeo gravado.

---

## Atividades e Diagramas

O sistema se concentra em 7 atividades principais. Cada diagrama é dividido em raias que separam as ações de cada participante: **Cliente**, **Atendente** (ou **Gerente**), **Interface** e **Sistema**.

### 1. Abertura do dia

O atendente registra quanto de cada produto foi ao forno e o preço por kg do dia. O sistema grava a produção e recalcula o disponível exibido no grid.

[[/images/fluxo-1-abertura-do-dia.png|alt=Diagrama de atividades - Abertura do dia]]

### 2. Venda no balcão

O atendente monta o pedido em rascunho a partir do grid, com validação do disponível. As peças são pesadas na balança externa, o valor lido é digitado por item e o sistema calcula o peso e o total. Ao finalizar o pagamento, o pedido é gravado como **Pago** e o estoque é baixado. Se o cliente preferir encomendar, o fluxo segue para a Encomenda.

[[/images/fluxo-2-venda-no-balcao.png|alt=Diagrama de atividades - Venda no balcão]]

### 3. Encomenda

Pedido feito no balcão ou pelo WhatsApp. O cliente é buscado pelo telefone (e cadastrado, se for novo), o pedido é gravado como **Encomendado** e as unidades já saem do disponível.

[[/images/fluxo-3-encomenda.png|alt=Diagrama de atividades - Encomenda]]

### 4. Retirada da encomenda

O atendente localiza a encomenda do dia pelo nome ou telefone do cliente, pesa as peças e registra o pagamento. O pedido passa para **Pago** sem baixar o estoque de novo.

[[/images/fluxo-4-retirada-da-encomenda.png|alt=Diagrama de atividades - Retirada da encomenda]]

### 5. Cancelamento de encomenda

Após confirmação, a encomenda muda para **Cancelado** e as unidades voltam para o disponível.

[[/images/fluxo-5-cancelamento-de-encomenda.png|alt=Diagrama de atividades - Cancelamento de encomenda]]

### 6. Registro de compra (entrada)

O atendente registra a compra de mercadoria com quantidade, valor total pago e, opcionalmente, o preço por kg pago, usado para calcular o peso comprado.

[[/images/fluxo-6-registro-de-compra.png|alt=Diagrama de atividades - Registro de compra]]

### 7. Relatório

O gerente escolhe um intervalo de datas e o sistema soma as saídas e as entradas do período e calcula a margem total, por unidade e por kg.

[[/images/fluxo-7-relatorio.png|alt=Diagrama de atividades - Relatório]]

## Impacto Esperado

A modelagem dos fluxos de atividades evidencia os seguintes impactos na operação da loja:

### 1. Estoque Sempre Consistente

- **Validação antes de vender:** antes de incluir um item no pedido, o sistema confere se a quantidade solicitada é menor ou igual ao disponível e avisa quando não há o suficiente.
- **Baixa no momento certo:** a venda no balcão baixa o estoque ao ser finalizada, a encomenda baixa ao ser registrada, a retirada não baixa de novo e o cancelamento devolve as unidades.
- **Rascunho sem efeito colateral:** enquanto o pedido está em rascunho nada é gravado, então a desistência do cliente não altera o estoque.

### 2. Integração com a Rotina do Balcão

- **Balança externa:** o sistema não depende de integração com a balança. O atendente digita o valor lido e o peso é calculado pelo preço por kg do dia, ficando registrados valor e peso de cada item.
- **Cliente reconhecido pelo telefone:** na encomenda, o nome de clientes já cadastrados é preenchido automaticamente, agilizando pedidos recorrentes, inclusive os recebidos pelo WhatsApp.
- **Preço sugerido:** na abertura do dia, o sistema sugere o preço por kg do último dia, reduzindo a digitação.

### 3. Informação para a Gestão

- **Margem por período:** o relatório soma entradas e saídas do intervalo escolhido e calcula a margem total, por unidade e por kg.
