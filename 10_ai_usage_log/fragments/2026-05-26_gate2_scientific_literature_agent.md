# Фрагмент декларации использования ИИ: Gate 2 Scientific Literature Agent

Дата: **2026-05-26**.

## Роль

Scientific Literature Agent, Gate 2 worker.

## Инструмент ИИ

OpenAI Codex / ChatGPT coding and research agent.

## Цель использования

Инструмент ИИ использовался для поиска, отбора и структурирования научной литературы по теме генеративного ИИ, продуктивности сотрудников, качества выполнения задач, knowledge work, professional services/consulting и логики соответствия задачи и технологии.

## Исходное задание

Пользователь поручил выполнить Gate 2: собрать longlist научных источников, проверить эмпиричность, Q1/top-tier качество, DOI/URL, legal full text, выбрать 5 финальных статей, сохранить full texts или extracted text, заполнить search protocol, screening, final five, article cards, Table 2, DOI/URL registry, references and full-text README.

## Затронутые файлы

- `03_literature_search/search_protocol.md`
- `03_literature_search/candidate_articles_longlist.md`
- `03_literature_search/screening_matrix.md`
- `03_literature_search/final_5_empirical_articles.md`
- `04_article_cards/article_01.md`
- `04_article_cards/article_02.md`
- `04_article_cards/article_03.md`
- `04_article_cards/article_04.md`
- `04_article_cards/article_05.md`
- `06_guides/table_2_literature_analysis.md`
- `08_sources/doi_and_url_registry.md`
- `08_sources/references.md`
- `08_sources/full_texts_readme.md`
- `08_sources/full_texts/pdfs/`
- `08_sources/full_texts/extracted_text/`
- `08_sources/full_texts/metadata/`
- `10_ai_usage_log/fragments/2026-05-26_gate2_scientific_literature_agent.md`

## Что было сгенерировано, переработано или проверено

ИИ был использован для:

- формулирования поисковых запросов;
- сравнения кандидатов по эмпиричности, качеству журнала, DOI, full text и близости к НИР;
- отбора финальных пяти статей;
- подготовки screening matrix;
- структурирования article cards;
- подготовки краткой Таблицы 2;
- создания DOI/URL registry and references;
- описания full-text evidence package and extraction limits.

## Процедуры фактчекинга

Проверка выполнялась через:

- publisher DOI pages: INFORMS, Science/AAAS, Oxford Academic, Wiley;
- bibliographic records for DOI and journal metadata;
- SCImago Journal & Country Rank pages for Q1/top-tier evidence;
- legal full-text sources: HBS/author PDFs, MIT/author PDF, green OA/arXiv version, BU/HBS-accessible PDF, Wiley/UCL Discovery open-access PDF;
- локальную проверку, что финальные full-text files are PDF documents.

## Критическая оценка полезности ИИ

ИИ был полезен для ускорения поиска, сравнения источников и приведения материалов к единому формату Gate 2. Ограничение применения ИИ состоит в том, что библиографические сведения, DOI, Q1 and full-text access не принимались как готовые утверждения без внешней проверки. Для каждой финальной статьи была отдельно зафиксирована дата проверки, DOI, publisher URL, full-text path and metadata.

## Маркировка сгенерированного контента

Сгенерированный и переработанный ИИ текст находится в перечисленных Gate 2 файлах. Перед использованием в презентации и гайдах его нужно считать материалом, подготовленным с применением ИИ, и при финальной сборке выделить согласно общей декларации НИР.
