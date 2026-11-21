# Registo de Alterações (Changelog) — Jurisprudência Privada ETL (SharePoint & NLP)

Todas as alterações relevantes, pipelines de ingestão privada a partir do SharePoint, extração de texto, reconciliação de metadados e anonimização do STJ encontram-se documentadas neste ficheiro.

---

## [1.2.0] - 2026-11-20

### Corrigido
- **Normalização de Hífen para Barra no Número de Processo:**
  - O analisador de nomes de ficheiro (`filename-parser`) converte agora de forma consistente e canónica números com hífen (ex: `123-24.1YFLSB`) para a representação judicial oficial com barra (`123/24.1YFLSB`), evitando ficheiros duplicados no sistema de ficheiros e no Elasticsearch.
- **Formato Canónico de Secções Judiciais:**
  - Mapeamento uniforme das secções do tribunal com separador por ponto (ex: `1.ª Secção`) e suporte a *fallbacks* com expressões regulares para variações de escrita no SharePoint.

---

## [1.1.0] - 2026-10-25

### Adicionado
- **Extração Flexível de Nomes de Ficheiro do SharePoint:**
  - Suporte a múltiplos padrões de nomenclatura de minutas e acórdãos adotados pelos gabinetes dos juízes conselheiros e assessoria do STJ.
  - Normalização automática de valores com regras de correspondência ou valor de recurso (*fallback*).

---

## [1.0.0] - 2026-09-15

### Adicionado
- Ingestão contínua de documentos Word (`.docx`) a partir de bibliotecas cloud do Microsoft SharePoint (via Microsoft Graph).
- Extração de metadados judiciais e texto integral para preparação de anonimização e indexação no índice privado do STJ.
