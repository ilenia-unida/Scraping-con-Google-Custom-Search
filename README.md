# 🤖 Flusso Automatico: Sourcing Dati da LinkedIn con AI (Gemini)

Un workflow di **Data Sourcing e Integrazione AI**, costruito con **n8n**, che automatizza la ricerca di profili specifici (es. "SEO Specialist") su LinkedIn. Il flusso utilizza l'Intelligenza Artificiale di Google Gemini per analizzare i risultati della ricerca e estrarre dati puliti, archiviandoli in un database Airtable.

## ✨ Caratteristiche & Funzionalità

* **Trigger Schedulato:** 🕒 Il flusso si avvia automaticamente all'orario prestabilito (es. ogni giorno alle 17:00).
* **Web Scraping Legale:** 🌐 Ricerca su Google Custom Search API, limitando i risultati ai profili LinkedIn.
* **Intelligenza Artificiale (Gemini):** 🧠 Utilizza un nodo **AI Agent** collegato al modello **Google Gemini** per analizzare il testo non strutturato (snippet di Google) e formattarlo in un array JSON pulito (Nome, Posizione, URL).
* **Gestione Errori Professionale:** ⚖️ Implementa un nodo **If** per deviare il flusso e registrare un record di errore in una tabella Airtable separata se la ricerca non produce risultati.
* **Archiviazione Strutturata:** 📊 Salva i dati finali puliti e limitati (solo 5 risultati per esecuzione) in una tabella Airtable.

## 🚀 Struttura del Flusso (11 Passaggi)

Questo flusso dimostra una pipeline dati completa:

1.  **Schedule Trigger:** Avvia la ricerca.
2.  **Edit Fields:** Imposta la `keyword` da ricercare (es. "SEO Specialist").
3.  **HTTP Request:** Esegue la ricerca su Google Custom Search API.
4.  **If:** Verifica se ci sono risultati validi.
5.  **Pulizia risultati Google Search (Code):** Estrae i dati base (Nome, Posizione, URL) dai risultati grezzi.
6.  **Prepara l'input per l'agent (Code):** Converte i dati in un formato leggibile dall'AI.
7.  **AI Agent & Google Gemini:** L'AI analizza e *normalizza* i dati in un array JSON puro.
8.  **Code Parser (Code):** Pulisce l'output JSON dell'AI.
9.  **Limita i risultati (Code):** Riduce il set di dati a un massimo di 5 record.
10. **Create a record (Airtable):** Salva i profili puliti nel database principale.
11. **No Results & Create a record1:** Ramo per la gestione errori (registra l'assenza di risultati).

## 📺 Video di Spiegazione

Per una spiegazione dettagliata del funzionamento, della logica e della configurazione dei nodi, specialmente l'integrazione AI, guarda il video qui sotto:

[Spiegazione dettagliata del flusso AI Sourcing su YouTube](https://youtu.be/BC6U6vJ5JsI)

## 🛠️ Requisiti

Per poter utilizzare questo flusso, dovrai configurare le seguenti credenziali nel tuo ambiente n8n:

* **HTTP Query Auth / Google Custom Search API**
* **Google Gemini (PaLM) API Account**
* **Airtable Personal Access Token Account**
