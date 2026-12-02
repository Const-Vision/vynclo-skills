# Referência da API usada pela skill

Base: `{endereco}/api/v1`. Toda requisição leva `Authorization: Bearer {chave}`. Corpo e resposta em JSON, menos o
envio de arquivo (multipart). Datas em ISO 8601.

## Quem sou eu

`GET /ia/eu`

```json
{ "nome": "Fulano", "poderes": { "escrever": true, "publicar": false, "configurar": false },
  "enderecoDaBase": "https://app.vynclo.com.br/<empresa>/ajuda/base-de-conhecimento" }
```

## Busca

`GET /conhecimento/busca?q={termos}` → artigos publicados que o usuário vê:
`[{ "id", "slug", "titulo", "resumo", "trecho", "categoria", "trilha" }]`

## Artigos da base (publicados e rascunhos)

`GET /conhecimento/artigos?q={termos}&aba={aba}&categoriaId={id}&pagina=0&tamanho=50`. Todos os parâmetros são
opcionais. `aba`: `TODOS` (padrão), `PUBLICADOS`, `RASCUNHOS`, `SUSPENSOS`. O `tamanho` vai até 100.

```json
{ "itens": [{ "id", "slug", "numero", "titulo", "resumo", "categoriaId", "categoria", "trilhaId", "trilha",
              "situacao", "rascunho", "quemVe", "atualizadoEm", "autor", "acessos" }],
  "total": 12, "porAba": { "TODOS": 12, "PUBLICADOS": 9, "RASCUNHOS": 3, "SUSPENSOS": 0 } }
```

`rascunho: true` quer dizer que o artigo tem alteração ainda não publicada (artigo novo ou publicado com edição por
cima).

## Opções

`GET /conhecimento/opcoes` → `{ "tags": [{id, nome}], "servicos": [...], "artigos": [{id, slug, titulo}], ... }`

## Categorias e trilhas

`GET /conhecimento/categorias` →
`[{ "id", "paiId", "nome", "slug", "descricao", "icone", "ordem", "quemVe", "naCentral", "noWidget", "artigos", "versao" }]`

- `paiId` nulo: categoria. `paiId` preenchido: trilha dessa categoria.
- `quemVe`: `EQUIPE` (só a equipe), `CLIENTES` (clientes com login), `PUBLICO` (qualquer pessoa).

`POST /conhecimento/categorias`

Categoria (precisa de `poderes.configurar`):

```json
{ "paiId": null, "nome": "Integrações", "descricao": "Como ligar o sistema a bancos e outros serviços",
  "icone": "pi-cog", "quemVe": "EQUIPE", "restricoes": [], "naCentral": false, "noWidget": false }
```

Para clientes: `quemVe` `CLIENTES` ou `PUBLICO`, `naCentral: true`; `noWidget: true` só com `PUBLICO`.

Ícones aceitos: `pi-folder`, `pi-book`, `pi-question-circle`, `pi-cog`, `pi-wrench`, `pi-wallet`, `pi-credit-card`,
`pi-file`, `pi-users`, `pi-user`, `pi-shield`, `pi-key`, `pi-desktop`, `pi-mobile`, `pi-globe`, `pi-envelope`,
`pi-comments`, `pi-chart-bar`, `pi-box`, `pi-calendar`.

Trilha (quem escreve pode). Mande todos os campos, mesmo os que a trilha não usa:

```json
{ "paiId": "<id da categoria>", "nome": "Bancos", "descricao": null, "icone": null, "quemVe": null,
  "restricoes": [], "naCentral": false, "noWidget": false }
```

`DELETE /conhecimento/categorias/{id}` → recusa com `CATEGORIA_COM_ARTIGOS` se tiver artigo ou trilha.

## Artigo

`POST /conhecimento/artigos` `{ "categoriaId": "…", "trilhaId": null, "titulo": "…" }` → artigo para editar:

```json
{ "id", "slug", "numero", "categoriaId", "trilhaId", "ordem", "situacao", "versao", "publicadoEm",
  "publicada": { "titulo", "resumo", "conteudo" } | null,
  "emEdicao": { "titulo", "resumo", "conteudo" } | null,
  "quemVeProprio": null, "restricoes": [], "quemVeDaCategoria": "EQUIPE", "restricoesDaCategoria": [],
  "categoriaNaCentral": false, "categoriaNoWidget": false,
  "naCentral": true, "noWidget": true, "naSugestao": true, "avaliacaoLigada": true,
  "tags": [{ "id", "nome" }], "servicos": [{ "id", "nome" }], "relacionados": [{ "id", "slug", "titulo" }],
  "anexos": [], "poderes": { ... }, "publicacaoPedidaEm": null }
```

`GET /conhecimento/artigos/{id}` → o mesmo formato. Use sempre a `versao` mais recente nas próximas chamadas.

### Onde o artigo aparece

- `quemVeProprio` nulo: o artigo herda quem vê da categoria (`quemVeDaCategoria`). Preenchido, ele só pode restringir
  mais do que a categoria.
- `naCentral` e `noWidget` do artigo são uma segunda chave: o artigo só aparece na central ou no widget
  quando a categoria também aparece (`categoriaNaCentral`, `categoriaNoWidget`) e quem vê permite. O padrão é `true`,
  que quer dizer "segue a categoria". Num artigo de categoria só da equipe, `true` não o põe na central. Não corrija.

### Mudar a configuração

`PATCH /conhecimento/artigos/{id}`. Leia o artigo antes e mande o corpo a partir do que veio, mudando só o necessário:

```json
{ "versao", "categoriaId", "trilhaId", "posicao": null, "quemVeProprio", "restricoes", "naCentral", "noWidget",
  "naSugestao", "avaliacaoLigada", "tags": ["<id>"], "servicos": ["<id>"], "relacionados": ["<id>"] }
```

- Obrigatórios: `versao`, `categoriaId` e os quatro booleanos. Sem um booleano, a API responde
  `REQUISICAO_INVALIDA`.
- `trilhaId` e `quemVeProprio` sempre vão: `null` quer dizer "sem trilha" e "herda da categoria". Copie do artigo lido.
- `tags`, `servicos`, `relacionados` e `restricoes`: se ficarem de fora, o artigo mantém os atuais. Mandar `[]` limpa.
  `tags`, `servicos` e `relacionados` levam só os ids (o artigo lido traz objetos); `restricoes` leva `{ "tipo", "id" }`.

## Prints

`POST /conhecimento/artigos/{id}/arquivos?imagem=true` (multipart, campo `arquivo`) → `{ "id", "nome", "tipoMime", "tamanhoBytes" }`

```bash
curl -s -H "Authorization: Bearer $CHAVE" -F "arquivo=@/caminho/tela.png" "$API/conhecimento/artigos/$ID/arquivos?imagem=true"
```

- Prints do texto não entram em `anexos` do artigo. Eles existem só pelo `anexo:<id>` no conteúdo. `anexos` lista os
  arquivos para baixar no fim do artigo, que a skill não usa.
- Print enviado por engano: basta não usar no conteúdo. Ele não aparece para ninguém e não tem rota para apagar (as
  revisões antigas podem usar o print). Não tente o `DELETE …/arquivos/{id}`, que é só para os anexos de baixar.
- Guarde o `id` de cada print que enviar. Não há rota que liste os prints de um artigo.

## Rascunho

`PUT /conhecimento/artigos/{id}/rascunho`

```json
{ "versao": 3, "titulo": "Segunda via do boleto", "resumo": "Como emitir o boleto de novo pelo portal.",
  "conteudo": "Se o boleto venceu…\n\n## Entre em Faturas\n\n1. Abra **Faturas**.\n\n![Tela de faturas](anexo:<id>)",
  "formato": "MARKDOWN" }
```

Aceita títulos (`##`, `###`), listas, negrito, itálico, links, citações, código e tabelas. Imagem só por
`anexo:<id>` de um arquivo enviado para o mesmo artigo. Artigo publicado ganha rascunho por cima; a versão no ar
continua até publicar.

`DELETE /conhecimento/artigos/{id}/rascunho?versao=` → 200 com o artigo, ou 204 quando o artigo nunca foi publicado
(ele é apagado).

## Decidir

- `POST /conhecimento/artigos/{id}/publicar?versao=` (precisa de `poderes.publicar`)
- `POST /conhecimento/artigos/{id}/pedir-publicacao?versao=` (quem escreve e não publica)

## Prévia

`{enderecoDaBase}/artigos/{slug}?rascunho=1`

## Erros

Resposta de erro: `{ "status", "detail", "codigo" }`. Diga ao usuário, em uma frase:

| Código | O que dizer |
|---|---|
| `CHAVE_INVALIDA` | A chave não existe. Gere outra em Base de conhecimento › Escrever com IA. |
| `CHAVE_VENCIDA` | A chave venceu. Renove em Minha conta ou gere outra. |
| `CHAVE_REVOGADA` | A chave foi revogada. Gere outra em Base de conhecimento › Escrever com IA. |
| `CHAVE_SEM_EFEITO` | O acesso desta pessoa ao Vynclo não está ativo. |
| `CHAVE_SEM_ACESSO` | A chave só acessa a base de conhecimento. |
| `BASE_SEM_PERMISSAO` (403) | Isso precisa de uma permissão que você não tem na base (ex.: criar categoria é com quem configura a base; publicar é com quem publica). |
| `ARTIGO_VERSAO_DESATUALIZADA` (409) | Alguém mexeu no artigo pela tela. Leia de novo (`GET /conhecimento/artigos/{id}`), mostre a diferença e pergunte. |
| `MUITAS_TENTATIVAS` (429) | Muitos pedidos seguidos (ou muitas chaves erradas da mesma rede). Espere um minuto e tente de novo. |
| `REQUISICAO_INVALIDA` (400) | O corpo não foi entendido: JSON quebrado, acento estragado (envie por arquivo, veja "Enviar JSON" na skill) ou campo obrigatório faltando. Corrija e tente de novo, sem perguntar ao usuário. |
| `VALIDACAO` (400) | Corrija o campo indicado (título até 160 caracteres, resumo até 400, conteúdo até 1 milhão de caracteres). |
| `CATEGORIA_COM_ARTIGOS` (422) | Não dá para apagar: a categoria ou trilha ainda tem artigo. |
| `ARTIGO_IMAGEM_INVALIDA`, `TIPO_DE_ARQUIVO_BLOQUEADO` (422) | Esse arquivo não pode ser enviado. Use PNG, JPG ou WEBP para prints. |
| 404 | O artigo ou a categoria não existe ou você não vê. Busque de novo. |
