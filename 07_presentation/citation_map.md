# Карта цитирования для презентации

Статус: финальная карта цитирования для сборки презентации и подготовки защиты. Карта связывает тезисы слайдов с локальными файлами и источниками.

| Слайд | Тезис на слайде | Локальный файл-основание | Источник для внутритекстовой ссылки |
|---:|---|---|---|
| 0 | Тема, формат и ФИО | `01_research_design/topic_and_problem.md`; `00_readme/work_plan.md`; `07_presentation/slides_text.md` | Внутренние файлы НИР; внешняя ссылка не требуется. |
| 1 | ИИ использовался по Варианту 2, результаты проверялись | `00_readme/ai_usage_declaration.md`; `10_ai_usage_log/README.md`; `10_ai_usage_log/fragments/*.md`; текущий фрагмент этапа 8 | `tmp/.нир/task.md`, раздел "Заявление об использовании ИИ". |
| 2 | McKinsey Lilli: более 500 000 запросов в месяц и до 30% экономии времени | `02_real_world_evidence/business_context.md`; `02_real_world_evidence/evidence_table.md`; `02_real_world_evidence/source_notes.md` | McKinsey, "Rewiring the way McKinsey works with Lilli", проверено 26.05.2026. |
| 2 | PwC раскрывает более 3 000 внутренних сценариев применения ИИ | `02_real_world_evidence/business_context.md`; `02_real_world_evidence/evidence_table.md` | PwC, "PwC US and UK firms enter agreement with OpenAI", 29.05.2024. |
| 2 | Использование ИИ в профессиональных сервисах растет, но измерение эффекта отстает | `02_real_world_evidence/business_context.md`; `02_real_world_evidence/evidence_table.md` | Thomson Reuters Institute, "AI in Professional Services Report 2026", 09.02.2026. |
| 3 | В письменных профессиональных задачах ИИ сокращает время и повышает качество | `04_article_cards/article_02.md`; `03_literature_search/final_5_empirical_articles.md`; `06_guides/table_2_literature_analysis.md` | Noy & Zhang (2023), `Science`, DOI: 10.1126/science.adh2586. |
| 3 | В реальной рабочей среде ИИ повышает продуктивность, особенно у менее опытных сотрудников | `04_article_cards/article_03.md`; `05_anchor_articles/anchor_article_2.md` | Brynjolfsson, Li & Raymond (2025), `The Quarterly Journal of Economics`, DOI: 10.1093/qje/qjae044. |
| 3 | Эффект GPT-4 у консультантов зависит от границы возможностей ИИ | `04_article_cards/article_01.md`; `05_anchor_articles/anchor_article_1.md`; `05_anchor_articles/comparative_analysis_table_3.md` | Dell'Acqua et al. (2026), `Organization Science`, DOI: 10.1287/orsc.2025.21838. |
| 4 | Контекст, объект, основной и дополнительный исследовательские вопросы | `01_research_design/topic_and_problem.md`; `01_research_design/research_question.md`; `06_guides/table_4_research_question_design.md` | Внутренний исследовательский дизайн; внешний источник не требуется для формулировки собственного вопроса. |
| 5 | Основные постулаты теории соответствия задачи и технологии | `01_research_design/theory_choice.md`; `01_research_design/theory_lenses_and_constructs.md`; `08_sources/references.md` | Goodhue & Thompson (1995), `MIS Quarterly`, DOI: 10.2307/249689. |
| 6 | Компоненты-механизмы: требования задачи, функциональность технологии, соответствие, использование и результативность | `01_research_design/theory_choice.md`; `01_research_design/theory_lenses_and_constructs.md` | Goodhue & Thompson (1995); уточнение для генеративного ИИ основано на Dell'Acqua et al. (2026), Noy & Zhang (2023), Doshi et al. (2025). |
| 7 | Компоненты-понятия и исследовательская модель: характеристики задачи, возможности и ограничения ИИ, уровень соответствия, продуктивность, качество и риск доработок | `01_research_design/construct_definitions.md`; `01_research_design/genai_task_technology_fit_model.md`; `11_argumentation/main_argument.md`; `11_argumentation/contribution.md` | Goodhue & Thompson (1995); Dell'Acqua et al. (2026); Noy & Zhang (2023); Doshi et al. (2025). |
| 8 | Выбран последовательный дизайн с качественным ядром, интервью и задачными карточками | `10_research_methodology/selected_strategy_decision_log.md`; `10_research_methodology/qualitative_survey_strategy.md`; `06_guides/table_4_research_question_design.md` | Методологическое решение НИР; научная опора: Goodhue & Thompson (1995), Dell'Acqua et al. (2026), Brynjolfsson, Li & Raymond (2025). |
| 9 | Данные собираются на уровне конкретной задачи: требования, роль ИИ, результаты и условия применения | `10_research_methodology/selected_strategy_decision_log.md`; `01_research_design/theory_lenses_and_constructs.md`; `01_research_design/genai_task_technology_fit_model.md` | Goodhue & Thompson (1995); NIST AI 600-1 (2024) для рисков. |
| 10 | Анализ строится через кодирование, профили задач, присвоение уровня соответствия и явно указанный набор ПО для анализа данных | `10_research_methodology/selected_strategy_decision_log.md`; `10_research_methodology/methodology_options_matrix.md`; `06_guides/table_4_research_question_design.md` | Методологическое решение НИР; внешняя ссылка нужна только при объяснении теоретических конструктов: Goodhue & Thompson (1995). |
| 11 | Теоретический вклад: уточнение теории соответствия задачи и технологии для генеративного ИИ | `11_argumentation/contribution.md`; `11_argumentation/main_argument.md`; `06_guides/table_5_argument_map.md`; `06_guides/table_6_argument_refinement.md` | Goodhue & Thompson (1995); Dell'Acqua et al. (2026); Boussioux et al. (2024); Doshi et al. (2025). |
| 12 | Практический вклад: модель выбора задач, режимов применения и снижения риска доработок | `11_argumentation/contribution.md`; `01_research_design/genai_task_technology_fit_model.md`; `06_guides/table_5_argument_map.md`; `06_guides/table_6_argument_refinement.md` | McKinsey, PwC, Deloitte, Bain, Thomson Reuters Institute (2026) как бизнес-контекст; NIST AI 600-1 (2024) как риск-профиль; научная опора: Dell'Acqua et al. (2026), Doshi et al. (2025). |

## Проверенные аудиторские основания

| Этап | Вердикт | Файл |
|---|---|---|
| 2. Научная литература | `PASS_GATE_2_SCIENTIFIC_LITERATURE` | `10_ai_usage_log/fragments/2026-05-26_gate2_scientific_literature_auditor.md` |
| 3. Опорные статьи | `PASS_GATE_3_ANCHOR_ARTICLES` | `10_ai_usage_log/fragments/2026-05-26_gate3_anchor_articles_auditor.md` |
| 4. Бизнес-контекст | `PASS_GATE_4_BUSINESS_CONTEXT` | `10_ai_usage_log/fragments/2026-05-26_gate4_business_context_auditor.md` |
| 5. Теория и методология | `PASS_GATE_5_THEORY_METHODOLOGY` | `10_ai_usage_log/fragments/2026-05-26_gate5_theory_methodology_auditor.md` |
| 6. Гайды | `PASS_GATE_6_GUIDES` | `10_ai_usage_log/fragments/2026-05-26_gate6_guide_auditor.md` |
| 7. Аргументация и вклад | `PASS_GATE_7_ARGUMENT_CONTRIBUTION` | `10_ai_usage_log/fragments/2026-05-26_gate7_argument_auditor.md` |
