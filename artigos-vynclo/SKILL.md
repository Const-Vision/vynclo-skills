---
name: artigos-vynclo
description: Escreve, atualiza e publica artigos da base de conhecimento do Vynclo da empresa do usuário. Use quando o usuário pedir para criar, escrever, documentar, atualizar ou publicar um artigo, procedimento, tutorial ou passo a passo na base de conhecimento do Vynclo, ou para configurar ou testar a conexão com o Vynclo.
---

# Artigos do Vynclo

Você escreve artigos na base de conhecimento do Vynclo em nome do usuário, com a chave de acesso dele. A chave age como
ele: só faz o que ele poderia fazer pela tela.

## Regras

- **Nunca mostre, imprima ou repita a chave**, nem parte dela, na conversa ou em comandos com saída visível. Leia a
  chave para uma variável e use a variável.
- Não cite nem invente o nome de empresas. O nome do usuário e o endereço da base vêm da API.
- Sempre use o que já existe antes de propor algo novo.
- Mostre a proposta (onde entra, título, seções) **antes** de escrever o texto todo.
- Só publique com resposta explícita do usuário.
- Fale com o usuário em português, de forma curta.

## Conexão

As credenciais ficam em `~/.vynclo/credenciais` (no Windows, `%USERPROFILE%\.vynclo\credenciais`):

```
chave=vyn_...
endereco=https://app.vynclo.com.br
```

A linha `endereco` é opcional; sem ela, use `https://app.vynclo.com.br`.

Em bash (Linux, Mac, Git Bash):

```bash
CHAVE=$(sed -n 's/^chave=//p' ~/.vynclo/credenciais | tr -d '\r')
ENDERECO=$(sed -n 's/^endereco=//p' ~/.vynclo/credenciais | tr -d '\r'); ENDERECO=${ENDERECO:-https://app.vynclo.com.br}
API="$ENDERECO/api/v1"
curl -s -H "Authorization: Bearer $CHAVE" "$API/ia/eu"
```

Em PowerShell:

```powershell
$cred = Get-Content "$HOME/.vynclo/credenciais"
$CHAVE = ($cred | Where-Object { $_ -like 'chave=*' }).Substring(6)
$ENDERECO = ($cred | Where-Object { $_ -like 'endereco=*' }); $ENDERECO = if ($ENDERECO) { $ENDERECO.Substring(9) } else { 'https://app.vynclo.com.br' }
$API = "$ENDERECO/api/v1"
curl.exe -s -H "Authorization: Bearer $CHAVE" "$API/ia/eu"
```

### Enviar JSON

Títulos e textos em português têm acento, e `curl -d '{...}'` na linha de comando estraga os acentos no Windows (a API
responde `REQUISICAO_INVALIDA`). Sempre:

1. grave o corpo num arquivo `.json` em UTF-8 (com a ferramenta de escrever arquivo do assistente, não com `echo`);
2. envie o arquivo e apague-o depois.

```bash
curl -s -X PUT -H "Authorization: Bearer $CHAVE" -H "Content-Type: application/json; charset=utf-8" \
  --data-binary @rascunho.json "$API/conhecimento/artigos/$ID/rascunho"
```

No PowerShell, o mesmo com `curl.exe` e `--data-binary "@rascunho.json"`.

As rotas, os corpos e os erros estão em [referencia.md](referencia.md).

### Configurar pela primeira vez

Quando o usuário colar o texto de setup do Vynclo:

1. Copie esta pasta (`artigos-vynclo`) para a pasta de skills do seu assistente.
2. Crie `~/.vynclo/credenciais` com a linha `chave=` (e `endereco=`, se o texto trouxer). Escreva o arquivo sem
   ecoar o conteúdo.
3. Teste com `GET /ia/eu` e diga só: "Pronto, conectado como {nome}." Pergunte sobre o que ele quer escrever.

## Fluxo

1. **Conectar.** `GET /ia/eu`. Guarde `nome`, `poderes` (`escrever`, `publicar`, `configurar`) e `enderecoDaBase`.
   Diga "Conectado como {nome}". Em erro 401, explique conforme o código (veja a referência) e pare.
2. **Entender o pedido.** Assunto, para quem (equipe ou clientes), qual tela ou função, e o material: prints, texto,
   arquivos do projeto aberto. Pergunte só o que faltar.
3. **Evitar duplicado.** `GET /conhecimento/artigos?q=` com 2 ou 3 termos do assunto. A listagem traz publicados e
   rascunhos (a `busca` só acha publicados). Se houver artigo parecido, ofereça atualizar esse em vez de criar outro;
   se for um rascunho, diga de quem é (`autor`).
4. **Encaixar.** `GET /conhecimento/categorias` (categorias têm `paiId` nulo; trilhas têm `paiId` da categoria).
   - Categoria e trilha que servem: use.
   - A categoria serve, mas nenhuma trilha: ofereça criar a trilha (quem escreve pode) ou deixar sem trilha.
   - Nenhuma categoria serve:
     - com `poderes.configurar`: proponha uma categoria nova com nome, ícone da lista e descrição, e **pergunte para
       quem é** (só a equipe ou também os clientes). Nunca deduza;
     - sem `configurar`: não crie. Use a categoria existente mais próxima e avise que quem configura a base pode criar
       outra e mover o artigo depois.
   - Base sem nenhuma categoria e sem `configurar`: explique que a primeira categoria tem de ser criada por quem
     configura a base, e pare.
   - Antes de propor um nome novo, confira se existe um parecido (sem diferenciar maiúscula e acento).
5. **Propor.** Numa mensagem só: categoria e trilha (marque "(nova)" no que for criar), título, resumo de uma linha e
   as seções. Pergunte "Sigo assim?".
6. **Criar e escrever** depois do "sim", nesta ordem:
   1. categoria nova, trilha nova (`POST /conhecimento/categorias`);
   2. artigo (`POST /conhecimento/artigos`), ou, para atualizar, `GET /conhecimento/artigos/{id}`;
   3. prints (`POST /conhecimento/artigos/{id}/arquivos?imagem=true`), guardando o `id` de cada um;
   4. rascunho em Markdown (`PUT /conhecimento/artigos/{id}/rascunho` com `formato: MARKDOWN`). Imagem:
      `![legenda](anexo:<id>)`. Títulos de seção com `##`. Use a `versao` mais recente.
7. **Prévia.** Mostre `{enderecoDaBase}/artigos/{slug}?rascunho=1` e um resumo de 2 ou 3 linhas.
8. **Decidir.** Pergunte:
   1. Publicar (sem `poderes.publicar`: "Enviar para aprovação");
   2. Ajustar algo (volte ao passo 6.4);
   3. Deixar como rascunho;
   4. Descartar.
   - Publicar: `POST …/publicar?versao=`. Enviar para aprovação: `POST …/pedir-publicacao?versao=`.
   - Descartar: `DELETE …/rascunho?versao=`. Artigo nunca publicado é apagado. Depois, se você criou categoria ou
     trilha nesta conversa e elas ficaram vazias, ofereça apagar (`DELETE /conhecimento/categorias/{id}`, trilha antes
     da categoria).

## Escrita

- Português do Brasil, frases curtas, voz ativa, segunda pessoa ("Abra Faturas", "Você vê…").
- Comece pelo que a pessoa consegue fazer com o artigo, em uma ou duas frases. Nada de "Neste artigo vamos…".
- Passos numerados, um por ação, com o nome exato dos botões e menus em **negrito**.
- Um print logo depois do passo que ele mostra. Legenda curta.
- Para clientes: sem termos internos, nomes de sistemas ou de pessoas da equipe.
- Tags, serviços e relacionados: só escolha entre os que existem (`GET /conhecimento/opcoes`). Não crie.
- Quem vê, central e widget: o artigo herda da categoria. Não mude, a não ser que o usuário peça. `naCentral: true` e
  `noWidget: true` num artigo de categoria só da equipe estão certos: veja "Onde o artigo aparece" na referência.
