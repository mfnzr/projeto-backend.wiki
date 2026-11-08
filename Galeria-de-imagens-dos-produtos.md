## Vídeo Explicativo

_A preencher pela equipe._

---

## Pull Request da Entrega

**PR de avaliação:** [#8 – Galeria de imagens dos produtos (relação 1xN)](https://github.com/mfnzr/projeto-backend/pull/8) (`feature/galeria-imagens` → `feature/crud-completo`)

---

## Descrição Geral

Cada produto da loja (frango, pernil, costela...) agora tem uma **galeria de fotos**. Na tela do produto, o administrador envia fotos, vê as fotos já cadastradas e exclui as que não quer mais.

As fotos servem para identificar os produtos no sistema e serão usadas, mais para frente, para mostrar os produtos aos clientes. É também a primeira funcionalidade do sistema que lida com **arquivos enviados pelo usuário**. Por isso o backend valida o tamanho e o tipo real de cada arquivo antes de salvar, para que ninguém consiga mandar um script no lugar de uma imagem.

A funcionalidade usa a relação **1xN** entre `products` e `product_photos`: um produto tem várias fotos e cada foto pertence a um único produto.

---

## O que foi entregue

| Requisito | Como foi atendido |
| --------- | ----------------- |
| **Upload de arquivos** | Formulário `multipart/form-data` na tela do produto, que envia a foto para `POST /admin/products/{product_id}/photos`. |
| **Apresentação dos arquivos** | As fotos aparecem em uma galeria na tela do produto (`/admin/products/{id}`). |
| **Remoção de arquivo** | Cada foto tem um botão de excluir, que remove o registro do banco e o arquivo do disco. |
| **Validação do arquivo** | Até **2 MB** e só **JPEG ou PNG**, conferindo o tipo real do conteúdo (MIME). |
| **Arquivo no filesystem** | Os arquivos ficam em `public/assets/uploads/`, com nome gerado pelo sistema (`product_{id}_{código}.jpg`). |
| **Upload malicioso** | Um script PHP renomeado para `.jpg` é recusado, porque o MIME dele é `text/x-php`. |
| **Exclusão do produto** | Ao excluir o produto, os arquivos das fotos são apagados e os registros saem do banco em cascata (`ON DELETE CASCADE`). |
| **Foto para produto inexistente** | Recusada pelo model (`produto não encontrado!`) e também pelo banco, pela chave estrangeira. |
| **Testes automatizados** | Unitários (model, service e validações), de integração (controller e acesso) e de aceitação (upload, visualização e remoção). |

---

## Controle de Acesso

| Ação | Rota | Visitante | Atendente | Administrador |
| ---- | ---- | :-------: | :-------: | :-----------: |
| Ver a galeria | `GET /admin/products/{id}` | ➡️ login | ➡️ área do usuário | ✅ |
| Enviar foto | `POST /admin/products/{product_id}/photos` | ➡️ login | ➡️ área do usuário | ✅ |
| Excluir foto | `DELETE /admin/products/{product_id}/photos/{id}` | ➡️ login | ➡️ área do usuário | ✅ |

As rotas novas ficam dentro do grupo `admin` em `config/routes.php`, junto com as rotas de produtos, então continuam protegidas pelos middlewares `auth` e `admin`.

---

## Conceitos

### Chave Estrangeira (FK – Foreign Key)

É uma coluna (ou conjunto de colunas) de uma tabela que guarda o valor da chave primária de outra tabela, ligando um registro ao outro. Aqui, `product_photos.product_id` é uma chave estrangeira para `products.id`: cada foto aponta para o produto ao qual pertence.

> **Referência:** ELMASRI, R.; NAVATHE, S. B. *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson, 2018. Capítulo 5 (O modelo de dados relacional e as restrições em bancos de dados relacionais).

### Integridade Referencial

É a regra que garante que toda chave estrangeira aponte para um registro que realmente existe. Com ela, o banco não deixa gravar uma foto com `product_id = 999` se o produto 999 não existir, e também não deixa sobrar foto "órfã" quando o produto é apagado.

> **Referência:** ELMASRI, R.; NAVATHE, S. B. *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson, 2018. Capítulo 5, seção sobre restrição de integridade referencial.

### Cascade Delete, SET NULL e RESTRICT

São as ações que o banco toma com os registros "filhos" quando o registro "pai" é excluído:

| Ação | O que acontece ao excluir o pai | Uso no projeto |
| ---- | ------------------------------- | -------------- |
| `ON DELETE CASCADE` | Os filhos são excluídos junto. | `product_photos`: ao excluir o produto, as fotos saem do banco. |
| `ON DELETE SET NULL` | A FK dos filhos vira `NULL` (a coluna precisa aceitar nulo). | Não usado. |
| `ON DELETE RESTRICT` | O banco impede a exclusão enquanto existirem filhos. É o comportamento padrão do MySQL quando nada é informado. | `productions`, `purchases`, `order_items` e `sale_items` apontando para `products`. |

> **Referência:** ELMASRI, R.; NAVATHE, S. B. *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson, 2018. Capítulo 6 (SQL básica), seção sobre especificação de restrições de integridade referencial (`ON DELETE` / `ON UPDATE`).

### multipart/form-data (enctype)

É o tipo de codificação do formulário HTML usado para enviar arquivos. Com o `enctype` padrão (`application/x-www-form-urlencoded`), o navegador manda só texto; com `multipart/form-data`, o corpo da requisição é dividido em partes, uma para cada campo, e o arquivo vai em uma dessas partes com o seu próprio tipo. No PHP, os campos de texto chegam em `$_POST` e os arquivos chegam em `$_FILES`.

```html
<form action="/admin/products/1/photos" method="POST" enctype="multipart/form-data">
    <input type="file" name="photo">
</form>
```

> **Referência:** WELLING, L.; THOMSON, L. *PHP e MySQL: Desenvolvimento Web*. Rio de Janeiro: Elsevier/Campus. Capítulo sobre upload de arquivos (*file upload*).

### MIME Type

É o identificador padrão do tipo de um conteúdo, no formato `tipo/subtipo`, como `image/jpeg`, `image/png` ou `text/x-php`. Foi criado para e-mail e hoje é usado também no HTTP. No upload, o sistema lê o MIME **a partir do conteúdo do arquivo** (`mime_content_type`), e não pela extensão, que o usuário pode trocar à vontade.

> **Referência:** TANENBAUM, A. S.; WETHERALL, D. *Redes de Computadores*. 5. ed. São Paulo: Pearson, 2011. Capítulo 7 (A camada de aplicação), seção sobre MIME.

---

## Banco de Dados

```sql
CREATE TABLE product_photos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_id INT NOT NULL,
    file_name VARCHAR(65) NOT NULL,
    CONSTRAINT fk_product_photos_product_id
        FOREIGN KEY (product_id) REFERENCES products (id) ON DELETE CASCADE
) ENGINE=InnoDB;
```

| Coluna | O que guarda |
| ------ | ------------ |
| `id` | Identificador da foto. |
| `product_id` | O produto dono da foto (FK para `products`). |
| `file_name` | O nome do arquivo salvo em `public/assets/uploads/`. O arquivo em si fica no disco, e o banco guarda só o nome. |

---

## Como Funciona

### Arquivos envolvidos

| Arquivo | Papel |
| ------- | ----- |
| `app/Models/ProductPhoto.php` | Model da foto: valida se o produto existe e se tem nome de arquivo; `product()` (`belongsTo`) e `url()`. |
| `app/Models/Product.php` | Ganhou `photos()` (`hasMany`). |
| `app/Services/ProductPhotoUpload.php` | Service do upload (equivalente ao `ProfileAvatar`): valida, salva e remove o arquivo. |
| `app/Controllers/ProductPhotosController.php` | Ações `create` (enviar) e `destroy` (excluir). |
| `app/Controllers/ProductsController.php` | O `show` passa as fotos para a view, e o `destroy` apaga os arquivos antes de excluir o produto. |
| `app/views/products/show.phtml` | Formulário de envio e galeria. |

### Relações do framework

- **`HasMany`** (`core/Database/ActiveRecord/HasMany.php`): `Product::photos()` retorna `$this->hasMany(ProductPhoto::class, 'product_id')`. Ao acessar `$product->photos`, o `Model` chama o método `get()`, que faz um `where(['product_id' => $product->id])` e devolve a lista de fotos.
- **`BelongsTo`** (`core/Database/ActiveRecord/BelongsTo.php`): `ProductPhoto::product()` retorna `$this->belongsTo(Product::class, 'product_id')`. Ao acessar `$photo->product`, o `get()` busca o produto com `findBy(['id' => $photo->product_id])`.

### 1. Registro da imagem

1. O admin escolhe o arquivo e clica em **Enviar foto**. O navegador manda um `POST` `multipart/form-data`.
2. O `ProductPhotosController::create` busca o produto. Se não existir, volta para a lista com "Produto não encontrado".
3. Cria um `ProductPhoto` com o `product_id` e passa para o `ProductPhotoUpload`, junto com `$_FILES['photo']`.
4. O `ProductPhotoUpload::save()`:
   1. valida o arquivo (veja o passo 4 abaixo);
   2. gera o nome `product_{id}_{uniqid}.{jpg|png}`, sem usar o nome enviado pelo usuário;
   3. valida o model (produto existe e nome preenchido);
   4. move o arquivo com `move_uploaded_file` para `public/assets/uploads/`;
   5. salva o registro no banco.
5. O controller mostra "Foto enviada com sucesso!" ou a mensagem de erro e volta para a tela do produto.

### 2. Visualização da imagem

1. O `ProductsController::show` busca o produto e as fotos (`$photos = $product->photos`).
2. A view percorre `$photos` e mostra cada uma com `<img src="<?= $photo->url() ?>">`, onde `url()` devolve `/assets/uploads/{file_name}`.
3. Como a pasta fica dentro de `public/`, o nginx entrega a imagem direto.

### 3. Remoção da imagem

1. O botão **Excluir** manda um `POST` com `_method=DELETE` para `/admin/products/{product_id}/photos/{id}`.
2. O `ProductPhotosController::destroy` busca a foto pelo `id` **e** pelo `product_id`, para não apagar foto de outro produto.
3. O `ProductPhotoUpload::remove()` apaga o arquivo do disco (`unlink`) e depois o registro do banco (`destroy`).

Ao excluir o **produto**, o `ProductsController::destroy` chama o `remove()` de cada foto e depois apaga o produto. Se algum registro sobrasse, o `ON DELETE CASCADE` removeria no banco.

### 4. Validação da imagem

Feita no `ProductPhotoUpload`, nesta ordem:

| Validação | Como | Mensagem |
| --------- | ---- | -------- |
| Veio um arquivo? | `$file['error'] === UPLOAD_ERR_OK` | `selecione uma imagem!` |
| Tamanho | `$file['size']` até 2 MB | `a imagem deve ter no máximo 2 MB!` |
| Tipo real | `mime_content_type()` precisa ser `image/jpeg` ou `image/png` | `a imagem deve ser JPEG ou PNG!` |
| Produto existe | `ProductPhoto::validates()` | `produto não encontrado!` |

Contra upload malicioso, há três cuidados:
- o tipo é lido do **conteúdo**, então um `.php` renomeado para `.jpg` é recusado;
- o **nome do arquivo é gerado pelo sistema**, então o usuário não escolhe a extensão nem o caminho;
- o `move_uploaded_file` só move arquivos que vieram de um upload de verdade.

---

## Decisões de Implementação

- **Service só para o upload:** a lógica de arquivo (validar, mover e apagar do disco) ficou em `app/Services/ProductPhotoUpload.php`, no lugar do `ProfileAvatar` do framework. O resto continua no padrão de model e controller das entregas anteriores.
- **Arquivo no disco, nome no banco:** o banco guarda só `file_name`. Isso deixa o banco leve e permite que o nginx entregue as imagens direto.
- **Pasta do template:** os arquivos vão para `public/assets/uploads/`, que o template já traz e que está no `.gitignore`. Nenhum upload vai para o repositório.
- **Fotos na tela do produto:** não foi criado um CRUD separado. A galeria fica no `show` do produto, que é onde ela faz sentido.

---

## Como Testar

```
./run db:reset
./run db:populate
```

Se o upload der `Permission denied`, ajuste o dono da pasta de uploads (como no README):

```
sudo chown www-data:www-data public/assets/uploads
```

1. Entre como administrador (`admin@example.com` / `123456`).
2. Em **Gerenciar produtos**, abra um produto (ícone de olho).
3. Envie uma imagem JPEG ou PNG e confira o arquivo em `public/assets/uploads/`.
4. Tente enviar `tests/files/malicious.php.jpg` (script PHP com extensão `.jpg`) e veja a mensagem de erro.
5. Exclua a foto e confira que o arquivo sumiu da pasta.

### Testes automatizados

```
./run test          # PHPUnit
./run test:browser  # Codeception
```

| Tipo | Arquivo | O que verifica |
| ---- | ------- | -------------- |
| Unitário (model) | `tests/Unit/Models/ProductPhotos/ProductPhotoTest.php` | Validações, `belongsTo`, `hasMany`, `url()`, FK recusando produto inexistente e cascata ao excluir o produto. |
| Unitário (service) | `tests/Unit/Services/ProductPhotoUploadTest.php` | Upload de JPEG e PNG, nome gerado pelo sistema, sem arquivo, maior que 2 MB, script PHP disfarçado, produto inexistente e remoção do arquivo. |
| Integração (controller) | `tests/Integration/Controllers/ProductPhotosControllerTest.php` | Envio inválido, exclusão da foto e do arquivo, foto de outro produto, galeria na tela do produto e exclusão do produto apagando os arquivos. |
| Integração (acesso) | `tests/Integration/Access/AdminAccessTest.php` | Visitante e atendente não conseguem enviar nem excluir fotos. |
| Aceitação | `tests/Acceptance/Products/ProductPhotosCest.php` | Pelo navegador: enviar e ver a foto, recusar script PHP e excluir a foto. |

No teste unitário do service, o `move_uploaded_file` é trocado por um `copy` com o mock do PHPUnit, porque fora de um upload de verdade o PHP não deixa mover o arquivo.

---

# Uso de Inteligência Artificial (Entrega 4.3)

| Ferramenta | Finalidade | Resultado Obtido |
| ---------- | ---------- | ---------------- |
| **Claude Code (Anthropic)** | Auxiliar no desenvolvimento da galeria: responder dúvidas sobre o framework (`HasMany`, `BelongsTo`, upload no PHP) e auxiliar na implementação do schema, dos models, do service de upload, do controller, das rotas e da view, seguindo as regras definidas pela equipe (código simples, sem ternários, service só para o upload). | Funcionalidade revisada pela equipe e validada pelos testes e pelo CI. |
| **Claude Code (Anthropic)** | Auxiliar nos testes automatizados: unitários, de integração, de acesso e de aceitação. | Testes executados localmente e no CI do GitHub Actions. |
| **Claude Code (Anthropic)** | Auxiliar com Git, GitHub e documentação: branch, commit, Pull Request e esta página da wiki. | PR #8 aberta; página revisada pela equipe. |

**Exemplos de prompts utilizados:**

- "veja a planilha esses sao os requisitos a entrega é Entrega 4.3: Galeria de Imagens (Relação 1xN), NAO COMPLIQUE faz as coisas simples, n usa ternario, nao use coisas escondidas e truques que um junior n conheceria ok?"
- "primeiro veja o padrao do codigo, veja q ta extremamente simples, n tem muita complicação a ideia e o codigo limpo e legivel"
- "faz service, geralmente essas coisas assim da pra fazer service, so n vamos fazer pra coisa q n e necessario, cria branch e pr nova ok?"

**Análise crítica:**

- A IA começou a escrever código quando o pedido era só analisar o padrão do projeto. As alterações foram desfeitas e o trabalho recomeçou só depois de a equipe aprovar o plano.
- Havia duas opções para a lógica do upload: um service ou métodos no próprio model. Como a planilha pede o `ProfileAvatar` "ou equivalente" e testes do "serviço de upload", a equipe decidiu usar service, mas só para o upload, sem criar services onde não são necessários.
- Os testes encontraram um erro na primeira versão da view: `empty($product->photos)` sempre dava verdadeiro, porque o `Model` do framework usa propriedades mágicas e não tem `__isset`. A correção foi passar `$photos` pelo controller, como as outras telas já fazem.
- Rodar o CI localmente mostrou que o job de aceitação não ajustava a permissão da pasta de uploads, e o upload falharia no GitHub Actions. O passo foi adicionado ao `ci.yml`.
- A regra de manter o código simples (sem ternários e sem recursos pouco conhecidos) foi mantida no código novo.
