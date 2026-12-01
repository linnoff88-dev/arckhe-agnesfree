# Agnes AI ê¢â¬â notas de API (documento vivo)

Registro do que a documentaêÂ§êÂ£o **promete** vs. o que foi **observado** em teste real.

- SessêÂ£o 1: 2026-07-17 êÂ· ~70 chamadas reais êÂ  API
- Fontes: [guia ARCKHê](https://linnoff88-dev.github.io/arckhe-agnesfree/ êÂ· **doc oficial** https://wiki.agnes-ai.com/en/docs/agnes-image-21-flash
- Chave: `AGNES_API_KEY` em `.env` (gitignored). Base: `https://apihub.agnes-ai.com/v1`

**ConvenêÂ§êÂ£o:** ê°Å¸âË documentado, nêÂ£o verificado êÂ· ê¢Åâ¦ observado e confirmado êÂ· ê¢Å¡Â ê¯Â¸Â observado e **contradiz** o documentado êÂ· ê¢ÂÅ **hipêÂ³tese minha que caiu** êÂ· ê¢Ââ nêÂ£o testado

---

## 0. Leia isto primeiro ê¢â¬â as 6 regras que valem dinheiro

1. **Prompts em INGLêÅ S.** NêÂ£o por qualidade (empatada) ê¢â¬â porque o **portuguêÂªs apanha do filtro de conteêÂºdo** e trava geraêÂ§êÂ£o legêÂ­tima com HTTP 400.
2. **Sempre pedir `ONE SINGLE bushy tail`** em qualquer animal com cauda. Sem isso, pose frontal gera **duas caudas**.
3. **Retry com backoff êÂ© obrigatêÂ³rio.** ~34% das chamadas falham com 503; o retry recupera ~100%.
4. **Descritor de estilo sêÂ³ com estêÂ©tica.** Palavras como "fur", "expressive eyes", "children's book" **injetam personagens** em prompts de cenêÂ¡rio.
5. **1K (32s) para volume.** 4K custa 153s e falha muito.
6. **Baixar o PNG imediatamente** ê¢â¬â a URL êÂ© temporêÂ¡ria.

---

## 1. ParêÂ¢metros ê¢â¬â a forma correta (doc oficial + confirmado)

```bash
curl https://apihub.agnes-ai.com/v1/images/generations \
  -H "Authorization: Bearer $AGNES_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"agnes-image-2.1-flash","prompt":"...","size":"1K","ratio":"16:9",
       "extra_body":{"response_format":"url"}}'
```

| ParêÂ¢metro | Tipo | Notas |
|---|---|---|
| `model` | string | `agnes-image-2.1-flash` |
| `prompt` | string | **em inglêÂªs** (ver êÂ§4) |
| `size` | string | `1K`..`4K`. Aceita `1024x768` legado, mas normaliza |
| `ratio` | string | `1:1`,`3:4`,`4:3`,`16:9`,`9:16`,`2:3`,`3:2`,`21:9`. Default `1:1` |
| `image` | string[] | **sêÂ³ dentro de `extra_body`** ê¢â¬â img2img |
| `return_base64` | bool | t2i em base64 |
| `extra_body.response_format` | string | `url` \| `b64_json` ê¢Åâ¦ funciona |

ê¢Å¡Â ê¯Â¸Â **`response_format` no nêÂ­vel raiz ê¢â â HTTP 400.** A doc avisa; confirmado.
ê¢Åâ¦ **Params desconhecidos sêÂ£o descartados em silêÂªncio** (litellm `drop_params`) ê¢â¬â **HTTP 200 nêÂ£o prova que o parêÂ¢metro foi usado**.

### ê¢ÂÅ NêÆO existe
- **`seed`** ê¢â¬â nêÂ£o estêÂ¡ na doc. (Meu teste foi inconclusivo: 503 + 422, nenhuma imagem. Mas a doc nêÂ£o lista.)
- **LoRA / fine-tune** ê¢â¬â nêÂ£o êÂ© plataforma de treino.

---

## 2. Custo, cota e limites

**NêÂ£o hêÂ¡ crêÂ©ditos. ResoluêÂ§êÂ£o nêÂ£o custa nada a mais.** US$ 0 em qualquer tamanho. ê¢Åâ¦ `usage` volta sempre zerado.

### ê¢Å¡Â ê¯Â¸Â NêÂ£o existe comando de cota real
```bash
curl -s https://apihub.agnes-ai.com/v1/dashboard/billing/subscription -H "Authorization: Bearer $AGNES_API_KEY"
# {"soft_limit_usd":100000000,"hard_limit_usd":100000000,...}  <- valores de preenchimento (default one-api)
curl -s https://apihub.agnes-ai.com/v1/dashboard/billing/usage -H "Authorization: Bearer $AGNES_API_KEY"
# {"total_usage":0}  <- sempre 0, porque tudo êÂ© grêÂ¡tis. NêÂ£o mede nada.
```
Servem sêÂ³ como **teste de saêÂºde da chave**. Rotas admin do one-api (`/api/user/self`, `/key/info`) ê¢â â 403 (WAF).
**O êÂºnico medidor real de saturaêÂ§êÂ£o êÂ© a taxa de 503.**

### ê°Å¸âË Limites do plano gratuito (ê¢Å¡Â ê¯Â¸Â NêÆO confirmados ê¢â¬â ver êÂ§3.1)
Texto 20 req/min êÂ· Imagens 1K 20/min êÂ· 2K 10/min êÂ· 3K-4K 1/min êÂ· VêÂ­deo 1 req/min. Sem SLA.

### ê°Å¸âË Token Plans (preêÂ§os de fonte da comunidade ê¢â¬â confirmar no checkout)
Starter US$4 (1.5k texto/5h) êÂ· Plus US$10 (7.5k) êÂ· Pro US$50 (30k). Todos: 4.000 imagens/dia, 100 RPM 1K, 80 RPM 2K.
O pago compra **velocidade**, nêÂ£o crêÂ©ditos de imagem. ê°Å¸âË free e pago usam pools separados ê¢Ââ.

---

## 3. ê¢Å¡Â ê¯Â¸Â ContradiêÂ§êÂµes e ê¢ÂÅ hipêÂ³teses derrubadas

### 3.1 ê¢Å¡Â ê¯Â¸Â O limite de "1 img/min" em 3K/4K nêÂ£o se manifestou
Duas chamadas 4K consecutivas: ambas aceitas. **Nenhum 429, nenhum header de quota.**
Amostra: 2. NêÂ£o conclui "nêÂ£o hêÂ¡ limite" ê¢â¬â sêÂ³ que nêÂ£o observei enforcement.

### 3.2 ê¢Å¡Â ê¯Â¸Â O custo do 4K êÂ© tempo e falha, nêÂ£o cota
| Chamada | Resultado | Tempo |
|---|---|---|
| 4K (1êÂª) | **HTTP 503** | 50s |
| 4K (2êÂª) | 200 OK | **153s** |
| 1K | 200 OK | 32s |

4K real: 5248êâ2944, **23 MB** ê¢Åâ¦ (bate com a tabela). Mas 23 MB > 10 MB ê¢â¡â **4K nêÂ£o serve como referêÂªncia** (êÂ§5).

### 3.3 ê¢ÂÅ "O modelo nêÂ£o sabe fazer texto" ê¢â¬â ERRADO, eu generalizei de 1 amostra ruim
- ê¢Åâ¦ TêÂ­tulo do conto: **"O ESQUILO QUE ENCONTROU SUU AMIGO VERDADEIRO"** ê¢â¬â 1 erro sêÂ³ (`SUU`/`SEU`), letra limpa.
- ê¢Åâ¦ Placa: **"FLORESTA"** perfeito.
- ê¢Åâ¦ Em EN, **"WELCOME TO THE FOREST"** apareceu **espontêÂ¢neo** e legêÂ­vel.
- ê¢ÂÅ O caso que me enganou era um dashboard com dezenas de rêÂ³tulos minêÂºsculos.

**Regra real: densidade, nêÂ£o idioma.** Texto curto em letra grande ê¢Åâ¦ êÂ· texto pequeno e denso ê¢ÂÅ.
**RevisêÂ£o humana obrigatêÂ³ria** ê¢â¬â erros tipo `SUU` passam batido.

### 3.4 ê¢ÂÅ "castanhaê¢â âmuffin êÂ© falha de traduêÂ§êÂ£o do PT" ê¢â¬â HIPêâTESE MINHA, NêÆO CONFIRMADA
Na matriz, "castanha" virou **cupcake em 7/10 estilos**. Apostei em erro de traduêÂ§êÂ£o.
**O teste PT/EN nêÂ£o sustentou:** o PT entregou castanha correta.
**Erro de mêÂ©todo meu:** escolhi o estilo Pixar pro teste ê¢â¬â o êÂºnico que **jêÂ¡ acertava em PT**. Testei no caso que nêÂ£o podia falhar.
**CorrelaêÂ§êÂ£o real: ESTILO, nêÂ£o idioma.** Acertam: Pixar, aquarela. Erram: realista, futurista, anime, desenho-2d, flat, êÂ³leo, isomêÂ©trico. ê¢Ââ Causa aberta.

### 3.5 ê¢ÂÅ Meus scripts imprimiram 5 vereditos falsos ê¢â¬â leia o erro cru, nêÂ£o a conclusêÂ£o
| Veredito falso | Realidade |
|---|---|
| "SEED FUNCIONA? NAO" | as 2 chamadas falharam (503/422). Nada foi provado |
| campos `image_url`/`init_image` "aceitos" | litellm **descartou** os params. HTTP 200 ê¢â°Â  usado |
| "quebrou em n=2" (array) | era o teto de **10 MB/imagem** ê¢â¬â a ref era a 4K de 23 MB |
| "quebrou em n=6" | foi **timeout meu de 300s**, nêÂ£o limite da API |
| "MONTAGENS_OK" | ImageMagick nêÂ£o existe na mêÂ¡quina; `echo` rodou assim mesmo |

**PadrêÂ£o: a mensagem de erro crua da API sempre estava certa; a conclusêÂ£o automêÂ¡tica, errada.**

---

## 4. ê¢Å¡Â ê¯Â¸Â Idioma do prompt: use INGLêÅ S

| Idioma | Chamadas | Falhas/retries |
|---|---|---|
| PortuguêÂªs | 5 | **9** (1 abandonado) |
| InglêÂªs | 5 | **0** |

**O motivo decisivo ê¢â¬â o filtro de conteêÂºdo:**
- PT "um esquilo usando um galho comprido como alavanca para levantar uma pedra pesada" ê¢â â **HTTP 400, 4êâ seguidas**.
- EN "a squirrel using a long stick as a lever to lift a heavy rock" ê¢â â **OK de primeira**, execuêÂ§êÂ£o perfeita.
- PT "letras formando a palavra FIM sobre um pêÂ´r do sol" ê¢â â **`content_policy_violation`**.

400 êÂ© determinêÂ­stico ê¢â¬â nêÂ£o êÂ© fila. ê¢Å¡Â ê¯Â¸Â **ViêÂ©s admitido:** no meu teste o PT sempre rodou **antes** do EN, entêÂ£o a diferenêÂ§a de *retry* pode estar inflada por ordem. O 400 repetido nêÂ£o.

**O EN nêÂ£o ganha em tudo:** na contagem, PT deu 1 esquilo + 1 placa (certo); **EN duplicou a placa**.

---

## 5. img2img (`extra_body.image`)

| Fato | Status |
|---|---|
| Campo correto | `extra_body.image` (array) ê¢Åâ¦ ê¢â¬â os outros nomes sêÂ£o descartados |
| Quantidade aceita | **1ê¢â¬â5** ê¢Åâ¦ êÂ· 6+ ê¢Ââ (meu timeout, nêÂ£o limite) |
| Quantidade **êÅ¡TIL** | ê¢Å¡Â ê¯Â¸Â **NO MêÂXIMO 2** ê¢â¬â ver êÂ§5.1 |
| Tamanho | **mêÂ¡x. 10 MB por imagem** ê¢Åâ¦ (msg de erro) ê¢â¡â 4K rejeitada |
| Custo | ~7s por imagem extra no array |
| Velocidade | **2êâ mais rêÂ¡pido** que t2i (23ê¢â¬â27s vs 56s) |
| ê¢Å¡Â ê¯Â¸Â `ratio` êÂ© IGNORADO | pedi 1K/16:9 ê¢â â voltou **1024êâ1024**. Cai no default 1:1 |
| ê¢Åâ¦ **CONTORNO** | **`size:"1312x736"` (pixels explêÂ­citos), SEM `ratio`** ê¢â â 16:9 preservado |
| Preserva | **estilo e composiêÂ§êÂ£o** ê¢Åâ¦ |
| NêÆO preserva (1 ref) | ê¢Å¡Â ê¯Â¸Â **identidade** ê¢â¬â rosto muda a cada imagem |
| Preserva (2+ refs) | ê¢Åâ¦ **identidade** melhora muito |

### 5.1 ê¢Å¡Â ê¯Â¸Âê¢Å¡Â ê¯Â¸Â 5 REFERêÅ NCIAS DESTROEM A IMAGEM ê¢â¬â o teto êÂºtil êÂ© 2

Medido na mesma cena (a alavanca), variando sêÂ³ o nêÂºmero de refs:

| Refs | Resultado |
|---|---|
| 0 (text2img) | cena OK, personagem deriva |
| **2 (1 Althmann + 1 Bento)** | ê¢Åâ¦ **MELHOR** ê¢â¬â aêÂ§êÂ£o preservada, personagens certos, sem artefato |
| 3 (sêÂ³ Althmann) | ê¢Åâ¦ OK |
| **5** | ê¢ÂÅ **QUEBRA TOTAL** |

Com 5 refs: **confete colorido** (pixels aleatêÂ³rios) sobre a imagem toda **e o prompt êÂ©
ignorado** ê¢â¬â a saêÂ­da vira uma cêÂ³pia da composiêÂ§êÂ£o das êÂ¢ncoras. 16 imagens da sêÂ©rie saêÂ­ram
assim: todas "esquilo e castor lado a lado num galho", sem a cena pedida (sem alavanca,
sem castor preso, sem ponte, sem pêÂ´r do sol).

ê¢ÂÅ **HipêÂ³tese derrubada:** achei que o problema fosse **misturar dois personagens**. NêÂ£o êÂ© ê¢â¬â
1+1 foi o **melhor** resultado da grade. O problema êÂ© **saturaêÂ§êÂ£o por quantidade**.

ê¢Å¡Â ê¯Â¸Â **A API retornou HTTP 200 nas 16.** O status nêÂ£o sabe se a imagem presta.

### 5.2 Model sheet: derivar, nunca gerar em paralelo
ê¢ÂÅ **Erro conceitual meu:** gerar N vistas com text2img **nêÂ£o** dêÂ¡ um model sheet ê¢â¬â dêÂ¡ N
personagens diferentes, porque text2img nêÂ£o trava identidade (ovo e galinha).
ê¢Åâ¦ **Certo:** 1 êÂ¢ncora-mêÂ£e em text2img ê¢â â **as outras vistas derivadas dela via img2img**.
Resultado: mesmo indivêÂ­duo em todas as vistas.
ê¢Å¡Â ê¯Â¸Â PreêÂ§o: a "composition preservation" puxa as vistas para a pose da mêÂ£e ê¢â¬â o model sheet
sai com **pouca variedade de êÂ¢ngulo** (pedi perfil, veio trêÂªs-quartos).

**Endpoints:** `/v1/images/edits` **existe** (nêÂ£o documentado no guia; 500 pedindo `image`) ê¢Åâ¦ êÂ· `/v1/images/variations` ê¢â â **501 nêÂ£o implementado**.

---

## 6. ê¢Åâ¦ Comportamento do modelo (matriz de 23 imagens, 10 estilos êâ 2 assuntos + 3 avatares)

**O modelo êÂ© forte em AMBIENTE e fraco em PERSONAGEM.** Isso define o que ele serve para fazer.

| Ponto forte | Ponto fraco |
|---|---|
| Cena/paisagem ê¢â¬â 10/10 estilos limpos | **Cauda dupla: 9/10** em pose frontal |
| Texto curto e grande | Identidade inconsistente entre imagens |
| Avatar humano fotorrealista (mêÂ£os fora de quadro) | "castanha"ê¢â âmuffin em 7/10 estilos |
| 10/10 estilos legêÂ­veis e distintos | Contagem e aêÂ§êÂ£o complexa |

### ê¢Åâ¦ O bug da cauda dupla ê¢â¬â e a cura
- Aparece em **pose frontal simêÂ©trica**, em qualquer estilo (realista, Pixar, aquarela, anime, êÂ³leo, flat, isomêÂ©trico).
- **NêÂ£o** aparece em perfil / trêÂªs-quartos.
- **NêÂ£o** êÂ© efeito de idioma (EN frontal tambêÂ©m deu 2 caudas).
- ê¢Åâ¦ **CURA: pedir explicitamente "ONE SINGLE tail, exactly one tail only"** ê¢â¬â funcionou em PT **e** EN.

### ê¢Åâ¦ ContaminaêÂ§êÂ£o por descritor de estilo
Estilo com carga de personagem injeta gente/bicho em prompt de cenêÂ¡rio:
- `pixar: "...pelagem detalhada, olhos expressivos"` ê¢â â esquilo **de cabelo humano** numa ponte.
- `aquarela: "ilustraêÂ§êÂ£o de livro infantil"` ê¢â â uma **menina** correndo na ponte.
- Os 8 estilos com descritor puramente estêÂ©tico ê¢â â paisagem limpa.

### Estilos ê¢â¬â qual escolher
- **Pixar:** o mais obediente. êÅ¡nico que distingue **castor de esquilo** e acerta a castanha. Denso demais em cena (domar a paleta).
- **Aquarela:** lindo em close; ê¢Å¡Â ê¯Â¸Â na cena a dois, **o castor vira um bicho genêÂ©rico** ê¢â¬â fatal para a histêÂ³ria.
- **Realista / cARCKHêtogrêÂ¡fico:** excelentes em paisagem.
- **Futurista:** ê¢Å¡Â ê¯Â¸Â sequestra atributos ê¢â¬â esquilo ruivo virou **prateado**.

---

## 6.5 ê¢Åâ¦ VêÂDEO ê¢â¬â `agnes-video-v2.0` (testado e FUNCIONA)

AssêÂ­ncrono: `POST /v1/videos` ê¢â â `GET /agnesapi?video_id=<ID>` (`queued`ê¢â â`in_progress`ê¢â â`completed`|`failed`).

```bash
curl -X POST https://apihub.agnes-ai.com/v1/videos \
  -H "Authorization: Bearer $AGNES_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"agnes-video-v2.0",
       "prompt":"Smooth cARCKHêtic transition between the keyframes...",
       "num_frames":81, "frame_rate":24, "width":1312, "height":736,
       "extra_body":{"image":["<URL_A>","<URL_B>"], "mode":"keyframes"}}'
```

| Fato | Status |
|---|---|
| `mode: "keyframes"` com par Aê¢â âB | ê¢Åâ¦ **funciona** ê¢â¬â interpola de verdade, personagem consistente |
| **3+ keyframes** | ê¢Åâ¦ aceito (a doc diz "multiple keyframes") |
| ê¢Åâ¦ **`seed`** | **existe e êÂ© aceito** ê¢â¬â o modelo de IMAGEM nêÂ£o tem! |
| ê¢Åâ¦ **`negative_prompt`** | existe (imagem nêÂ£o tem) ê¢Ââ nêÂ£o testado |
| Tempo | **19ê¢â¬â50s** por clipe de 3,4s. Muito mais rêÂ¡pido que imagem 4K |
| DuraêÂ§êÂ£o | `seconds = num_frames / frame_rate`; `num_frames ê¢â°Â¤ 441`, regra **8n+1**; fps 1ê¢â¬â60 |
| Custo | US$ 0/segundo |
| ê¢Å¡Â ê¯Â¸Â **RATE LIMIT REAL** | **`allows 5 requests per 1 minute(s)`** ê¢â â HTTP 429. **O êÅ¡NICO limite real observado o dia todo.** ê¢Å¡Â ê¯Â¸Â O guia diz "vêÂ­deo 1 req/min" ê¢â¬â **a API diz 5**. Exige throttle |
| ê¢ÂÅ **URLs** | a doc diz que keyframes exigem **URL pêÂºblica** ê¢â¬â **MENTIRA**: **data URI base64 funciona** (testado, payload 3,2 MB) |
| ê¢Å¡Â ê¯Â¸Â Teto de duraêÂ§êÂ£o | 441 frames = **18,4s @24fps**. NarraêÂ§êÂ£o mais longa que isso nêÂ£o cabe num clipe |

ê¢Å¡Â ê¯Â¸Â **A resposta da criaêÂ§êÂ£o MENTE sobre o tamanho.** Ela devolveu `size=1312x736`, mas o MP4
real veio **1280êâ704** (ffprobe). 1280/704 = 1.82, **nêÂ£o êÂ© 16:9 exato** (1.78) ê¢â â leve
distorêÂ§êÂ£o. A doc avisa que normaliza para o tier mais prêÂ³ximo (480p/720p/1080p).
**Sempre conferir o arquivo, nêÂ£o o JSON.**

ê¢Åâ¦ DuraêÂ§êÂ£o confere: 81 frames @ 24fps = 3,375s exatos. Codec h264.

**Encaixe com a sêÂ©rie:** as imagens A/B de cada cena sêÂ£o keyframe1/keyframe2 naturais ê¢â â
13 clipes ê¢â°Ë 65s de filme. Requer as URLs pêÂºblicas das cenas (o gerador agora salva em
`urls_cenas.json`).

---

### 6.6 ê¢Å¡Â ê¯Â¸Â Engasgo intermitente da API (medido 2026-08-25/26/27 e 2026-09-13)
De vez em quando um `POST /v1/videos` ou o `GET` de status **conecta e fica mais de 120 s sem devolver um byte**. No Python isso sobe como `TimeoutError: The read operation timed out` (timeout de LEITURA ê¢â¬â sêÂ³ o de conexêÂ£o vira `URLError`); numa das vezes foi `_ssl.c: The handshake operation timed out`.
- **NêÂ£o êÂ©** 503 `video_queue_full`, nêÂ£o êÂ© 429, nêÂ£o êÂ© task perdida: no mesmo minuto `GET /v1/models` responde 200 em 0,6ê¢â¬â0,8 s, e a API volta sozinha em poucos minutos.
- NêÂ£o aparece na doc oficial nem em mensagem de erro da API ê¢â¬â sêÂ³ se vêÂª no cliente.
- **Tratamento:** repetir com backoff (2/4/8 s), e se persistir esperar 30ê¢â¬â60 s e insistir dentro do teto de polling. Uma task jêÂ¡ aceita continua processando no servidor; abortar joga o vêÂ­deo fora.
- Custou 5 clipes no musicavideo (MVD#103, #119, #122, #174, #175) atêÂ© virar retry em `providers/base.py` + `providers/agnes.py` (2026-09-13).

## 7. Modelos disponêÂ­veis (`GET /v1/models`) ê¢Åâ¦
`agnes-image-2.1-flash` êÂ· `agnes-image-2.0-flash` * êÂ· `agnes-2.0-flash` êÂ· `agnes-1.5-flash` * êÂ· `agnes-video-v2.0`
\* fora do guia ARCKHê. ê¢Ââ nenhum dos dois testado.

Stack real (vazou em mensagens de erro): **gateway litellm** sobre **one-api**; modelo interno `agnes-t2i-general-model`.
O modelo de texto **recusa** revelar system prompt ê¢â¬â nêÂ£o insistimos.

---

## 8. Riscos ê°Å¸âË
- Sem SLA no free; cotas e polêÂ­ticas podem mudar.
- No free **seus dados podem treinar os modelos**, salvo opt-out ê¢Ââ (nêÂ£o achei onde se faz).
- Usar como camada gratuita de alto volume, com fallback. Nunca como fornecedor êÂºnico crêÂ­tico.

---

## 9. Em aberto
- [ ] Multi-êÂ¢ncora (3ê¢â¬â5 vistas) melhora identidade? ê¢â Â **o mais promissor**
- [ ] `size:"1312x736"` explêÂ­cito contorna o `ratio` ignorado no img2img?
- [ ] Array aceita 6+? (refazer com timeout > 300s)
- [ ] Por que "castanha"ê¢â âmuffin depende do estilo?
- [ ] 2K: tempo e taxa de falha (sêÂ³ temos 1K e 4K)
- [ ] Taxa real de 503 no 4K (amostra atual: 2)
- [ ] Validade da URL em `platform-outputs.agnes-ai.space`
- [ ] `/v1/images/edits`: payload correto
- [ ] `agnes-image-2.0-flash` êÂ© melhor/pior?
- [ ] Contexto real do `agnes-2.0-flash`: 512K ou 256K?
- [ ] Onde fica o opt-out de treinamento

---

## 10. Registro de testes

### 2026-07-17 ê¢â¬â sessêÂ£o 1 (~70 chamadas)
- Probe de params/endpoints; amostras de texto; aquarela vs Pixar; img2img; escada de referêÂªncias; matriz 10 estilos êâ 2 assuntos + 3 avatares; PT vs EN (6 pares).
- Artefatos: `~/projetos/output/agnes-nei/{probe,estilos,img2img,qualidade,pt-en}/` + `CONTACT-{A,B,avatares,PT-EN}.png`
- Taxa de 503 na matriz: **12 retries / 23 imagens (~34%)**, 100% recuperadas no retry.
