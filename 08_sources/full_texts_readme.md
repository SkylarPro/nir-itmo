# Полные тексты научных статей

Статус: финальный пакет полных текстов после аудита источников; используется для Таблиц 2-3, аргументации и презентации.

Дата проверки: **2026-05-26**.

## 1. Полные тексты пяти эмпирических статей

| # | Статья | Полный текст найден | Где лежит | Метаданные | Комментарий |
|---:|---|---|---|---|---|
| 1 | Dell'Acqua et al. (2026), `Organization Science` | Да | PDF: `08_sources/full_texts/pdfs/article_01_dellacqua_jagged_frontier_organization_science_2026.pdf`; извлеченный текст: `08_sources/full_texts/extracted_text/article_01_dellacqua_jagged_frontier_extracted_text.md` | `08_sources/full_texts/metadata/article_01_dellacqua_jagged_frontier_metadata.md` | Полный PDF авторской версии HBS сохранен. |
| 2 | Noy & Zhang (2023), `Science` | Да | PDF: `08_sources/full_texts/pdfs/article_02_noy_zhang_productivity_effects_science_2023_author_manuscript.pdf`; извлеченный текст: `08_sources/full_texts/extracted_text/article_02_noy_zhang_productivity_effects_extracted_text.md` | `08_sources/full_texts/metadata/article_02_noy_zhang_productivity_effects_metadata.md` | Авторская рукопись, согласованная с проверенной DOI-записью `Science`; не издательский PDF с журнальной версткой. |
| 3 | Brynjolfsson, Li & Raymond (2025), `QJE` | Да | PDF: `08_sources/full_texts/pdfs/article_03_brynjolfsson_li_raymond_generative_ai_at_work_qje_2025_green_oa.pdf`; извлеченный текст: `08_sources/full_texts/extracted_text/article_03_brynjolfsson_li_raymond_generative_ai_at_work_extracted_text.md` | `08_sources/full_texts/metadata/article_03_brynjolfsson_li_raymond_generative_ai_at_work_metadata.md` | Открытая авторская версия; журнальная запись проверена через Oxford Academic. |
| 4 | Boussioux et al. (2024), `Organization Science` | Да | PDF: `08_sources/full_texts/pdfs/article_04_boussioux_crowdless_future_organization_science_2024.pdf`; извлеченный текст: `08_sources/full_texts/extracted_text/article_04_boussioux_crowdless_future_extracted_text.md` | `08_sources/full_texts/metadata/article_04_boussioux_crowdless_future_metadata.md` | Полный авторский PDF, доступный через BU/HBS, сохранен. |
| 5 | Doshi et al. (2025), `Strategic Management Journal` | Да | PDF: `08_sources/full_texts/pdfs/article_05_doshi_bell_mirzayev_vanneste_strategic_decisions_smj_2025.pdf`; извлеченный текст: `08_sources/full_texts/extracted_text/article_05_doshi_bell_mirzayev_vanneste_strategic_decisions_extracted_text.md` | `08_sources/full_texts/metadata/article_05_doshi_bell_mirzayev_vanneste_strategic_decisions_metadata.md` | Открытый PDF Wiley/UCL Discovery. |

## 2. Метод извлечения текста

Для каждой финальной статьи сохранен полный PDF. Так как локальный автоматический инструмент извлечения текста из PDF в текущем окружении недоступен, дополнительно создано структурированное извлечение текста: библиографическая запись, цель, эмпирический дизайн, данные, результаты, роль в НИР и связь с теорией соответствия задачи и технологии.

Эти файлы извлеченного текста не заменяют полный PDF. Они служат аналитическим текстовым слоем для карточек статей и Таблицы 2. Полный текст для проверки лежит в `08_sources/full_texts/pdfs/`.

## 3. Полные тексты двух опорных статей

Этап 3 завершен. Опорные статьи для Таблицы 3: Dell'Acqua et al. (2026) и Brynjolfsson, Li & Raymond (2025). Обе статьи входят в корпус пяти финальных эмпирических статей Q1 или сопоставимого высокого уровня: Dell'Acqua et al. представлен как `article_01`, Brynjolfsson, Li & Raymond представлен как `article_03`.

Локальные доказательства полного текста для этих двух статей находятся в `08_sources/full_texts/pdfs/`, `08_sources/full_texts/extracted_text/` и `08_sources/full_texts/metadata/`. Завершение выбора и разбора подтверждено фрагментом `10_ai_usage_log/fragments/2026-05-26_gate3_anchor_articles_auditor.md` со статусом `PASS_GATE_3_ANCHOR_ARTICLES`.

## 4. Примечание о поддержке

Невалидный файл `reserve_doshi_hauser_creativity_science_advances_2024.pdf`, который был HTML-заглушкой загрузки, удален из финального пути доказательства и не считается полным текстом.
