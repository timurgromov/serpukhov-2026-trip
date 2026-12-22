# AGENTS

Ты работаешь только в проекте `serpukhov-2026-trip` — отдельном публичном сайте короткого семейного маршрута Москва → Серпухов → Москва.

## Website design

UI route v1.7: интервью до макетов, модель. product-design-ux/marketing-launch → контент/карта страниц, SEO → design-atlas.
MotionSites: find & send 3–5 links + uses in chat before mockups/code even if delegated.
15–25→6–8, log, 6+ отрисованных направлений, ссылки. Жди выбора/явной делегации.
Motion→frontend-design, admin/CRM/dashboard→ui-ux-pro-max.
21st aiGenerationEnabled→21st-ai, generated HTML draft.
web-interface-guidelines frontend-responsive-layout-audit responsive-qa-gate web-ui-verify ui-change-proof.
Lead/event→live.

## Code quality

<!-- ponytail:start -->
Ponytail 1.2.0 route. Code: `ponytail`; hard bug: `diagnosing-bugs`;
review/audit: `ponytail-review`/`ponytail-audit`; domain/design: `domain-modeling`/`codebase-design`.
Large/unclear: `task-architect`; context waste: `context-audit`; retro: `retro`; explicit `$autopilot`.
`ruslan-project-workflows:<skill>` or `~/.codex/skills/<skill>/SKILL.md`. Project checks, `TASKS.md`, release rules.
<!-- ponytail:end -->

## Hard Rules

- Не добавлять точный домашний адрес: публичная стартовая точка — только район Солнцево.
- Не публиковать телефоны, фамилии, данные бронирований, номера автомобиля и другие приватные данные.
- Не смешивать этот маршрут с проектом `bali-2026-trip` или бизнес-репозиториями.
- Не выдавать непроверенное расписание за подтверждённое.

## Source Of Truth

`src/data/trip.json` — единый источник карты, тайминга, альтернатив, проживания и ссылок.

Если меняется маршрут, одновременно проверить:

- порядок точек и линии карты;
- тайминг обоих дней;
- часы работы;
- статус обязательной/optional точки;
- логику ночёвки и возврата к 17:00.

## Workflow

1. Проверить `git status`.
2. Читать `README.md`, `PROJECT_SPEC.md`, `TASKS.md`, `UX.md`.
3. Перед контентными изменениями читать `src/data/trip.json`.
4. После изменений запускать `npm run build`.
5. Просматривать всю страницу на desktop и mobile, проверять карту, фильтры и ссылки.
6. Перед commit проверить diff, `.gitignore`, secrets и временные артефакты.
