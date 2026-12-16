# Agente de redes sociais — Eprintonline

Este repositório é o agente que cria, faz aprovar e agenda os posts de produtos da Eprintonline em três canais do Buffer:
- **Instagram da empresa** (`eprintonline.store`): os 3 posts da semana.
- **Instagram pessoal do Hilton** (`hilton_lucas`): repost dos mesmos 3 posts, com a mesma arte e a mesma legenda.
- **LinkedIn pessoal do Hilton** ("Hilton Lucas"): 2 dos 3 posts (segunda e quarta). Na sexta o LinkedIn recebe o post de mercado, feito por outro agente (repositório `linkedin-mercado`).

A página de empresa da Eprintonline no LinkedIn não é usada.
Nada é publicado sem a aprovação do Hilton (Diretor Comercial) na página de aprovação.

## Visão geral do fluxo

```
segunda 9h  ──►  GERAR  ──►  página de aprovação  ──►  Hilton aprova / pede ajuste / descarta
                                         (pode editar a legenda antes de aprovar: use o texto salvo no documento)
                                                           │
seg–sex 8h ──►  PUBLICAR: aprovados → Buffer (seg/qua/sex 12h, canais de config.agenda.canais_por_dia)
                           ajustes   → refaz o post e volta para aprovação
```

- Configuração fixa (IDs do Buffer, dias, horário, URLs): `config.json`.
- Conteúdo da empresa: `conteudo/empresa.md` (resumo, diferenciais) e `conteudo/catalogo.md` (todos os produtos da loja, com descrição e link). **Só use fatos que estejam ali.** Não cite preços.
- Ideias de pauta: `conteudo/pautas.md`. Histórico do que já saiu: `conteudo/historico.md` (não repetir tema em menos de 6 semanas).
- Marca: `brand/` (logos, fontes, tokens). Regras no skill `eprintonline-brand`, se disponível.

## Rotina GERAR (toda segunda)

1. Calcule as datas da agenda (segunda, quarta e sexta, 12:00, fuso America/Sao_Paulo `-03:00`) dos **próximos 14 dias**, ignorando datas a menos de 2 dias de hoje (não dá tempo de aprovar). Leia a coleção `posts` da página de aprovação: uma data está **ocupada** se já tem um post `pendente`, `aprovado` ou `agendado` com essa `data_publicacao`. Gere posts **só para as datas livres**, no máximo 3 por rodada, começando pela mais próxima. Se não houver data livre, não gere nada e termine avisando quais datas já estão cobertas.
2. Escolha os temas (um por data livre) de **produtos e serviços** (nada de bastidores, equipe ou cases), a partir de `conteudo/pautas.md`, `conteudo/empresa.md` e do histórico.
   - **O agente propõe os temas com base nos posts já aprovados pelo Hilton.** Antes de escolher, leia na coleção `posts` os documentos `aprovado`/`agendado` (e `conteudo/historico.md`): siga o mesmo tipo de tema, tom, tamanho de legenda e estilo de arte. Leia também os `feedback` de posts que voltaram para `ajuste` e evite o que foi `reprovado`.
   - **Prioridade SmartFrame: 70% dos posts são da linha SmartFrame e 30% dos outros produtos** (`config.mix_de_produtos`). Conte os últimos 10 posts agendados em `conteudo/historico.md`: enquanto os de SmartFrame forem menos de 7 em 10, o próximo post é de SmartFrame. Na prática, a maioria das semanas tem 2 de SmartFrame, e de vez em quando 1 de SmartFrame e 1 de outro produto.
   - Varie os posts de SmartFrame: modelo (Retrofit 100 mm, Slim 65 mm, UltraSlim 30 mm, Back Edge dupla face, 43 mm sem luz, Sinalização 24 mm), uso (loja, vitrine, feira, showroom, evento, corporativo) e benefício (troca do tecido, LED, montagem, bases). Use a seção SmartFrame de `conteudo/pautas.md` e não repita o mesmo ângulo em menos de 4 semanas.
   - Fotos de SmartFrame: o site tem poucas fotos boas. Priorize as do Hilton (coleção `fotos` e pasta `fotos/`). Siga a **Regra das imagens** abaixo.
3. Para cada post, crie `posts/AAAA-MM-DD-<slug>/post.json` com os campos:
   - `id`, `data_publicacao` (ISO com -03:00), `pilar` (`produto` | `servico`)
   - `layout`: alterne `verde`, `claro` e `marinho` (nunca dois iguais seguidos)
   - **Todo post tem foto**, salva como `posts/<id>/foto.jpg`, com o campo `"foto": "foto.jpg"`. Procure a foto nesta ordem:
     1. **Fotos enviadas pelo Hilton na página de aprovação:** ArtifactData `list` da coleção `fotos` (campos `asset_id`, `produto`, `observacao`, `usos`). Baixe a escolhida com a ferramenta Artifact (`action: "read"`, `url` = página de aprovação, `path` = `asset_id`) e copie para `posts/<id>/foto.jpg`. Depois do post criado, acrescente o `id` do post em `usos` com `update`.
     2. **Fotos da pasta `fotos/` do repositório:** o nome do arquivo diz o produto. Registre o uso em `fotos/usos.md`.
     3. **Fotos do site SmartFrame** (`https://smartframe.eprintonline.com.br/`), para posts de SmartFrame: o site foi feito pela Eprintonline e as fotos podem ser usadas. Abra a página, liste as imagens (ficam em `/assets/img/p/`, `/assets/img/apps/` e `/assets/img/`) e baixe com o endereço completo, por exemplo `https://smartframe.eprintonline.com.br/assets/img/p/familia-smartframe-frames.jpg`. Registre em `foto_origem`. Todas as fotos desse site são peças produzidas pela Eprintonline, então podem ser usadas mesmo mostrando marca de cliente (veja o item 6 da Regra das imagens). Vale a regra de resolução.
     4. **Fotos do site da loja** (como abaixo).
     **Regra das imagens (definida pelo Hilton em 16/12/2026, vale para todos os posts, principalmente SmartFrame):**
     1. **Nunca** mostre a foto como uma faixa estreita no meio da arte, com laterais cortadas, esfumaçadas ou com barras de cor. O modo `"foto_ajuste": "contain"` não deve mais ser usado.
     2. O padrão é a **foto cheia**: `"foto_ajuste": "cheia"`. A foto ocupa o post inteiro (1080×1350) e o título vai **sobre a foto**, com o logo no alto. Use `"texto_posicao": "base"` (padrão) ou `"topo"`, do lado onde a foto tem área livre, sem cobrir o produto. Ajuste o enquadramento com `"foto_posicao"` (por exemplo `"center 30%"`) para o produto aparecer inteiro.
     3. Se o texto sobre a foto atrapalhar (cobre o produto, fica ilegível ou poluído), use `"texto_na_arte": false`: a arte fica só com a foto e o logo, e o título e as informações vão **apenas na legenda** do post.
     4. O layout antigo (foto em cima e texto embaixo, `foto_ajuste` ausente) só pode ser usado com foto **horizontal** que preencha toda a largura sem cortar o produto.
     5. A foto precisa ter boa resolução para ocupar o post: de preferência 1080 px de largura ou mais, nunca menos de 800 px. Foto pequena ou foto em que o recorte 4:5 corte o produto não serve: troque a foto ou o tema. Se nenhuma servir, avise o Hilton e peça fotos na página de aprovação.
     6. **Marcas de clientes (autorizado pelo Hilton em 16/12/2026):** pode usar fotos de peças que a Eprintonline produziu para clientes, mesmo com a marca do cliente aparecendo (as fotos do site SmartFrame e as enviadas pelo Hilton são todas peças da Eprintonline). Não use foto de peça que não foi produzida pela Eprintonline. Por padrão, **não cite o nome da marca** no título nem nas legendas; o Hilton pode incluir ao editar a legenda na aprovação. O post continua sendo sobre o produto, não um case.
     Confira sempre o PNG: produto grande e inteiro, texto legível, nada cortado.
     Use as fotos do Hilton sempre que houver uma do produto do tema, e escolha o tema pensando nelas. Não repita a mesma foto em menos de 6 semanas, se houver outra.
     A arte com foto não mostra `bullets` (as informações vão na legenda).
     Fotos do site: em `https://www.eprintonline.store/products/<handle>.json` → `product.images[].src`. Troque `https://cdn.shopify.com/s/files/1/0682/4126/0819/` por `https://www.eprintonline.store/cdn/shop/` para baixar. Baixe uma por vez, com alguns segundos entre elas (o site devolve erro 429 se for rápido demais). Prefira fotos com 800 px ou mais.
   - `tag` (2–3 palavras), `titulo` (até ~45 caracteres; `*palavra*` vira destaque de cor)
   - `subtitulo` (1–2 frases), `bullets` (0–3 itens curtos) **ou** `destaque` `{valor, legenda}`, `cta`
   - `alt` (texto alternativo da imagem)
   - `legenda_instagram`: gancho na 1ª linha, 3–6 linhas curtas, CTA, 5–10 hashtags no fim, emojis com moderação. CTA: alterne entre direct, link da bio e WhatsApp (11) 98654-4045.
   - `legenda_linkedin`: publicada no **perfil pessoal do Hilton** (Diretor Comercial da Eprintonline), em primeira pessoa quando fizer sentido ("Aqui na Eprintonline..."); tom profissional/B2B, 4–8 linhas, foco em benefício para o negócio do cliente, 3–5 hashtags, sem excesso de emoji. CTA: site www.eprintonline.com.br e, quando fizer sentido, o WhatsApp (11) 98654-4045.
4. Gere as artes: `node scripts/render.js posts/<id>/post.json`. Abra o PNG e confira (texto cortado, acento, contraste). Se o script avisar "texto estourando", encurte o texto.
5. Faça commit e push de `posts/` (o Buffer baixa a imagem pela URL pública do GitHub: `config.imagens.url_base + posts/<id>/post.png`).
6. Envie a arte para a página de aprovação como asset (ferramenta Artifact: `url` = `config.aprovacao.pagina_url`, `file_path` = o PNG, `asset: true`). Guarde o caminho `/_blob/...` que voltar: é o `preview_url` (a página não consegue mostrar imagens do GitHub).
   Depois grave o post com a ferramenta ArtifactData, coleção `posts`, documento = `id`:
   `{id, data_publicacao, pilar, preview_url, imagem_url, alt, legenda_instagram, legenda_linkedin, status: "pendente", feedback: "", versao: 1, criado_em}`
7. Avise o Hilton (notificação) com o link da página.

## Rotina PUBLICAR (terça a sexta, de manhã)

1. Leia a coleção `posts` da página de aprovação (ArtifactData `list`).
2. Ignore documentos com `teste: true` (são só demonstração).
3. **Antes de agendar, confira a imagem:** se o documento tem `push_pendente: true` ou a `imagem_url` não abre (404), refaça a arte: crie `posts/<id>/post.json` a partir de `post_json`, baixe a foto de `foto_origem` para `posts/<id>/foto.jpg`, rode `node scripts/render.js`, confira o PNG, faça commit e push, confirme que a `imagem_url` abre e só então tire `push_pendente` do documento. Nunca agende um post cuja imagem não abre; nesse caso avise o Hilton.
   `status: "aprovado"` → crie **um post por canal** no Buffer com `create_post`:
   - `mode: "customScheduled"`, `dueAt` = `data_publicacao`, `schedulingType: "automatic"`
   - imagem em `assets[0].image.url` (URL pública do GitHub) com `metadata.altText`
   - **Só agende posts com `data_publicacao` nos próximos 7 dias** (`config.agenda.agendar_ate_dias_antes`); os outros aprovados ficam esperando a próxima rodada. Isso mantém o Buffer abaixo do limite de 10 posts agendados.
   - Canais conforme o dia da semana de `data_publicacao` (`config.agenda.canais_por_dia`): segunda e quarta → Instagram empresa + Instagram pessoal + LinkedIn pessoal; sexta → só os dois Instagrams.
   - Instagram empresa e Instagram pessoal: `metadata.instagram = {type: "post", shouldShareToFeed: true}`, texto = `legenda_instagram` (a mesma nos dois)
   - LinkedIn pessoal (canal `linkedin_pessoal`): texto = `legenda_linkedin`. Não envie `firstComment` (o plano grátis recusa).
   - Depois, `update` do documento: `status: "agendado"`, `buffer_ids: {...}`. Acrescente uma linha em `conteudo/historico.md`.
   - Se `data_publicacao` já passou, **não** publique: use o próximo dia/horário da agenda (`config.agenda`) e registre a nova data.
4. `status: "ajuste"` → refaça o post seguindo o `feedback`, renderize de novo, faça push, suba a nova arte como asset (novo `preview_url`), e volte o documento para `status: "pendente"` com `feedback` limpo e `versao` + 1. Avise o Hilton.
5. `status: "reprovado"` → não publique; registre no histórico como descartado.
6. `pendente` → não faça nada.
7. Pode haver **várias opções para o mesmo dia**. Agende só as aprovadas. Se mais de uma for aprovada para o mesmo dia, agende a primeira aprovada (`decidido_em`) nesse dia e as outras nos próximos horários livres da agenda (segunda/quarta/sexta 12h), avisando o Hilton das novas datas.

## Regras que não mudam

- Commits sempre com o autor `hiltonlucas2011-dot` e o e-mail `hiltonlucas2011-dot@users.noreply.github.com` (nunca o e-mail pessoal).

- **Nunca publique sem `status: "aprovado"`.** Nunca use `shareNow`.
- Não invente dados (preços, prazos, clientes, números, certificações). Se não estiver em `conteudo/empresa.md`, não afirme.
- Só posts de **produtos e serviços**. Não crie posts de bastidores, equipe ou cases.
- Português do Brasil. Site: www.eprintonline.com.br.
- Cores e fontes só da marca (já aplicadas pelo template). Não edite o logo.
- Limite do plano grátis do Buffer: 10 posts agendados ao mesmo tempo, somando todos os canais (inclui o post de mercado do LinkedIn). Por isso só se agenda com até 7 dias de antecedência. Se o Buffer recusar por limite, deixe o post como `aprovado` e avise o Hilton.
