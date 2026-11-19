# AgnesFree

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


AnÃ¡lise profunda da **Agnes AI** (Sapiens AI): API multimodal compatÃ­vel com OpenAI oferecendo texto (`agnes-2.0-flash`), imagem (`agnes-image-2.1-flash`) e vÃ­deo (`agnes-video-v2.0`) a **US$ 0** â€” modelos, limites do plano gratuito, planos pagos, desempenho, privacidade e veredito prÃ¡tico.

**Guia completo:** https://inematds.github.io/agnesfree/guia/

**Testar / conhecer a Agnes AI (campanha oficial):** https://agnes-ai.com/campaign

## Notas de API â€” as dicas de quem usou

[`NOTAS-API.md`](NOTAS-API.md) Ã© o documento vivo do que a doc **promete** vs. o que foi **observado** em teste real (~70 chamadas Ã  API): parÃ¢metros que funcionam, os que dÃ£o HTTP 400, retry/503, custo e cota, regras de prompt e o que **nÃ£o** existe.

As 6 regras que valem dinheiro (detalhes no doc):

1. **Prompts em inglÃªs** â€” portuguÃªs apanha do filtro de conteÃºdo e trava geraÃ§Ã£o legÃ­tima com HTTP 400.
2. **Pedir explicitamente `ONE SINGLE bushy tail`** em animais com cauda â€” senÃ£o a pose frontal gera duas caudas.
3. **Retry com backoff Ã© obrigatÃ³rio** â€” ~34% das chamadas falham com 503, e o retry recupera ~100%.
4. **Descritor de estilo sÃ³ com estÃ©tica** â€” palavras como "fur" ou "children's book" injetam personagens em prompts de cenÃ¡rio.
5. **1K (32s) para volume** â€” 4K custa 153s e falha muito.
6. **Baixar o PNG imediatamente** â€” a URL Ã© temporÃ¡ria.

Base da API: `https://apihub.agnes-ai.com/v1` (compatÃ­vel com OpenAI), auth via `Authorization: Bearer $AGNES_API_KEY`.

Parte do ecossistema [INEMA.CLUB](https://inema.club).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>