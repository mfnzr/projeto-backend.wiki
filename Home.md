### Sobre o projeto

## 1. Tema

### Sistema de Gestão para Mercearia (Açougue)

Muitos açougues e mercearias de carne de pequeno e médio porte ainda controlam estoque, validade de produtos e vendas de forma manual, geralmente em cadernos ou planilhas soltas. Esse controle manual gera problemas recorrentes no dia a dia do negócio, entre eles:

- Perda de mercadoria por vencimento não percebido a tempo, já que carnes e derivados são produtos perecíveis com prazo de validade curto;
- Divergência entre o estoque físico e o estoque real, causando rupturas (falta de produto) ou compras desnecessárias;
- Dificuldade em saber, de forma rápida, quais produtos vendem mais e quais fornecedores entregam com mais frequência;
- Ausência de histórico organizado de vendas para apoiar decisões de compra e precificação.

O tema foi escolhido por representar um problema real e recorrente em pequenos comércios do ramo alimentício, setor com grande relevância econômica e presente na rotina de praticamente todas as cidades. Um sistema de gestão voltado especificamente para as particularidades de uma mercearia de carnes (venda por peso, controle de lote/validade e rastreabilidade de fornecedores) tem potencial de impacto direto na redução de perdas e na organização do negócio, servindo como um bom estudo de caso para aplicação de conceitos de desenvolvimento backend, como modelagem de dados, APIs REST, autenticação e regras de negócio.

## 2. Descrição do Sistema

O sistema será um backend responsável por informatizar a gestão operacional de uma mercearia de carnes, disponibilizando uma API REST que poderá ser consumida por uma aplicação frontend (web) e/ou por um sistema de PDV (Ponto de Venda) no caixa.

As principais funcionalidades do sistema são:

- Cadastro de produtos, com suas respectivas unidades de medida (kg ou unidade) e categorias (carnes bovinas, suínas, aves, embutidos, etc.);
- Controle de estoque, com entradas (compras de fornecedores) e saídas (vendas) atualizadas automaticamente;
- Controle de lotes e validade, essencial para produtos perecíveis, com alerta de vencimento próximo;
- Cadastro de fornecedores e clientes;
- Registro de vendas, com cálculo automático de valores por peso/quantidade e diferentes formas de pagamento;
- Geração de relatórios gerenciais de vendas e de estoque;
- Controle de usuários e permissões (administrador e caixa).

Dessa forma, o sistema ajuda a solucionar o problema identificado ao substituir o controle manual por um processo automatizado e centralizado: cada venda atualiza o estoque em tempo real, cada lote cadastrado é monitorado quanto à validade, e o dono do negócio passa a ter acesso a relatórios que hoje não existem ou são feitos manualmente.

## 3. Impacto Esperado

Espera-se que o sistema traga benefícios diretos tanto para o funcionamento interno do negócio quanto para a experiência de quem trabalha nele:

- Redução de perdas financeiras: com o alerta de validade, o açougueiro pode priorizar a venda ou promoção de produtos próximos do vencimento antes que se percam;
- Estoque confiável: como a baixa é automática a cada venda, o estoque do sistema reflete o estoque real da loja, evitando compras desnecessárias ou falta de mercadoria;
- Agilidade no caixa: o cálculo automático do valor por peso reduz erros manuais e acelera o atendimento ao cliente;
- Apoio à tomada de decisão: os relatórios de vendas e estoque permitem ao proprietário identificar quais produtos têm maior giro e quais fornecedores são mais relevantes, embasando decisões de compra e precificação;
- Rastreabilidade: em caso de problemas com um lote de produto, é possível identificar rapidamente de qual fornecedor ele veio;
- Organização e segurança: o controle de usuários e permissões evita que funcionários sem autorização alterem preços, excluam produtos ou cancelem vendas indevidamente.

No dia a dia, isso significa menos tempo gasto com controles manuais, menos desperdício de produtos perecíveis e mais informação disponível para o dono da mercearia tomar decisões, algo especialmente valioso para pequenos comerciantes que normalmente não têm acesso a esse tipo de ferramenta.

## 4. Requisitos Funcionais (RF)

| Código | Descrição |
| --- | --- |
| RF01 | O sistema deve permitir o cadastro, edição, consulta e exclusão (CRUD) de produtos, incluindo nome, tipo de corte, unidade de medida (kg/unidade), preço e categoria. |
| RF02 | O sistema deve permitir o controle de estoque, registrando entradas e saídas de produtos automaticamente a cada compra ou venda. |
| RF03 | O sistema deve permitir o cadastro de lotes de produtos com data de fabricação e validade, alertando quando um produto estiver próximo do vencimento. |
| RF04 | O sistema deve permitir o cadastro, edição, consulta e exclusão de fornecedores, vinculando produtos recebidos a cada fornecedor. |
| RF05 | O sistema deve permitir o cadastro, edição, consulta e exclusão de clientes, incluindo dados para futuras encomendas. |
| RF06 | O sistema deve permitir o registro de vendas (pedidos), calculando o valor total com base no peso ou quantidade e no preço unitário do produto. |
| RF07 | O sistema deve permitir múltiplas formas de pagamento por venda (dinheiro, cartão, PIX). |
| RF08 | O sistema deve dar baixa automática no estoque após a confirmação de uma venda. |
| RF09 | O sistema deve permitir a emissão de relatórios de vendas por período (diário, semanal, mensal). |
| RF10 | O sistema deve permitir a emissão de relatórios de estoque, incluindo produtos com baixo estoque e produtos próximos do vencimento. |
| RF11 | O sistema deve permitir o cadastro de usuários (funcionários) com diferentes níveis de acesso (administrador, caixa). |
| RF12 | O sistema deve realizar autenticação de usuários para acesso às funcionalidades administrativas. |

## 5. Requisitos Não Funcionais (RNF)

| Código | Descrição |
| --- | --- |
| RNF01 | O sistema deve ser desenvolvido seguindo a arquitetura REST, retornando dados em formato JSON. |
| RNF02 | O sistema deve armazenar os dados em um banco de dados não relacional (MongoDB). |
| RNF03 | O sistema deve garantir a integridade dos dados, evitando estoque negativo ou inconsistências em transações concorrentes. |
| RNF04 | As senhas dos usuários devem ser armazenadas de forma criptografada (hash). |
| RNF05 | O sistema deve implementar controle de acesso baseado em perfis (autorização), restringindo funcionalidades conforme o nível do usuário. |
| RNF06 | O sistema deve ser escalável, permitindo a adição de novas lojas/unidades no futuro sem redesenho da arquitetura. |
| RNF07 | O sistema deve manter logs de operações críticas (vendas, exclusões, alterações de estoque) para fins de auditoria. |

## 6. Tecnologias e Arquitetura

Para o desenvolvimento do backend serão utilizadas as seguintes tecnologias:

- **Linguagem:** PHP puro (versão 8 ou superior), sem uso de framework. Essa escolha aproxima o desenvolvimento dos fundamentos de backend (roteamento, requisições HTTP e acesso a banco de dados), sendo adequada aos objetivos da disciplina.

- **Banco de dados:** MongoDB, banco não relacional orientado a documentos, no qual cada entidade do sistema (produto, lote, venda, fornecedor, cliente, usuário) é armazenada como um documento em uma coleção, com boa flexibilidade para campos que variam entre categorias de produto (ex: peso, corte, marca).

- **Senhas:** funções nativas do PHP `password_hash()` e `password_verify()` (algoritmo bcrypt), atendendo ao RNF04 sem depender de framework.

- **Gerenciador de dependências:** Composer, utilizado apenas para bibliotecas pontuais (ex: JWT, autoload PSR-4), mantendo o núcleo da aplicação em PHP puro.

A escolha por PHP sem framework se justifica pelo caráter didático do projeto: implementar manualmente o roteamento, a conexão com o banco e a autenticação reforça a compreensão de como uma API REST funciona por baixo dos panos, sem abstrações prontas.

Em contrapartida, a equipe adotará uma organização em camadas (rotas, controllers, services e acesso a dados) para manter o código organizado e evitar que a ausência de framework resulte em um script único e difícil de manter.

Já a escolha do MongoDB como banco de dados se justifica pela flexibilidade de esquema, útil em um domínio onde produtos podem ter atributos distintos conforme a categoria (ex: um lote de carne tem data de validade e fornecedor, enquanto um produto industrializado pode ter marca e código de barras), sem exigir alterações estruturais em tabelas como ocorreria em um banco relacional.

## 7. Diagrama das funcionalidades principais

https://miro.com/app/board/uXjVHrVXzX8=/?share_link_id=787666748212