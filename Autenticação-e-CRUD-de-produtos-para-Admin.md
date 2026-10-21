## Vídeo Explicativo

https://youtu.be/dBoqSATd2dQ

---

## Pull Request da Entrega

**PR de avaliação:** [#5 – Entrega 4.1: Autenticação, área administrativa e CRUD de produtos](https://github.com/mfnzr/projeto-backend/pull/5) (`epic/autenticacao` → `main`)

PR interna integrada à epic: [#4 – Login, perfis de acesso, CRUD de produtos e testes](https://github.com/mfnzr/projeto-backend/pull/4) (`feature/crud-produtos` → `epic/autenticacao`)

---

## O que foi entregue

| Requisito | Como foi atendido |
| --------- | ----------------- |
| **Autenticação** | Login com e-mail e senha (`/login`) e logout (`/logout`). Só usuários autenticados acessam a área restrita. |
| **Autorização** | Perfis `admin` e `attendant` na coluna `role` da tabela `users`. A área administrativa só é acessível por administradores. |
| **Área do usuário** | Página inicial (`/`), acessível por qualquer usuário autenticado. |
| **Área administrativa** | Painel (`/admin/painel`) e gerenciamento de produtos (`/admin/products`), acessíveis só por administradores. |
| **CRUD completo** | Produtos: listar, visualizar, criar, editar e excluir, dentro da área administrativa. |
| **Validações** | Nome do produto obrigatório e único; perfil do usuário restrito a `admin` ou `attendant`; e-mail único e confirmação de senha no cadastro de usuários. |
| **Testes automatizados** | PHPUnit (unitários e de integração) e Codeception (aceitação no navegador), executados no CI com GitHub Actions. |

---

## Controle de Acesso

| Rota | Visitante | Atendente | Administrador |
| ---- | :-------: | :-------: | :-----------: |
| `GET /login` | ✅ | ✅ | ✅ |
| `GET /` (área do usuário) | ➡️ login | ✅ | ✅ |
| `GET /admin/painel` | ➡️ login | ➡️ área do usuário | ✅ |
| `/admin/products` (CRUD) | ➡️ login | ➡️ área do usuário | ✅ |
| `POST /logout` | ➡️ login | ✅ | ✅ |

O controle é feito por dois **middlewares**, que rodam antes do controller:

- **`auth`** (`app/Middleware/Authenticate.php`): se o usuário não está logado, redireciona para o login.
- **`admin`** (`app/Middleware/Admin.php`): se o usuário não está logado ou não é administrador, redireciona para a área do usuário com a mensagem "Você deve ser administrador para acessar essa página".

Os dois são registrados por apelido em `config/App.php` e aplicados aos grupos de rotas em `config/routes.php`.

---

## Como Funciona

### Login

1. `GET /login` mostra o formulário (`AuthenticationsController::new`).
2. `POST /login` (`AuthenticationsController::authenticate`):
   - busca o usuário pelo e-mail (`User::findByEmail`);
   - confere a senha com `password_verify` contra o hash salvo no banco (`User::authenticate`);
   - se estiver correta, grava o id do usuário na sessão (`Auth::login`) e redireciona o administrador para o painel e o atendente para a área do usuário;
   - se não, volta para o login com a mensagem "E-mail ou senha incorretos".
3. `POST /logout` remove o usuário da sessão (`Auth::logout`) e volta para o login.

### CRUD de Produtos

| Ação | Rota | O que faz |
| ---- | ---- | --------- |
| `index` | `GET /admin/products` | Lista os produtos |
| `show` | `GET /admin/products/{id}` | Mostra um produto |
| `new` | `GET /admin/products/new` | Formulário de cadastro |
| `create` | `POST /admin/products` | Salva o novo produto |
| `edit` | `GET /admin/products/{id}/edit` | Formulário de edição |
| `update` | `PUT /admin/products/{id}` | Salva a edição |
| `destroy` | `DELETE /admin/products/{id}` | Exclui o produto |

O model `Product` herda do `Model` do framework os métodos `save()`, `destroy()`, `findById()` e `all()`. O `save()` executa as validações do método `validates()` antes de gravar e faz `INSERT` ou `UPDATE` conforme o registro já tenha `id`.

---

## Decisões de Implementação

- **Senha em hash:** a senha nunca é salva em texto puro. O model `User` gera o hash com `password_hash` ao receber a senha, e o login compara com `password_verify`.
- **Mensagem de erro genérica no login:** o sistema não informa se o erro foi no e-mail ou na senha, para não revelar quais e-mails estão cadastrados.
- **Post/Redirect/Get:** depois de criar, editar, excluir, logar ou deslogar, o sistema redireciona para outra página. Assim, atualizar a página (F5) não reenvia o formulário. Quando a validação falha, o formulário é exibido de novo com os erros e os dados digitados.
- **Lógica fora do controller:** a verificação de senha fica no model e o controle da sessão na classe `Auth`. O controller só recebe a requisição e decide a resposta.
- **Perfil como `ENUM`:** na implementação, a coluna `role` foi criada como `ENUM('admin', 'attendant')` com valor padrão `attendant`, para o próprio banco garantir que só existam os dois perfis.
- **PUT e DELETE em formulários HTML:** o navegador só envia GET e POST, então os formulários de edição e exclusão mandam um campo oculto `_method`, que o framework usa para identificar o método.

---

## Como Testar

```
./run db:reset
./run db:populate
```

| Perfil | E-mail | Senha |
| ------ | ------ | ----- |
| Administrador | admin@example.com | 123456 |
| Atendente | fulano@example.com | 123456 |

### Testes automatizados

```
./run test          # PHPUnit
./run test:browser  # Codeception
```

| Tipo | Arquivo | O que verifica |
| ---- | ------- | -------------- |
| Unitário | `tests/Unit/Models/Users/UserTest.php` | Perfil obrigatório e válido, `isAdmin()`, autenticação |
| Unitário | `tests/Unit/Models/Products/ProductTest.php` | Criação, descrição opcional, nome vazio, nome duplicado, edição, exclusão |
| Integração | `tests/Integration/Controllers/AuthenticationsControllerTest.php` | Formulário de login, redirecionamento por perfil, credenciais inválidas, logout |
| Integração | `tests/Integration/Controllers/ProductsControllerTest.php` | As 7 ações do CRUD, inclusive com dados inválidos |
| Integração | `tests/Integration/Access/AdminAccessTest.php` | Visitante, atendente e administrador em cada rota administrativa, via HTTP |
| Aceitação | `tests/Acceptance/Authentication/LoginCest.php` | Login, login inválido, bloqueio da área administrativa, logout |
| Aceitação | `tests/Acceptance/Products/ProductsCest.php` | Cadastro, validação, edição e exclusão de produto pela interface; bloqueio do atendente |

---

# Uso de Inteligência Artificial (Entrega 4.1)

| Ferramenta | Finalidade | Resultado Obtido |
| ---------- | ---------- | ---------------- |
| **Claude Code (Anthropic)** | Copiloto no desenvolvimento do backend: explicar o funcionamento do framework da disciplina (rotas, middlewares, `render`, `Model`), indicar o que precisava ser feito em cada etapa e revisar o código escrito pela equipe. | Model `User` com perfil, `AuthenticationsController`, middleware `Admin`, model `Product`, `ProductsController` e rotas escritos pela equipe, com os erros apontados na revisão e corrigidos por nós. |
| **Claude Code (Anthropic)** | Gerar as views (login, áreas do usuário e administrativa, telas do CRUD), o `schema.sql`, o populate e os testes automatizados. | Arquivos gerados e revisados pela equipe; testes executados localmente e no CI. |
| **Claude Code (Anthropic)** | Apoio com Git e GitHub: resolver o conflito do merge inicial, criar branches, commits e Pull Requests. | Fluxo `epic/` e `feature/` organizado; o merge das PRs foi feito pela equipe. |

**Exemplos de prompts utilizados:**

- "seguinte, voce vai ser meu COPILOTO no desenvolvimento de uma coisa para a faculdade, n quero q vc code nada, so vai me falar oq tem q ser feito e responder as minhas duvidas, ok?"
- "ta me ajuda com essa new ai q eu n sei renderizar as coisas me ensina"
- "ta vou precisar de ajuda nesse autenticate, eu tenho q comparar o email e a senha dessa cara la do banco ne?"
- "o autenticate n deveria ser uma service? isso e logica certo?"
- "quando eu usava o laravel eu fazia a criação no banco de um jeito diferente aq é pela função set?"

**Análise crítica:**

- A IA foi usada principalmente como revisora e professora: o código do backend foi escrito pela equipe e corrigido a partir das revisões, como o uso de `&&` no lugar de `||` no middleware `Admin`, o `in_array` com a constante dentro de outro array e a confusão entre nome de rota e caminho de view no `render`.
- A IA também errou: em uma revisão, afirmou que declarar as colunas como propriedades no model `Product` fazia o `INSERT` gravar `NULL`. Depois de testar no container, ela mesma verificou que a afirmação estava errada e corrigiu a explicação. Por isso, as respostas foram conferidas executando o código, e não aceitas direto.
- Os testes gerados pela IA encontraram um bug real no nosso `ProductsController` (o `update` renderizava a view errada quando a validação falhava), que corrigimos antes da entrega.
- Sugestões que não se encaixavam no padrão da disciplina foram descartadas. Por exemplo, a criação de uma camada de service para o login foi avaliada e não foi adotada, por ser desnecessária para o tamanho da lógica e por fugir do padrão ensinado em aula.