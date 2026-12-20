# Отчёт по ДЗ 5

Работа на 8 баллов.

## 4. Проверка готового сервера
Запустил сервер в папке `starter` командой `.venv/bin/python server.py --host 127.0.0.1 --port 8000`. Запросы отправил из второй вкладки терминала.

```bash
curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"artem-client","version":"1.0"}}}'
curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

- `initialize` — `200 OK`, сервер согласовал версию `2025-11-25`.
- `notifications/initialized` — `202 Accepted`, тело пустое, `content-length: 0`.
- `tools/list` — `200 OK`, в списке появился `ping`. Поле `properties` в его `inputSchema` было пустым, поэтому для вызова я передал пустой объект.
- `tools/call` — `200 OK`, результат `pong`, `"isError":false`.

## 6. Поиск аудитории
В [tools.py](starter/tools.py) добавил поиск по расписанию. При точном совпадении идентификатора функция возвращает аудиторию. Если совпадений нет, она возвращает «Клуб не найден». В [server.py](starter/server.py) зарегистрировал `lookup_club_room` рядом с `ping`.

Запустил тесты командой `.venv/bin/python -m unittest discover -s tests -v`.

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok
Ran 4 tests in 0.003s
OK
```

После перезапуска `tools/list` показал `ping` и `lookup_club_room`. В схеме поиска `club_id` — обязательный параметр типа `string`.

```bash
curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
curl -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Для `orbit` сервер вернул `Б-204`, для `ORBIT` — «Клуб не найден». В обоих ответах статус `200 OK` и `"isError":false`.

## 8. Docker

[Dockerfile](starter/Dockerfile) устанавливает зависимости и копирует файлы сервера и расписание. Сервер в контейнере слушал порт 8000. На Mac этот порт был занят, поэтому для запросов использовался адрес `127.0.0.1:18080`.

```bash
docker build -t hw5-mcp .
docker run --rm -d --name hw5-mcp-check -p 127.0.0.1:18080:8000 hw5-mcp
```

Вывод `docker ps --filter name=hw5-mcp-check` из того же сеанса.

```text
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                       NAMES
6470771f01c2   hw5-mcp   "python server.py --…"   12 seconds ago   Up 12 seconds   127.0.0.1:18080->8000/tcp   hw5-mcp-check
```

Результаты запросов к `http://127.0.0.1:18080/mcp`.

```text
initialize: 200 OK, protocolVersion = 2025-11-25
notifications/initialized: 202 Accepted, content-length: 0
tools/list: 200 OK, ping и lookup_club_room
tools/call с orbit: 200 OK, Б-204, isError = false
tools/call с ORBIT: 200 OK, Клуб не найден, isError = false
```

[Вывод проверки Docker](docker-output.txt)
