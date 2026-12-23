# LiteLLM modely

Zoznam modelov dostupných cez FIIT LiteLLM proxy. Do parametra `model` zadávaš **alias** z prvého stĺpca (s prefixom `openai/` pri volaní cez knižnicu `litellm`). Aktuálny zoznam pre tvoj kľúč vráti:

```
curl "$API_BASE/v1/models" -H "Authorization: Bearer $API_KEY"
```

## Chat modely

### Anthropic

Claude modely idú cez OpenRouter, aliasy ostávajú rovnaké. Požiadavku môže obslúžiť Anthropic, Google Vertex alebo Amazon Bedrock. Ak chceš len Anthropic, pridaj `"provider": {"only": ["anthropic"]}`.

| Alias                    | Upstream model                | Poznámka                        |
| ------------------------ | ----------------------------- | ------------------------------- |
| `claude-fable-5.2-fiit`  | `anthropic/claude-fable-5.2`  | najsilnejší, náročné uvažovanie |
| `claude-opus-5.5-fiit`   | `anthropic/claude-opus-5.5`   | odporúčaný na väčšinu úloh      |
| `claude-sonnet-5.5-fiit` | `anthropic/claude-sonnet-5.5` | rýchly a lacnejší               |
| `claude-haiku-5.5-fiit`  | `anthropic/claude-haiku-5.5`  | najrýchlejší, najlacnejší       |

### OpenAI

GPT modely idú cez OpenRouter, aliasy ostávajú rovnaké. Požiadavku môže obslúžiť OpenAI, Azure alebo Amazon Bedrock, podľa modelu. Ak chceš len OpenAI, pridaj `"provider": {"only": ["openai"]}`.

V Responses API posielaj vždy celú históriu. `previous_response_id` a `store: true` cez OpenRouter nefungujú.

| Alias                | Upstream model  | Poznámka                                    |
| -------------------- | --------------- | ------------------------------------------- |
| `gpt-6.2-astra-fiit` | `gpt-6.2-astra` | najsilnejší                                 |
| `gpt-6.2-sol-fiit`   | `gpt-6.2-sol`   | pomer výkon/cena                            |
| `gpt-6.1-terra-fiit` | `gpt-6.1-terra` | rýchly                                      |
| `gpt-6-luna-fiit`    | `gpt-6-luna`    | najlacnejší                                 |
| `gpt-5.6-sol-fiit`   | `gpt-5.6-sol`   | staršia generácia                           |
| `gpt-5.6-terra-fiit` | `gpt-5.6-terra` | staršia generácia                           |
| `gpt-5.6-luna-fiit`  | `gpt-5.6-luna`  | staršia generácia                           |
| `gpt-5.4-fiit`       | `gpt-5.4`       | staršia generácia                           |
| `gpt-5.4-mini-fiit`  | `gpt-5.4-mini`  | staršia generácia                           |
| `gpt-5.4-nano-fiit`  | `gpt-5.4-nano`  | končí 2027-04-01, náhrada `gpt-6-luna-fiit` |
| `gpt-4.1-fiit`       | `gpt-4.1`       | končí 2027-01-14, náhrada `gpt-6-luna-fiit` |
| `gpt-4.1-mini-fiit`  | `gpt-4.1-mini`  | končí 2027-01-14, náhrada `gpt-6-luna-fiit` |

### OpenRouter

Poskytovateľa vyberá OpenRouter automaticky (uprednostňuje lacnejších, pri výpadku skúsi ďalšieho). Ak si ho chceš vybrať, pozri [Výber poskytovateľa](#vyber-poskytovatela) a [odporúčania podľa súkromia, ceny a rýchlosti](#odporucani-poskytovatelia).

| Alias                            | Upstream model                      | Poznámka                                                                               |
| -------------------------------- | ----------------------------------- | -------------------------------------------------------------------------------------- |
| `openrouter-free`                | `openrouter/free`                   | router cez bezplatné modely, prompty môžu byť logované                                 |
| `qwen4-max-openrouter`           | `qwen/qwen4-max`                    |                                                                                        |
| `deepseek-v4.1-flash-openrouter` | `deepseek/deepseek-v4.1-flash-1017` |                                                                                        |
| `glm-5.3-flash-openrouter`       | `z-ai/glm-5.3-flash`                |                                                                                        |
| `glm-5.3-openrouter`             | `z-ai/glm-5.3`                      |                                                                                        |
| `minimax-m3.1-flash-openrouter`  | `minimax/minimax-m3.1-flash`        |                                                                                        |
| `inkling-2-small-openrouter`     | `thinkingmachines/inkling-2-small`  |                                                                                        |
| `qwen4-35b-a3b-openrouter`       | `qwen/qwen4-35b-a3b`                | MoE, 3B aktívnych parametrov, 1M kontext                                               |
| `jev-openrouter`                 | `~typesafe/jev-latest`              | nie chat model: volá sa cez `/v1/systemone`, pozri [Decision služba](#decision-sluzba) |
| `gemini-decision-2-openrouter`   | `google/gemini-decision-2`          | nie chat model: volá sa cez `/v1/systemone`, pozri [Decision služba](#decision-sluzba) |

#### Výber poskytovateľa

Poskytovateľa si vyberáš v každej požiadavke cez `provider`:

```
curl "$API_BASE/v1/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5.3-flash-openrouter",
    "messages": [{"role": "user", "content": "Ahoj!"}],
    "provider": {"only": ["deepinfra"]}
  }'
```

- **Bez `provider`:** OpenRouter vyberie automaticky.
- **`"only": ["deepinfra"]`:** použije sa iba DeepInfra.
- **`"order": ["nebius", "deepinfra"]`:** najprv skúsi Nebius, potom DeepInfra a potom ostatných.

V Pythone pridaj do volania `extra_body={"provider": {"only": ["deepinfra"]}}`.

Vybrať si môžeš každého poskytovateľa, ktorý daný model ponúka. Ich názvy vypíšeš takto (do URL daj *Upstream model* z tabuľky):

```
curl -s "https://openrouter.ai/api/v1/models/z-ai/glm-5.3-flash/endpoints" \
  | jq -r '.data.endpoints[].tag | split("/")[0]' | sort -u
```

Skontroluj si názov

Neplatný názov v `only` vráti chybu 404. V `order` sa bez upozornenia preskočí a odpovie iný poskytovateľ.

#### Odporúčaní poskytovatelia

Vyber si podľa toho, na čom ti záleží. Všetci v tabuľke podporujú ZDR (zero data retention), čiže prompty po spracovaní bežne neukladajú.

| Alias                            | Súkromie | Cena (vstup / výstup)            | Rýchlosť                   |
| -------------------------------- | -------- | -------------------------------- | -------------------------- |
| `deepseek-v4.1-flash-openrouter` | `nebius` | `sail-research` ($0,04 / $0,10)  | `nebius` (350 t/s)         |
| `glm-5.3-flash-openrouter`       | `nebius` | `relace` ($0,05 / $0,07)         | `mistral` (213 t/s)        |
| `glm-5.3-openrouter`             | `nebius` | `wafer` ($0,07 až 0,18 / $1,40)  | `nebius` (354 t/s)         |
| `minimax-m3.1-flash-openrouter`  | `nebius` | `nebius` ($0,15 / $0,60)         | `nebius` (300 t/s)         |
| `inkling-2-small-openrouter`     | `nebius` | `primeintellect` ($0,15 / $0,50) | `primeintellect` (399 t/s) |

Názov z tabuľky daj do `provider`:

- **Súkromie:** `"provider": {"only": ["nebius"], "zdr": true}`. Nebius sídli v Holandsku. Keď má výpadok, dostaneš chybu a prompt k inému poskytovateľovi nejde.
- **Cena alebo rýchlosť:** `"provider": {"order": ["sail-research"], "zdr": true}` (názov vymeň podľa modelu). Pri výpadku odpovie iný poskytovateľ so ZDR, ktorý môže byť drahší alebo pomalší.

Ak nevieš, čo si vybrať, zober `nebius`. Nájdeš ho pri všetkých piatich modeloch z tabuľky a pri troch bol v teste aj najrýchlejší. Najlacnejší ale väčšinou nie je.

`qwen4-max-openrouter` má iba poskytovateľa Alibaba, bez ZDR. So `"zdr": true` preto vráti chybu. Pri `openrouter-free` si poskytovateľa nevyberaj a počítaj s logovaním promptov.

Citlivé dáta

ZDR platí len pre poskytovateľa. FIIT LiteLLM si prompty ukladá vždy a sídlo v EÚ nezaručuje, že sa dáta spracujú v EÚ. Ak dáta nesmú odísť z fakulty, použi `muse-glimmer-1.5-30b-hpc`, `qwen4-35b-a3b-hpc` alebo `nemochonk-nano-95b-a7b`.

Ako sme vyberali (22. 11. 2026)

- Ceny sú v USD za milión tokenov podľa OpenRouter. Porovnávali sme ich pri pomere 3 vstupné tokeny na 1 výstupný, bez flex a spot endpointov.
- Pri MiniMax je `wafer` o 10 % lacnejší, v teste však vracal 429 alebo bol pomalý.
- Rýchlosť je medián zo 7 požiadaviek po 350 tokenov cez FIIT proxy, vrátane čakania na začiatok odpovede. Merali sme len vybraných poskytovateľov a v jeden deň, takže čísla ber orientačne. Ceny aj rýchlosť sa menia.

### Lokálne modely (FIIT servery)

| Alias                      | Server      | Poznámka                                                                                                                   |
| -------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------- |
| `muse-glimmer-1.5-30b-hpc` | HPC         | Muse-Glimmer-1.5-30B, reasoning model                                                                                      |
| `qwen4-35b-a3b-hpc`        | HPC         | Qwen4-35B-A3B, 2 požiadavky naraz, max. 147 456 tokenov na požiadavku (vstup aj výstup spolu)                              |
| `nemochonk-nano-95b-a7b`   | fuska       | mistralai/NemoChonk-Nano-95B-A7B-Preview, max. 393 216 tokenov na požiadavku (vstup aj výstup spolu), 16 požiadaviek naraz |
| `decision-local`           | decision    | nie chat model: volá sa cez `/v1/systemone`, pozri [Decision služba](#decision-sluzba)                                     |
| `otter-ner`                | decision    | rozpoznávanie entít (NER), odpoveď je JSON, pozri [Rozpoznávanie entít (NER)](#rozpoznavanie-entit-ner)                    |
| `harrier-oss-v1-0.6b`      | decision    | embedding model, volá sa cez `/v1/embeddings`, pozri [Embeddingy](#embeddingy)                                             |
| `horizon-reranker-small`   | CUDA server | reranking model, volá sa cez `/v1/rerank`, pozri [Reranking](#reranking)                                                   |

Reasoning model

`muse-glimmer-1.5-30b-hpc` najprv „premýšľa“ a až potom odpovedá. Pri malom `max_tokens` (napr. 16) minie všetky tokeny na premýšľanie a odpoveď je prázdna. Nastav `max_tokens` aspoň na 512.

## Embeddingy

Endpoint `/v1/embeddings`.

| Alias                 | Dimenzie | Limity                                                             |
| --------------------- | -------- | ------------------------------------------------------------------ |
| `harrier-oss-v1-0.6b` | 1024     | 512 tokenov na text, 16 textov na požiadavku, 16 požiadaviek naraz |

[microsoft/harrier-oss-v1-0.6b](https://huggingface.co/microsoft/harrier-oss-v1-0.6b) je viacjazyčný model na RAG a sémantické vyhľadávanie, beží na fakultnom serveri. Vektory sú L2-normalizované, na porovnanie použi kosínusovú podobnosť.

```
curl "$API_BASE/v1/embeddings" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "harrier-oss-v1-0.6b",
    "input": ["Bratislava je hlavné mesto Slovenska.", "Košice sú druhé najväčšie mesto Slovenska."],
    "encoding_format": "float"
  }'
```

V Pythone cez knižnicu `openai`, po dávkach najviac 16 textov:

```
from openai import OpenAI

client = OpenAI(base_url=f"{API_BASE}/v1", api_key=API_KEY, max_retries=8)

texts = ["Bratislava je hlavné mesto Slovenska.", "Košice sú druhé najväčšie mesto Slovenska."]
vectors = []
for i in range(0, len(texts), 16):
    response = client.embeddings.create(
        model="harrier-oss-v1-0.6b",
        input=texts[i:i + 16],
        encoding_format="float",
    )
    vectors.extend(item.embedding for item in response.data)
```

Pri vyhľadávaní pridaj k otázke inštrukciu

Model je trénovaný tak, že otázka má pred sebou krátku inštrukciu v angličtine, inak sú výsledky horšie. Dokumenty posielaj bez nej. Napríklad:

```
task = "Given a web search query, retrieve relevant passages that answer the query"
query = f"Instruct: {task}\nQuery: Aké je hlavné mesto Slovenska?"
```

Vždy nastav `encoding_format`

Knižnica `openai` si bez neho vypýta `base64`, ktorý model nepodporuje, a dostaneš chybu 400. Rovnakú chybu vráti aj viac ako 16 textov alebo text dlhší ako 512 tokenov. Dlhé texty si vopred rozdeľ na kratšie časti.

Chyba 429

Limit 16 požiadaviek naraz je spoločný pre všetkých. Pri 429 počkaj a skús to znova, vždy s dlhším odstupom. Knižnica `openai` to robí sama, počet pokusov určuje `max_retries`.

## Reranking

Endpoint `/v1/rerank`, formát Cohere Rerank API.

| Alias                    | Limity                                                                                                            |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| `horizon-reranker-small` | 512 tokenov na dvojicu otázka + dokument, 512 dokumentov na požiadavku (odporúčame okolo 100), 4 požiadavky naraz |

`Horizon-Labs/multilingual-reranker-small` je viacjazyčný model, beží na fakultnom serveri. Dostane otázku a zoznam dokumentov a zoradí ich podľa toho, ako dobre na otázku odpovedajú. V RAG ho použi ako druhý krok: cez [embeddingy](#embeddingy) nájdi napríklad 100 kandidátov a rerankerom z nich vyber najlepších 5.

```
curl "$API_BASE/v1/rerank" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "horizon-reranker-small",
    "query": "Aké je hlavné mesto Slovenska?",
    "documents": [
      "Praha je hlavné mesto Česka.",
      "Bratislava je hlavné mesto Slovenska.",
      "Viedeň je hlavné mesto Rakúska."
    ],
    "top_n": 2
  }'
```

Odpoveď obsahuje `results` zoradené od najlepšieho. `index` je poradie dokumentu v tvojom zozname, počíta sa od nuly:

```
{"results": [{"index": 1, "relevance_score": 5.756}, {"index": 2, "relevance_score": 0.212}]}
```

V Pythone cez knižnicu `requests`, s opakovaním pri chybe 429:

```
import time
import requests

query = "Aké je hlavné mesto Slovenska?"
documents = [
    "Praha je hlavné mesto Česka.",
    "Bratislava je hlavné mesto Slovenska.",
    "Viedeň je hlavné mesto Rakúska.",
]

for attempt in range(8):
    response = requests.post(
        f"{API_BASE}/v1/rerank",
        headers={"Authorization": f"Bearer {API_KEY}"},
        json={
            "model": "horizon-reranker-small",
            "query": query,
            "documents": documents,
            "top_n": 2,
        },
        timeout=60,
    )
    if response.status_code != 429:
        break
    time.sleep(min(2 ** attempt, 30))
response.raise_for_status()

for item in response.json()["results"]:
    print(round(item["relevance_score"], 3), documents[item["index"]])
```

Skóre nie je od 0 do 1

`relevance_score` môže byť záporné aj väčšie ako 1. Používaj ho na zoradenie dokumentov k jednej otázke. Ak potrebuješ prah, nastav ho podľa vlastných dát.

Dlhé texty a chyba 400

Pri texte dlhšom ako 512 tokenov (spolu s otázkou) nedostaneš chybu, model len neuvidí jeho koniec. Dlhé dokumenty si vopred rozdeľ na kratšie časti. Chybu 400 vráti viac ako 512 dokumentov v jednej požiadavke a tiež `"return_documents": true`, texty si preto dohľadaj podľa `index`.

Chyba 429

Limit 4 požiadaviek naraz je spoločný pre všetkých. Pri 429 počkaj aspoň sekundu a skús to znova, vždy s dlhším odstupom.

## Prepis reči (audio transcription)

Endpoint `/v1/audio/transcriptions`.

| Alias                 | Poznámka   |
| --------------------- | ---------- |
| `gpt-transcribe-fiit` | odporúčaný |

## Generovanie obrázkov

Endpoint `/v1/images/generations`. Úprava obrázkov (`/v1/images/edits`) cez OpenRouter nefunguje.

| Alias                             | Upstream model                |
| --------------------------------- | ----------------------------- |
| `gpt-image-2.6-flare-fiit`        | `gpt-image-2.6-flare`         |
| `gpt-image-2.6-sunburst-fiit`     | `gpt-image-2.6-sunburst`      |
| `gemini-nano-banana-3-openrouter` | `google/gemini-nano-banana-3` |

## Decision služba

Decision služba používa formát **System One** (state + questions), nie OpenAI chat formát. Nevoláš ju cez `/v1/chat/completions`, ale cez endpoint `/v1/systemone` s bežným LiteLLM kľúčom.

| Endpoint                      | Model                          | Limity                                             |
| ----------------------------- | ------------------------------ | -------------------------------------------------- |
| `POST $API_BASE/v1/systemone` | `decision-local`               | 16 384 tokenov na požiadavku, 2 súbežné požiadavky |
| `POST $API_BASE/v1/systemone` | `jev-openrouter`               | 262 144 tokenov podľa OpenRouter, iba text         |
| `POST $API_BASE/v1/systemone` | `gemini-decision-2-openrouter` | 262 144 tokenov podľa OpenRouter                   |

```
curl -X POST "$API_BASE/v1/systemone" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "decision-local",
    "state": "Customer wrote: I was charged twice for my order and want my money back.",
    "questions": {
      "is_refund_request": {"type": "noul", "instructions": "Is the customer asking for a refund?"}
    }
  }'
```

Odpoveď obsahuje odpoveď na každú otázku pod jej menom, napr. `{"is_refund_request": {"type": "noul", "noul": 0.98}}`. Typy otázok sú `noul`, `choice` a `score`. Viac v [LiteLLM dokumentácii](https://docs.litellm.ai/docs/decisions).

Pre Jev od TypeSafe zmeň v ukážke iba `model` na `jev-openrouter`. Stojí $0,042 za milión vstupných tokenov, výstup je zadarmo. Alias ide vždy na najnovšiu verziu, takže sa výsledky môžu časom zmeniť.

Pre Gemini Decision 2 od Google zmeň `model` na `gemini-decision-2-openrouter`. Stojí $0,10 za milión vstupných tokenov, výstup je zadarmo. Verzia je pevná, nemení sa sama.

Jev ide mimo fakulty

Dáta idú cez OpenRouter k firme TypeSafe. Pole `provider` (aj `"zdr": true`) sa pri `/v1/systemone` zahodí bez upozornenia, takže ZDR si tu nevynútiš. Citlivé dáta sem neposielaj.

Používaj alias

Pri lokálnej službe vždy posielaj `"model": "decision-local"`. Názov fyzického modelu sa môže po výmene zmeniť, preto naň v kóde nespoliehaj, ani na hodnotu poľa `model` v odpovedi.

## Rozpoznávanie entít (NER)

Model `otter-ner` ([whoisjones/otter-cross-mmbert](https://huggingface.co/whoisjones/otter-cross-mmbert)) nájde v texte entity, napríklad osoby a miesta. Volá sa cez `/v1/chat/completions`, ale nie je to konverzačný model. Do `content` správy daj JSON ako reťazec:

- `text`: text, v ktorom hľadáš entity,
- `labels`: typy entít, ktoré chceš nájsť (ľubovoľné názvy, napr. `person`, `location`),
- `threshold`: minimálne skóre, od ktorého sa entita vráti (napr. `0.5`).

```
curl "$API_BASE/v1/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "otter-ner",
    "messages": [{
      "role": "user",
      "content": "{\"text\": \"Maroš Šefčovič visited Brussels.\", \"labels\": [\"person\", \"location\"], \"threshold\": 0.5}"
    }]
  }' | jq '.choices[0].message.content | fromjson'
```

Odpoveď v `choices[0].message.content` je tiež JSON ako reťazec:

```
{
  "model": "whoisjones/otter-cross-mmbert",
  "entities": [
    {"text": "Maroš Šefčovič", "label": "person", "start": 0, "end": 14, "score": 0.98},
    {"text": "Brussels", "label": "location", "start": 23, "end": 31, "score": 0.82}
  ]
}
```

`start` a `end` sú pozície znakov v poslanom `text`. Ak do `content` dáš obyčajný text namiesto JSON, Otter použije predvolené typy entít.

V Pythone vytvor `content` cez `json.dumps({...})` a odpoveď načítaj cez `json.loads(response.choices[0].message.content)`.

## Označ svoju aplikáciu

Lokálne modely zdieľame všetci. Aby správcovia serverov videli, čo práve vyťažuje GPU, pridaj ku každej požiadavke hlavičku `X-LiteLLM-Application` s názvom svojej aplikácie alebo projektu. Hlavička nie je povinná, volanie funguje aj bez nej.

Názov zvoľ krátky a stále rovnaký, bez diakritiky a medzier, napríklad `bp-novak-rag`. Nedávaj doň osobné ani citlivé údaje.

```
curl "$API_BASE/v1/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-LiteLLM-Application: bp-novak-rag" \
  -d '{
    "model": "nemochonk-nano-95b-a7b",
    "messages": [{"role": "user", "content": "Ahoj!"}]
  }'
```

V Pythone cez knižnicu `openai` ju nastavíš raz pre všetky volania:

```
from openai import OpenAI

client = OpenAI(
    base_url=f"{API_BASE}/v1",
    api_key=API_KEY,
    default_headers={"X-LiteLLM-Application": "bp-novak-rag"},
)
```

Cez knižnicu `litellm` ju pridaj do každého volania:

```
response = litellm.completion(
    model="openai/nemochonk-nano-95b-a7b",
    messages=[{"role": "user", "content": "Ahoj!"}],
    api_key=API_KEY,
    api_base=API_BASE,
    extra_headers={"X-LiteLLM-Application": "bp-novak-rag"},
)
```

Čo ešte vidia správcovia serverov

Pri lokálnych modeloch posielame na server aj názov tvojho API kľúča, ID používateľa, ID a názov tímu, alias modelu a ID požiadavky. Ak v požiadavke pošleš pole `user` alebo ID relácie, uvidia aj tie. Samotný API kľúč neposielame. Pri modeloch cez OpenRouter tieto hlavičky nepridávame.

## Ukážka

```
import litellm

response = litellm.completion(
    model="openai/claude-haiku-5.5-fiit",
    messages=[{"role": "user", "content": "Ahoj!"}],
    api_key=API_KEY,
    api_base=API_BASE,
)
print(response.choices[0].message.content)
```
