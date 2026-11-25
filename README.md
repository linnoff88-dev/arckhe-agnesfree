# AgnesFree

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


AnêÂ¡lise profunda da **Agnes AI** (Sapiens AI): API multimodal compatêÂ­vel com OpenAI oferecendo texto (`agnes-2.0-flash`), imagem (`agnes-image-2.1-flash`) e vêÂ­deo (`agnes-video-v2.0`) a **US$ 0** ê¢â¬â modelos, limites do plano gratuito, planos pagos, desempenho, privacidade e veredito prêÂ¡tico.

**Guia completo:** https://linnoff88-dev.github.io/

**Testar / conhecer a Agnes AI (campanha oficial):** https://agnes-ai.com/campaign

## Notas de API ê¢â¬â as dicas de quem usou

[`NOTAS-API.md`](NOTAS-API.md) êÂ© o documento vivo do que a doc **promete** vs. o que foi **observado** em teste real (~70 chamadas êÂ  API): parêÂ¢metros que funcionam, os que dêÂ£o HTTP 400, retry/503, custo e cota, regras de prompt e o que **nêÂ£o** existe.

As 6 regras que valem dinheiro (detalhes no doc):

1. **Prompts em inglêÂªs** ê¢â¬â portuguêÂªs apanha do filtro de conteêÂºdo e trava geraêÂ§êÂ£o legêÂ­tima com HTTP 400.
2. **Pedir explicitamente `ONE SINGLE bushy tail`** em animais com cauda ê¢â¬â senêÂ£o a pose frontal gera duas caudas.
3. **Retry com backoff êÂ© obrigatêÂ³rio** ê¢â¬â ~34% das chamadas falham com 503, e o retry recupera ~100%.
4. **Descritor de estilo sêÂ³ com estêÂ©tica** ê¢â¬â palavras como "fur" ou "children's book" injetam personagens em prompts de cenêÂ¡rio.
5. **1K (32s) para volume** ê¢â¬â 4K custa 153s e falha muito.
6. **Baixar o PNG imediatamente** ê¢â¬â a URL êÂ© temporêÂ¡ria.

Base da API: `https://apihub.agnes-ai.com/v1` (compatêÂ­vel com OpenAI), auth via `Authorization: Bearer $AGNES_API_KEY`.

Parte do ecossistema [ARCKHê AI](https://ARCKHê AI).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>