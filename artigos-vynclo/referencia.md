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
{ "id", "slug", "numero", "categoriaId", "trilhaId", "situacao", "versao",
  "publicada": { "titulo", "resumo", "conteudo" } | null,
  "emEdicao": { "titulo", "resumo", "conteudo" } | null,
  "anexos": [...], "poderes": { ... }, "publicacaoPedidaEm": null }
```

`GET /conhecimento/artigos/{id}` → o mesmo formato. Use sempre a `versao` mais recente nas próximas chamadas.

`PATCH /conhecimento/artigos/{id}` troca a configuração inteira (categoria, trilha, quem vê, tags, relacionados). Leia o
artigo antes e mande todos os campos, mudando só o necessário:

```json
{ "versao", "categoriaId", "trilhaId", "posicao": null, "quemVeProprio", "restricoes", "naCentral", "noWidget",
  "naSugestao", "avaliacaoLigada", "tags": ["<id>"], "servicos": ["<id>"], "relacionados": ["<id>"] }
```

Em `tags`, `servicos` e `relacionados` vão só os ids (o artigo lido traz objetos `{id, nome}`).

## Prints

`POST /conhecimento/artigos/{id}/arquivos?imagem=true` (multipart, campo `arquivo`) → `{ "id", "nome", "tipoMime", "tamanhoBytes" }`

```bash
curl -s -H "Authorization: Bearer $CHAVE" -F "arquivo=@/caminho/tela.png" "$API/conhecimento/artigos/$ID/arquivos?imagem=true"
```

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
| `VALIDACAO` (400) | Corrija o campo indicado (título até 160 caracteres, resumo até 400, conteúdo até 1 milhão de caracteres). |
| `CATEGORIA_COM_ARTIGOS` (422) | Não dá para apagar: a categoria ou trilha ainda tem artigo. |
| `ARTIGO_IMAGEM_INVALIDA`, `TIPO_DE_ARQUIVO_BLOQUEADO` (422) | Esse arquivo não pode ser enviado. Use PNG, JPG ou WEBP para prints. |
| 404 | O artigo ou a categoria não existe ou você não vê. Busque de novo. |
