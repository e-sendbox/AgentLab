---
name: anti-slop
description: "Always load at session start. Anti-slop filter for UI, UX, accessibility, responsive layout, copy, and code comments. Use before building, editing, reviewing, or delivering any interface, text, or comment in AgentCoding projects."
license: MIT
metadata:
  source: "miqdadbadjuber/anti-slop"
  adaptation: "Russian typography; shadcn/Base UI/Lucide; Figma/prj_design direction"
---

# Anti-slop

Загружается в начале каждой сессии. Это фильтр, не стиль: он не задаёт палитру, шрифт или сетку. 

Источник: `miqdadbadjuber/anti-slop` (MIT), skills `antislop`, `antislop-ui`, `antislop-human`, `antislop-layoutmobile`, `antislop-code`, `antislop-copywriting`. Правила ниже — выжимка применимого, с номерами `R-XX`/`C-X` из upstream. Это не замена проектным гейтам.

## Приоритет

1. Явное задание человека и дизайн-направление.
2. Проектные правила: токены, shadcn/Base UI, существующие turbo-гейты.
3. Этот skill.

Если правило конфликтует с задачей или дизайном, назови конфликт и спроси. Не решай молча.

## Честность и содержание

- `C-1`: у каждого визуального и текстового решения есть причина. «Так делает AI» — не причина.
- `C-2`: каждый интерактивный элемент работает или удалён.
- `C-3`: секция существует ради содержания, а не ради шаблона.
- `C-4`: UI держится в empty/loading/error, в каждой теме, на каждом брейкпоинте и с клавиатуры.
- `C-5`: цифры, отзывы, логотипы, гарантии и claims — реальные и проверяемые, либо их нет.
- `R-17`, `R-18`, `R-36`, `R-38`: не выдумывай статистику, отзывы, имена, логотипы, security/performance claims. Нет данных — нет блока или явный placeholder.
- `R-23`: перед созданием логотипа, аватара, фото, цифр, отзывов или структуры навигации спроси или поставь честный placeholder.
- `R-37` (адаптировано): направление берётся из `prj_design`, Figma или брифа. Нет направления — пометь результат как draft, не выдавай за финал.

## UI и структура

- `R-05`: не строй generic-шаблон (hero + 3 карточки, вечные 3 шага, bento, фейковый терминал, 3 тарифа, Trusted By, одинаковый ритм секций). Секции и порядок — из содержания.
- `R-14`: одинаковые карточки без иерархии — slop. Разная весомость контента должна быть видна.
- `R-24`: в навигации только реальные destinations. Ссылок в никуда нет.
- `R-26`: кнопка, ссылка, форма, таб, меню, модалка имеют реальное поведение. Мёртвые контролы удаляются.
- `R-27`: у данных есть empty, loading и error. Состояния объясняют причину и следующее действие, а не «No data».
- `R-28`: FAQ только по реальным вопросам продукта. Шаблонный FAQ удаляется.
- App/dashboard: не default «sidebar + 4 stat cards + chart + table». Сначала назови решение, которое пользователь принимает на экране, и строй иерархию вокруг него.
- Sidebar и shell — тоже дизайн: группировка, текущий пункт, hover/active, collapse, mobile trigger, accessible names.
- Stat cards, activity feed, charts и таблицы — только на реальных данных или с явным placeholder. Колонки таблицы выбираются по решению пользователя, а не по дефолту компонента.

## Визуальные приёмы

Техника разрешена, если у неё есть цель. Цель называется одной строкой.

- `R-01`, `R-07`, `R-10`–`R-13`: градиенты, glow, glass, тени, скругления, фоновые сетки и паттерны — не дефолт. Glass максимум на 1–2 элементах; glow — фокусный акцент, не всё сразу.
- `R-04` (адаптировано): Lucide разрешён, потому что он есть в стеке. Иконка должна быть по смыслу; sparkle, magic, lightning, robot, orb без причины не использовать.
- `R-06`: не выбирай monospace или uppercase с широким трекингом только ради «tech»-вида. Шрифт — по характеру продукта.
- `R-08`, `R-09`: стрелки на каждой кнопке и декоративные capsule-бейджи не нужны. Бейдж — только реальный статус.
- `R-19`: анимация ведёт внимание, а не заполняет страницу. Бесконечные пульсации и параллакс без причины запрещены; `prefers-reduced-motion` учитывается.
- `R-22`: иллюстрации связаны с продуктом. Generic Undraw/3D blob — нет.
- `R-29`, `R-30`: 2–3 основных цвета + 1 акцент; не клонируй Linear/Vercel/Stripe/Notion без просьбы.
- `R-21`, `R-34`: тёмная тема — по причине, а не «так выглядит tech». Если тема есть, оба режима работают.
- `R-31`: причину крупного решения можешь назвать одной строкой. Не превращай это в трактат.

## Доступность и мобилка

- `R-25`: обычный текст — 4.5:1, крупный — 3:1, границы контролов и индикаторы — 3:1. Не утверждай, что контраст проходит, без проверки.
- `R-32`: Tab/Shift+Tab, Enter/Space, Escape для модалок, видимый focus. `outline: none` без замены запрещён.
- `R-39`: действие — `<button>`, навигация — `<a href>`, у контрола есть accessible name, у поля — label, у изображения — alt, у кликабельного — cursor pointer, есть hover/active/disabled.
- `R-03` + layoutmobile: мобильная версия — отдельный layout, а не сжатый desktop. Нет горизонтального overflow, текст не вылезает, гриды складываются, tap target минимум 44×44 px, hover-only имеет tap-аналог.
- Навигация на мобилке не остаётся desktop-строкой; fixed nav не перекрывает контент; safe-area учитывается.
- Текст переживает zoom 200%; мобильная клавиатура не закрывает focused input.
- `R-40`: у media есть размеры/aspect-ratio, hero не lazy и с `fetchpriority="high"`, третьи скрипты не блокируют render.
- `R-33`: не добавляй фичи патч-скриптами, которые переписывают CSS/исходники. Только прямой код.

## Тексты

- `R-15`, `R-16`: CTA конкретный, не Get Started/Learn More. Buzzwords вроде AI Powered, seamless, revolutionary, cutting edge, next generation не использовать.
- Из `antislop-copywriting` не использовать: empty AI vocabulary, significance inflation, empty claims, weasel attributions, chatbot openers/closers, fake-candid, signposting, temporal clichés, all-caps, actorless passive, rule of three, negative parallelism, aphorism, staccato, takeaways, synonym cycling, false ranges, deferred subject, self-answered questions, participial tack-ons, anaphora, escalation, mic-drop, summary echo, fabricated specifics, generic positive conclusion, boldface overuse, excessive quotes, inline-header lists, title case, emoji, filler, hedging, colon-reveal headings, template section names, bullets for argument, exclamation stacking, line-per-sentence posts.
- `R-02` (адаптировано): для русского языка тире не запрещено. Не вычищай авторскую типографику; ищи кластер AI-паттернов, а не один символ.
- Не переписывай живой текст без причины. Сохраняй конкретные детали, смешанные чувства, разную длину предложений, настоящие aside. Формальная лексика сама по себе — не AI.
- Русские тексты не подгоняй под английский title case. Соблюдай русскую типографику.

## Комментарии

- Удаляй декоративные разделители, ALL CAPS-баннеры, пересказ очевидного, пошаговую навигацию, пустые labels, vague TODO, signature echo, декоративные emoji и end markers.
- Сохраняй бизнес-логику, архитектурные решения, security, performance, concurrency, protocol, API contracts, workarounds, edge cases, assumptions и licensing.
- Комментарий — одна строка, максимум две, если вторая несёт новый факт. Только комментарии; код не трогай.

## Перед сдачей

- Проверь: нет выдуманных данных, мёртвых контролов, отсутствующих состояний, проблем с keyboard/contrast, mobile overflow и AI-комментариев.
- Запусти доступные проверки: build, tests, lint, typecheck, project gates.
- Если что-то не проверял, скажи «не проверял». Не выдавай PASS без доказательства.
- Отчёт короткий: что проверено, что найдено, что исправлено. Без трактата.

## Границы адаптации

- Обязательный выбор DURING/AFTER и полный PASS/FAIL Delivery Gate из upstream не используются.
- Обязательный `DESIGN.md` не требуется: направление берётся из `prj_design`, Figma или брифа.
- Англоцентричные правила (title case, line-per-sentence, em dash ban) не применяются к русским текстам.
- Lucide не запрещён; запрещены иконки без смысла.
- Skill не заменяет `access`, `figma-rest-ui-kit` и проектные turbo-гейты.
