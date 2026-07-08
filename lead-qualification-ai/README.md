# Lead Qualification AI — Blueprint & Design

> **Stato: progettazione completata, non ancora implementato in produzione.**
> Questo repository documenta l'architettura e la logica di un sistema di qualificazione automatica lead. È stato validato concettualmente con Antigravity (simulazione/prototipo di design) ma non è stato ancora costruito come workflow n8n funzionante.

## Cosa fa (per design)

Sistema che riceve lead da un form contatti, li classifica automaticamente in 3 categorie di priorità, e attiva una risposta diversa per ciascuna — con l'obiettivo (da validare in produzione) di eliminare l'intervento manuale per la maggior parte dei casi a bassa priorità.

**Target clienti:** agenzie marketing, studi professionali, e-commerce, consulenti — chiunque riceva lead da form e perda tempo a qualificarli manualmente.

## Logica di classificazione

Il sistema incrocia due segnali:

1. **Budget dichiarato** (numerico, dal form)
2. **Specificità del messaggio** (valutata da un LLM tramite structured output: `specifico` / `generico` / `vago`, in base a presenza di obiettivi chiari, KPI o tempistiche)

| Categoria | Criteri (combinazione di budget + specificità) | Azione prevista |
|---|---|---|
| Caldo | Budget alto e/o messaggio specifico | Notifica immediata al team + email personalizzata per call |
| Tiepido | Budget medio e/o interesse generico | Email con 2 domande mirate + aggiunta a CRM |
| Freddo | Budget basso e/o messaggio vago | Email di downsell (corso gratuito / consulenza oraria) |

La logica esatta di incrocio (come i due segnali si combinano nei casi limite, es. budget alto + messaggio vago) è definita a livello di Code Node e verrà affinata durante l'implementazione.

## Architettura prevista (n8n)

```
Webhook (form) 
  → LLM: analisi semantica del messaggio (structured output JSON)
  → Code Node: incrocio budget + specificità → categoria_lead
  → Switch (3 rami)
      ├─ Caldo   → Notifica Slack/Telegram + LLM email personalizzata → Gmail
      ├─ Tiepido → LLM email con domande mirate → Gmail → CRM (tag "Tiepido")
      └─ Freddo  → LLM email downsell → Gmail (nessuna notifica team)
```

**Stack previsto:** Webhook + LLM (Claude/Gemini) + Switch n8n + Gmail + Slack/Telegram + CRM

## Caso d'uso — Case Study

Persona di riferimento: *Giulia T., founder di un'agenzia di marketing digitale a Roma*.

> ⚠️ **Nota sui dati**: i numeri seguenti sono stime simulate costruite per validare l'idea prima della build, non misurazioni da un sistema in produzione.

| Metrica | Prima (processo manuale) | Dopo (stimato) |
|---|---|---|
| Tempo di prima risposta | 6–12 ore | ~2 secondi |
| Tasso di conversione lead caldi | 18% | 31% |
| Lead freddi monetizzati (downsell) | 0% (ignorati) | 12% |

## Perché è qui nonostante non sia costruito

Questo progetto dimostra capacità di design end-to-end di un workflow di automazione: definizione della logica di business, architettura dei nodi, prompt engineering per la classificazione, e stima di impatto — competenze rilevanti indipendentemente dallo stato di implementazione.

**Cosa manca per renderlo un prodotto reale:**
- Costruzione del workflow in n8n
- Definizione precisa della logica di incrocio nei casi limite
- Test con dati reali (attualmente le metriche di impatto sono stime simulate, non misurate)
- Integrazione CRM da definire in base al cliente target

## Prossimi passi

Se e quando questo progetto verrà implementato, questo README verrà aggiornato con: link al workflow n8n funzionante, screenshot/demo, e dati reali di performance al posto delle stime.
