# Mijn planner

Persoonlijke planner met agenda (dag/week/maand, herhalende afspraken), to-do (vandaag & morgen, deze week, algemeen), deadlines en gewoontes.

- **Frontend:** één `index.html` (HTML, CSS, JavaScript zonder framework), gehost via GitHub Pages
- **Opslag en synchronisatie:** [Supabase](https://supabase.com) (Postgres + login + realtime), beveiligd met Row Level Security zodat alleen de eigenaar zijn gegevens ziet
- **Installeren:** iPhone → Safari → Deel → *Zet op beginscherm*; Mac → Safari → Archief → *Voeg toe aan Dock*

De publieke Supabase-sleutel in `index.html` mag openbaar zijn; de beveiliging zit in de databaseregels.
