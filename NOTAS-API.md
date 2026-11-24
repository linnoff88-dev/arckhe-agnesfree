# Agnes AI â€” notas de API (documento vivo)

Registro do que a documentaÃ§Ã£o **promete** vs. o que foi **observado** em teste real.

- SessÃ£o 1: 2026-07-17 Â· ~70 chamadas reais Ã  API
- Fontes: [guia ARCKHÉ](https://linnoff88-dev.github.io/ Â· **doc oficial** https://wiki.agnes-ai.com/en/docs/agnes-image-21-flash
- Chave: `AGNES_API_KEY` em `.env` (gitignored). Base: `https://apihub.agnes-ai.com/v1`

**ConvenÃ§Ã£o:** ðŸ“˜ documentado, nÃ£o verificado Â· âœ… observado e confirmado Â· âš ï¸ observado e **contradiz** o documentado Â· âŒ **hipÃ³tese minha que caiu** Â· â“ nÃ£o testado

---

## 0. Leia isto primeiro â€” as 6 regras que valem dinheiro

1. **Prompts em INGLÃŠS.** NÃ£o por qualidade (empatada) â€” porque o **portuguÃªs apanha do filtro de conteÃºdo** e trava geraÃ§Ã£o legÃ­tima com HTTP 400.
2. **Sempre pedir `ONE SINGLE bushy tail`** em qualquer animal com cauda. Sem isso, pose frontal gera **duas caudas**.
3. **Retry com backoff Ã© obrigatÃ³rio.** ~34% das chamadas falham com 503; o retry recupera ~100%.
4. **Descritor de estilo sÃ³ com estÃ©tica.** Palavras como "fur", "expressive eyes", "children's book" **injetam personagens** em prompts de cenÃ¡rio.
5. **1K (32s) para volume.** 4K custa 153s e falha muito.
6. **Baixar o PNG imediatamente** â€” a URL Ã© temporÃ¡ria.

---

## 1. ParÃ¢metros â€” a forma correta (doc oficial + confirmado)

```bash
curl https://apihub.agnes-ai.com/v1/images/generations \
  -H "Authorization: Bearer $AGNES_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"agnes-image-2.1-flash","prompt":"...","size":"1K","ratio":"16:9",
       "extra_body":{"response_format":"url"}}'
```

| ParÃ¢metro | Tipo | Notas |
|---|---|---|
| `model` | string | `agnes-image-2.1-flash` |
| `prompt` | string | **em inglÃªs** (ver Â§4) |
| `size` | string | `1K`..`4K`. Aceita `1024x768` legado, mas normaliza |
| `ratio` | string | `1:1`,`3:4`,`4:3`,`16:9`,`9:16`,`2:3`,`3:2`,`21:9`. Default `1:1` |
| `image` | string[] | **sÃ³ dentro de `extra_body`** â€” img2img |
| `return_base64` | bool | t2i em base64 |
| `extra_body.response_format` | string | `url` \| `b64_json` âœ… funciona |

âš ï¸ **`response_format` no nÃ­vel raiz â†’ HTTP 400.** A doc avisa; confirmado.
âœ… **Params desconhecidos sÃ£o descartados em silÃªncio** (litellm `drop_params`) â€” **HTTP 200 nÃ£o prova que o parÃ¢metro foi usado**.

### âŒ NÃƒO existe
- **`seed`** â€” nÃ£o estÃ¡ na doc. (Meu teste foi inconclusivo: 503 + 422, nenhuma imagem. Mas a doc nÃ£o lista.)
- **LoRA / fine-tune** â€” nÃ£o Ã© plataforma de treino.

---

## 2. Custo, cota e limites

**NÃ£o hÃ¡ crÃ©ditos. ResoluÃ§Ã£o nÃ£o custa nada a mais.** US$ 0 em qualquer tamanho. âœ… `usage` volta sempre zerado.

### âš ï¸ NÃ£o existe comando de cota real
```bash
curl -s https://apihub.agnes-ai.com/v1/dashboard/billing/subscription -H "Authorization: Bearer $AGNES_API_KEY"
# {"soft_limit_usd":100000000,"hard_limit_usd":100000000,...}  <- valores de preenchimento (default one-api)
curl -s https://apihub.agnes-ai.com/v1/dashboard/billing/usage -H "Authorization: Bearer $AGNES_API_KEY"
# {"total_usage":0}  <- sempre 0, porque tudo Ã© grÃ¡tis. NÃ£o mede nada.
```
Servem sÃ³ como **teste de saÃºde da chave**. Rotas admin do one-api (`/api/user/self`, `/key/info`) â†’ 403 (WAF).
**O Ãºnico medidor real de saturaÃ§Ã£o Ã© a taxa de 503.**

### ðŸ“˜ Limites do plano gratuito (âš ï¸ NÃƒO confirmados â€” ver Â§3.1)
Texto 20 req/min Â· Imagens 1K 20/min Â· 2K 10/min Â· 3K-4K 1/min Â· VÃ­deo 1 req/min. Sem SLA.

### ðŸ“˜ Token Plans (preÃ§os de fonte da comunidade â€” confirmar no checkout)
Starter US$4 (1.5k texto/5h) Â· Plus US$10 (7.5k) Â· Pro US$50 (30k). Todos: 4.000 imagens/dia, 100 RPM 1K, 80 RPM 2K.
O pago compra **velocidade**, nÃ£o crÃ©ditos de imagem. ðŸ“˜ free e pago usam pools separados â“.

---

## 3. âš ï¸ ContradiÃ§Ãµes e âŒ hipÃ³teses derrubadas

### 3.1 âš ï¸ O limite de "1 img/min" em 3K/4K nÃ£o se manifestou
Duas chamadas 4K consecutivas: ambas aceitas. **Nenhum 429, nenhum header de quota.**
Amostra: 2. NÃ£o conclui "nÃ£o hÃ¡ limite" â€” sÃ³ que nÃ£o observei enforcement.

### 3.2 âš ï¸ O custo do 4K Ã© tempo e falha, nÃ£o cota
| Chamada | Resultado | Tempo |
|---|---|---|
| 4K (1Âª) | **HTTP 503** | 50s |
| 4K (2Âª) | 200 OK | **153s** |
| 1K | 200 OK | 32s |

4K real: 5248Ã—2944, **23 MB** âœ… (bate com a tabela). Mas 23 MB > 10 MB â‡’ **4K nÃ£o serve como referÃªncia** (Â§5).

### 3.3 âŒ "O modelo nÃ£o sabe fazer texto" â€” ERRADO, eu generalizei de 1 amostra ruim
- âœ… TÃ­tulo do conto: **"O ESQUILO QUE ENCONTROU SUU AMIGO VERDADEIRO"** â€” 1 erro sÃ³ (`SUU`/`SEU`), letra limpa.
- âœ… Placa: **"FLORESTA"** perfeito.
- âœ… Em EN, **"WELCOME TO THE FOREST"** apareceu **espontÃ¢neo** e legÃ­vel.
- âŒ O caso que me enganou era um dashboard com dezenas de rÃ³tulos minÃºsculos.

**Regra real: densidade, nÃ£o idioma.** Texto curto em letra grande âœ… Â· texto pequeno e denso âŒ.
**RevisÃ£o humana obrigatÃ³ria** â€” erros tipo `SUU` passam batido.

### 3.4 âŒ "castanhaâ†’muffin Ã© falha de traduÃ§Ã£o do PT" â€” HIPÃ“TESE MINHA, NÃƒO CONFIRMADA
Na matriz, "castanha" virou **cupcake em 7/10 estilos**. Apostei em erro de traduÃ§Ã£o.
**O teste PT/EN nÃ£o sustentou:** o PT entregou castanha correta.
**Erro de mÃ©todo meu:** escolhi o estilo Pixar pro teste â€” o Ãºnico que **jÃ¡ acertava em PT**. Testei no caso que nÃ£o podia falhar.
**CorrelaÃ§Ã£o real: ESTILO, nÃ£o idioma.** Acertam: Pixar, aquarela. Erram: realista, futurista, anime, desenho-2d, flat, Ã³leo, isomÃ©trico. â“ Causa aberta.

### 3.5 âŒ Meus scripts imprimiram 5 vereditos falsos â€” leia o erro cru, nÃ£o a conclusÃ£o
| Veredito falso | Realidade |
|---|---|
| "SEED FUNCIONA? NAO" | as 2 chamadas falharam (503/422). Nada foi provado |
| campos `image_url`/`init_image` "aceitos" | litellm **descartou** os params. HTTP 200 â‰  usado |
| "quebrou em n=2" (array) | era o teto de **10 MB/imagem** â€” a ref era a 4K de 23 MB |
| "quebrou em n=6" | foi **timeout meu de 300s**, nÃ£o limite da API |
| "MONTAGENS_OK" | ImageMagick nÃ£o existe na mÃ¡quina; `echo` rodou assim mesmo |

**PadrÃ£o: a mensagem de erro crua da API sempre estava certa; a conclusÃ£o automÃ¡tica, errada.**

---

## 4. âš ï¸ Idioma do prompt: use INGLÃŠS

| Idioma | Chamadas | Falhas/retries |
|---|---|---|
| PortuguÃªs | 5 | **9** (1 abandonado) |
| InglÃªs | 5 | **0** |

**O motivo decisivo â€” o filtro de conteÃºdo:**
- PT "um esquilo usando um galho comprido como alavanca para levantar uma pedra pesada" â†’ **HTTP 400, 4Ã— seguidas**.
- EN "a squirrel using a long stick as a lever to lift a heavy rock" â†’ **OK de primeira**, execuÃ§Ã£o perfeita.
- PT "letras formando a palavra FIM sobre um pÃ´r do sol" â†’ **`content_policy_violation`**.

400 Ã© determinÃ­stico â€” nÃ£o Ã© fila. âš ï¸ **ViÃ©s admitido:** no meu teste o PT sempre rodou **antes** do EN, entÃ£o a diferenÃ§a de *retry* pode estar inflada por ordem. O 400 repetido nÃ£o.

**O EN nÃ£o ganha em tudo:** na contagem, PT deu 1 esquilo + 1 placa (certo); **EN duplicou a placa**.

---

## 5. img2img (`extra_body.image`)

| Fato | Status |
|---|---|
| Campo correto | `extra_body.image` (array) âœ… â€” os outros nomes sÃ£o descartados |
| Quantidade aceita | **1â€“5** âœ… Â· 6+ â“ (meu timeout, nÃ£o limite) |
| Quantidade **ÃšTIL** | âš ï¸ **NO MÃXIMO 2** â€” ver Â§5.1 |
| Tamanho | **mÃ¡x. 10 MB por imagem** âœ… (msg de erro) â‡’ 4K rejeitada |
| Custo | ~7s por imagem extra no array |
| Velocidade | **2Ã— mais rÃ¡pido** que t2i (23â€“27s vs 56s) |
| âš ï¸ `ratio` Ã© IGNORADO | pedi 1K/16:9 â†’ voltou **1024Ã—1024**. Cai no default 1:1 |
| âœ… **CONTORNO** | **`size:"1312x736"` (pixels explÃ­citos), SEM `ratio`** â†’ 16:9 preservado |
| Preserva | **estilo e composiÃ§Ã£o** âœ… |
| NÃƒO preserva (1 ref) | âš ï¸ **identidade** â€” rosto muda a cada imagem |
| Preserva (2+ refs) | âœ… **identidade** melhora muito |

### 5.1 âš ï¸âš ï¸ 5 REFERÃŠNCIAS DESTROEM A IMAGEM â€” o teto Ãºtil Ã© 2

Medido na mesma cena (a alavanca), variando sÃ³ o nÃºmero de refs:

| Refs | Resultado |
|---|---|
| 0 (text2img) | cena OK, personagem deriva |
| **2 (1 Althmann + 1 Bento)** | âœ… **MELHOR** â€” aÃ§Ã£o preservada, personagens certos, sem artefato |
| 3 (sÃ³ Althmann) | âœ… OK |
| **5** | âŒ **QUEBRA TOTAL** |

Com 5 refs: **confete colorido** (pixels aleatÃ³rios) sobre a imagem toda **e o prompt Ã©
ignorado** â€” a saÃ­da vira uma cÃ³pia da composiÃ§Ã£o das Ã¢ncoras. 16 imagens da sÃ©rie saÃ­ram
assim: todas "esquilo e castor lado a lado num galho", sem a cena pedida (sem alavanca,
sem castor preso, sem ponte, sem pÃ´r do sol).

âŒ **HipÃ³tese derrubada:** achei que o problema fosse **misturar dois personagens**. NÃ£o Ã© â€”
1+1 foi o **melhor** resultado da grade. O problema Ã© **saturaÃ§Ã£o por quantidade**.

âš ï¸ **A API retornou HTTP 200 nas 16.** O status nÃ£o sabe se a imagem presta.

### 5.2 Model sheet: derivar, nunca gerar em paralelo
âŒ **Erro conceitual meu:** gerar N vistas com text2img **nÃ£o** dÃ¡ um model sheet â€” dÃ¡ N
personagens diferentes, porque text2img nÃ£o trava identidade (ovo e galinha).
âœ… **Certo:** 1 Ã¢ncora-mÃ£e em text2img â†’ **as outras vistas derivadas dela via img2img**.
Resultado: mesmo indivÃ­duo em todas as vistas.
âš ï¸ PreÃ§o: a "composition preservation" puxa as vistas para a pose da mÃ£e â€” o model sheet
sai com **pouca variedade de Ã¢ngulo** (pedi perfil, veio trÃªs-quartos).

**Endpoints:** `/v1/images/edits` **existe** (nÃ£o documentado no guia; 500 pedindo `image`) âœ… Â· `/v1/images/variations` â†’ **501 nÃ£o implementado**.

---

## 6. âœ… Comportamento do modelo (matriz de 23 imagens, 10 estilos Ã— 2 assuntos + 3 avatares)

**O modelo Ã© forte em AMBIENTE e fraco em PERSONAGEM.** Isso define o que ele serve para fazer.

| Ponto forte | Ponto fraco |
|---|---|
| Cena/paisagem â€” 10/10 estilos limpos | **Cauda dupla: 9/10** em pose frontal |
| Texto curto e grande | Identidade inconsistente entre imagens |
| Avatar humano fotorrealista (mÃ£os fora de quadro) | "castanha"â†’muffin em 7/10 estilos |
| 10/10 estilos legÃ­veis e distintos | Contagem e aÃ§Ã£o complexa |

### âœ… O bug da cauda dupla â€” e a cura
- Aparece em **pose frontal simÃ©trica**, em qualquer estilo (realista, Pixar, aquarela, anime, Ã³leo, flat, isomÃ©trico).
- **NÃ£o** aparece em perfil / trÃªs-quartos.
- **NÃ£o** Ã© efeito de idioma (EN frontal tambÃ©m deu 2 caudas).
- âœ… **CURA: pedir explicitamente "ONE SINGLE tail, exactly one tail only"** â€” funcionou em PT **e** EN.

### âœ… ContaminaÃ§Ã£o por descritor de estilo
Estilo com carga de personagem injeta gente/bicho em prompt de cenÃ¡rio:
- `pixar: "...pelagem detalhada, olhos expressivos"` â†’ esquilo **de cabelo humano** numa ponte.
- `aquarela: "ilustraÃ§Ã£o de livro infantil"` â†’ uma **menina** correndo na ponte.
- Os 8 estilos com descritor puramente estÃ©tico â†’ paisagem limpa.

### Estilos â€” qual escolher
- **Pixar:** o mais obediente. Ãšnico que distingue **castor de esquilo** e acerta a castanha. Denso demais em cena (domar a paleta).
- **Aquarela:** lindo em close; âš ï¸ na cena a dois, **o castor vira um bicho genÃ©rico** â€” fatal para a histÃ³ria.
- **Realista / cARCKHÉtogrÃ¡fico:** excelentes em paisagem.
- **Futurista:** âš ï¸ sequestra atributos â€” esquilo ruivo virou **prateado**.

---

## 6.5 âœ… VÃDEO â€” `agnes-video-v2.0` (testado e FUNCIONA)

AssÃ­ncrono: `POST /v1/videos` â†’ `GET /agnesapi?video_id=<ID>` (`queued`â†’`in_progress`â†’`completed`|`failed`).

```bash
curl -X POST https://apihub.agnes-ai.com/v1/videos \
  -H "Authorization: Bearer $AGNES_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"agnes-video-v2.0",
       "prompt":"Smooth cARCKHÉtic transition between the keyframes...",
       "num_frames":81, "frame_rate":24, "width":1312, "height":736,
       "extra_body":{"image":["<URL_A>","<URL_B>"], "mode":"keyframes"}}'
```

| Fato | Status |
|---|---|
| `mode: "keyframes"` com par Aâ†’B | âœ… **funciona** â€” interpola de verdade, personagem consistente |
| **3+ keyframes** | âœ… aceito (a doc diz "multiple keyframes") |
| âœ… **`seed`** | **existe e Ã© aceito** â€” o modelo de IMAGEM nÃ£o tem! |
| âœ… **`negative_prompt`** | existe (imagem nÃ£o tem) â“ nÃ£o testado |
| Tempo | **19â€“50s** por clipe de 3,4s. Muito mais rÃ¡pido que imagem 4K |
| DuraÃ§Ã£o | `seconds = num_frames / frame_rate`; `num_frames â‰¤ 441`, regra **8n+1**; fps 1â€“60 |
| Custo | US$ 0/segundo |
| âš ï¸ **RATE LIMIT REAL** | **`allows 5 requests per 1 minute(s)`** â†’ HTTP 429. **O ÃšNICO limite real observado o dia todo.** âš ï¸ O guia diz "vÃ­deo 1 req/min" â€” **a API diz 5**. Exige throttle |
| âŒ **URLs** | a doc diz que keyframes exigem **URL pÃºblica** â€” **MENTIRA**: **data URI base64 funciona** (testado, payload 3,2 MB) |
| âš ï¸ Teto de duraÃ§Ã£o | 441 frames = **18,4s @24fps**. NarraÃ§Ã£o mais longa que isso nÃ£o cabe num clipe |

âš ï¸ **A resposta da criaÃ§Ã£o MENTE sobre o tamanho.** Ela devolveu `size=1312x736`, mas o MP4
real veio **1280Ã—704** (ffprobe). 1280/704 = 1.82, **nÃ£o Ã© 16:9 exato** (1.78) â†’ leve
distorÃ§Ã£o. A doc avisa que normaliza para o tier mais prÃ³ximo (480p/720p/1080p).
**Sempre conferir o arquivo, nÃ£o o JSON.**

âœ… DuraÃ§Ã£o confere: 81 frames @ 24fps = 3,375s exatos. Codec h264.

**Encaixe com a sÃ©rie:** as imagens A/B de cada cena sÃ£o keyframe1/keyframe2 naturais â†’
13 clipes â‰ˆ 65s de filme. Requer as URLs pÃºblicas das cenas (o gerador agora salva em
`urls_cenas.json`).

---

### 6.6 âš ï¸ Engasgo intermitente da API (medido 2026-08-25/26/27 e 2026-09-13)
De vez em quando um `POST /v1/videos` ou o `GET` de status **conecta e fica mais de 120 s sem devolver um byte**. No Python isso sobe como `TimeoutError: The read operation timed out` (timeout de LEITURA â€” sÃ³ o de conexÃ£o vira `URLError`); numa das vezes foi `_ssl.c: The handshake operation timed out`.
- **NÃ£o Ã©** 503 `video_queue_full`, nÃ£o Ã© 429, nÃ£o Ã© task perdida: no mesmo minuto `GET /v1/models` responde 200 em 0,6â€“0,8 s, e a API volta sozinha em poucos minutos.
- NÃ£o aparece na doc oficial nem em mensagem de erro da API â€” sÃ³ se vÃª no cliente.
- **Tratamento:** repetir com backoff (2/4/8 s), e se persistir esperar 30â€“60 s e insistir dentro do teto de polling. Uma task jÃ¡ aceita continua processando no servidor; abortar joga o vÃ­deo fora.
- Custou 5 clipes no musicavideo (MVD#103, #119, #122, #174, #175) atÃ© virar retry em `providers/base.py` + `providers/agnes.py` (2026-09-13).

## 7. Modelos disponÃ­veis (`GET /v1/models`) âœ…
`agnes-image-2.1-flash` Â· `agnes-image-2.0-flash` * Â· `agnes-2.0-flash` Â· `agnes-1.5-flash` * Â· `agnes-video-v2.0`
\* fora do guia ARCKHÉ. â“ nenhum dos dois testado.

Stack real (vazou em mensagens de erro): **gateway litellm** sobre **one-api**; modelo interno `agnes-t2i-general-model`.
O modelo de texto **recusa** revelar system prompt â€” nÃ£o insistimos.

---

## 8. Riscos ðŸ“˜
- Sem SLA no free; cotas e polÃ­ticas podem mudar.
- No free **seus dados podem treinar os modelos**, salvo opt-out â“ (nÃ£o achei onde se faz).
- Usar como camada gratuita de alto volume, com fallback. Nunca como fornecedor Ãºnico crÃ­tico.

---

## 9. Em aberto
- [ ] Multi-Ã¢ncora (3â€“5 vistas) melhora identidade? â† **o mais promissor**
- [ ] `size:"1312x736"` explÃ­cito contorna o `ratio` ignorado no img2img?
- [ ] Array aceita 6+? (refazer com timeout > 300s)
- [ ] Por que "castanha"â†’muffin depende do estilo?
- [ ] 2K: tempo e taxa de falha (sÃ³ temos 1K e 4K)
- [ ] Taxa real de 503 no 4K (amostra atual: 2)
- [ ] Validade da URL em `platform-outputs.agnes-ai.space`
- [ ] `/v1/images/edits`: payload correto
- [ ] `agnes-image-2.0-flash` Ã© melhor/pior?
- [ ] Contexto real do `agnes-2.0-flash`: 512K ou 256K?
- [ ] Onde fica o opt-out de treinamento

---

## 10. Registro de testes

### 2026-07-17 â€” sessÃ£o 1 (~70 chamadas)
- Probe de params/endpoints; amostras de texto; aquarela vs Pixar; img2img; escada de referÃªncias; matriz 10 estilos Ã— 2 assuntos + 3 avatares; PT vs EN (6 pares).
- Artefatos: `~/projetos/output/agnes-nei/{probe,estilos,img2img,qualidade,pt-en}/` + `CONTACT-{A,B,avatares,PT-EN}.png`
- Taxa de 503 na matriz: **12 retries / 23 imagens (~34%)**, 100% recuperadas no retry.
