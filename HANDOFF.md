# HANDOFF — 3x-ui (форк delaemdelo)

> Рабочий журнал по этому проекту. Апстрим: `MHSanaei/3x-ui` (remote `origin`).

## Что это
Панель управления Xray: мультипротокольный прокси-сервер (Vmess, Vless,
Trojan, Shadowsocks, Wireguard, Hysteria, ...). Go-бэкенд + Vite/React-фронтенд,
встраиваемый в бинарник через `go:embed` (`internal/web/dist/`).

## Требования к сборке (проверено)
| Инструмент | Версия | Примечание |
|---|---|---|
| Go | **1.27.5** (по go.mod) | ставить в /opt/go |
| Node | **>=26.0.0** (по frontend/package.json) | Node 22 НЕ подходит; ставился 26.15.1 через NodeSource |
| npm | >=11 | идёт с Node 26 |

## Порядок сборки
```bash
# фронтенд: генерация OpenAPI + Vite-бандл в internal/web/dist
cd frontend && npm install && npm run build

# Go-бинарник с встроенным фронтом
cd .. && go build -o x-ui .
```
Либо канонично: `make build` (= build-fe + go build ./...).

## Результат
- `x-ui` — ELF x86-64, ~115 МБ (Go + Xray-обвязка + весь фронтенд внутри).
- Запуск: через меню-скрипт `x-ui.sh` / systemd (`x-ui.service.*` в репо);
  `x-ui version` — не субкоманда, управление через сервис.

## Особенности / грабли
- `npm run build` = `npm run gen:api && vite build`; если запускать сборку
  ДО окончания `npm install` — «vite: not found» (ловили на практике).
- `make dist-stub` создаёт заглушку `internal/web/dist/.gitkeep` для сборки
  Go без фронта (так делает CI).
- Артефакты (x-ui, node_modules, internal/web/dist) в git не входят;
  после `git clean -fdX` пересборка ~10 мин (npm install + go build).
- Для боевого запуска нужен Linux-хост с systemd и root; в контейнере
  бинарник собирается, но панель не поднимается.
