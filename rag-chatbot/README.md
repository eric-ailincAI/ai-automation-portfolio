# RAG Chatbot — TechNova Customer Support & Lead Qualification

> **Stato: funzionante e testato su n8n.**
> Sistema di assistenza clienti automatizzato che legge le email in arrivo, risponde usando una knowledge base aziendale (RAG), ed estrae automaticamente dati di qualificazione lead.

## Cosa fa

Riceve email dei clienti su Gmail e, senza intervento umano:

1. Analizza il tono del messaggio (arrabbiato / confuso / neutro)
2. Recupera le informazioni pertinenti da una knowledge base FAQ aziendale tramite ricerca semantica (RAG)
3. Genera una risposta personalizzata, rispettando regole di tono definite (es. empatia in caso di reclami)
4. Estrae dati strutturati dal messaggio (budget, prodotto d'interesse)
5. Salva tutto su Google Sheets per tracciamento
6. Risponde automaticamente nello stesso thread email del cliente

**Caso d'uso target:** aziende che ricevono email di supporto/richieste commerciali e vogliono automatizzare la prima risposta senza perdere qualità né lead in target.

## Architettura

```
Gmail Trigger (nuova email)
  → AI Agent — Sentiment Analysis (classifica tono)
  → AI Agent — RAG con Qdrant (recupera FAQ pertinenti + genera risposta)
  → AI Agent — Structured Output Parser (estrae budget e prodotto in JSON)
  → Google Sheets (salva riga: data, email, tono, budget, prodotto, risposta)
  → Gmail Reply (risponde nel thread originale)
```

**Stack tecnico:**
- **Orchestrazione:** n8n (self-hosted, Docker)
- **Modelli AI:** Google Gemini (Chat + Embeddings)
- **Vector Store:** Qdrant (persistente — knowledge base FAQ aziendale)
- **Output strutturato:** Structured Output Parser per estrazione entità (budget, prodotto) senza valori `undefined`
- **Integrazioni:** Gmail (trigger + reply), Google Sheets (log dati)

## Dettagli implementativi rilevanti

- L'email del mittente viene estratta pulendo il campo `From` con regex: `match(/<([^>]+)>/)[1]`
- L'output dell'AI Agent per l'estrazione entità arriva come stringa JSON e va parsato esplicitamente (`JSON.parse(...)`) prima di poterne leggere i campi
- La risposta Gmail usa `Plain Text` come tipo email per preservare correttamente punti elenco e a capo nella risposta generata dall'AI
- Il Vector Store è passato da una versione iniziale in RAM (Simple Vector Store, usata per validare il meccanismo RAG di base) a Qdrant persistente per l'uso in produzione

## Test superati

| Componente | Risultato |
|---|---|
| Gmail Trigger | Rileva correttamente nuove email in arrivo |
| Sentiment Analysis | Classifica il tono del cliente |
| RAG con Qdrant | Recupera le FAQ pertinenti alla domanda |
| Structured Output Parser | Estrae budget e prodotto senza errori |
| Google Sheets | Salva tutti i dati correttamente |
| Gmail Reply | Risponde nel thread corretto |

> Nota: i test confermano il corretto funzionamento end-to-end del workflow. Metriche quantitative di performance (tempo medio di risposta, volume gestito, tasso di accuratezza) non sono ancora state misurate e verranno aggiunte dopo un ciclo di test dedicato.

## Limiti attuali e sviluppi futuri

- Nessun filtro anti-spam: email automatiche/newsletter vengono processate come richieste reali
- Nessuna integrazione CRM: i dati restano su Google Sheets, non su HubSpot/Pipedrive
- Nessuna notifica proattiva al team per lead ad alta priorità (es. Slack/Telegram)
- Solo ambiente locale/self-hosted — non ancora deployato su infrastruttura cloud per uso con clienti reali
- Metriche di performance quantitative da misurare in un ciclo di test dedicato

## Perché è rilevante

Questo progetto dimostra un'automazione RAG end-to-end funzionante: dalla ricezione della richiesta, al recupero di conoscenza aziendale specifica, alla generazione di risposta contestuale, fino all'estrazione dati per uso commerciale — senza intervento manuale nel ciclo standard.
