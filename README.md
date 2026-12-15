# Catálogo Promo Lavras

Site estático: uma página (`index.html`) que lê os produtos de `produtos.json` e as fotos da pasta `img/`.
Não tem build, banco de dados nem servidor próprio.

```
catalogo/
  index.html      a página (não precisa mexer)
  produtos.json   os produtos e os dados da loja (é aqui que você edita)
  img/            uma foto por produto (JPG, de preferência até 800 px)
```

## Como editar os produtos

Abra `produtos.json` em qualquer editor de texto (no GitHub dá para editar direto pelo site, no lápis).
Cada produto é um bloco assim:

```json
{
  "id": "02-parafusadeira-menegotti",
  "nome": "Parafusadeira Menegotti 12V",
  "detalhe": "Bateria de lítio + carregador bivolt",
  "nicho": "Ferramentas",
  "preco": 120,
  "preco_internet": 184.9,
  "estoque": 1,
  "foto": "img/02-parafusadeira-menegotti.jpg",
  "palavras": ["parafusadeira", "furadeira", "menegotti"],
  "vendido": false
}
```

- **Mudar preço:** troque o número em `preco`. Use ponto para centavos (`49.9`), sem `R$`.
- **Preço na internet:** número em `preco_internet`, ou `null` para não mostrar. Só aparece se for maior que o preço Promo.
- **Vendeu:** mude `"vendido": false` para `"vendido": true`. O produto some do catálogo (e você pode voltar depois).
- **Estoque:** `1` mostra "Última unidade"; `2` ou mais mostra "Últimas N unidades"; `0` deixa a foto em preto e branco, mostra "Sem estoque" e o botão vira "Avise-me quando chegar" (também abre o WhatsApp).
- **Nicho:** qualquer texto. Os botões de filtro são criados sozinhos a partir dos nichos usados.
- **Palavras:** termos extras para a busca (apelidos, marca, uso). A busca ignora acentos.
- **Produto novo:** copie um bloco inteiro, cole depois de outro, troque os dados e o `id`, e coloque a foto em `img/`.
  Separe os blocos por vírgula e não deixe vírgula depois do último.
- **Ordem "Destaques":** é a ordem dos blocos no arquivo. Ponha no topo o que quer mostrar primeiro.

Os dados da loja (WhatsApp, Instagram, frase de entrega) ficam no bloco `"loja"` no começo do arquivo.

Se o catálogo aparecer vazio depois de uma edição, quase sempre é vírgula ou aspas faltando.
Cole o arquivo em https://jsonlint.com para achar a linha.

## Ver no computador antes de publicar

Abrir o `index.html` direto (duplo clique) não carrega os produtos, porque o navegador bloqueia a leitura do JSON.
Na pasta `catalogo`, rode:

```
python -m http.server 8000
```

e abra http://localhost:8000

## Publicar no Render (site estático)

1. Coloque o conteúdo da pasta `catalogo` num repositório do GitHub (pode ser na raiz do repositório).
2. No Render: **New > Static Site** e escolha o repositório.
3. Configure:
   - **Build Command:** deixe vazio
   - **Publish Directory:** `.` (ou `catalogo` se a pasta ficar dentro do repositório)
4. Crie o site. O endereço sai como `https://nome-que-voce-escolher.onrender.com`.

Toda vez que você salvar uma mudança no GitHub (preço, vendido, produto novo), o Render publica de novo sozinho em um ou dois minutos.
Site estático no Render é gratuito e não "dorme" como os serviços web.

Depois é só colocar o link na bio do Instagram.
