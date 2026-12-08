# Changelog

Newest first. Each entry: date and title, then **EN** and **RU** with the same facts.

## 2026-12-03: licence changed to PolyForm Noncommercial 1.0.0

**EN**

- The whole repository moves from Apache-2.0 (code) and CC BY-SA 4.0 (documents and data) to the PolyForm Noncommercial License 1.0.0: read, use, change and share for non-commercial purposes with the credit, no commercial use. `LICENSE` is the official text with the Required Notice line, `LICENSE-docs` is gone, `NOTICE` lists what the licence does not cover (name and logo, firmware, ms4x-net, Infineon), every script carries the SPDX line and the Required Notice, `CITATION.cff` and `CONTRIBUTING.md` follow, `tests/test_repo.py` checks the licence text by hash.
- Copies obtained before this change stay under the old licences (README, "Licence").

**RU**

- Весь репозиторий переходит с Apache-2.0 (код) и CC BY-SA 4.0 (документы и данные) на PolyForm Noncommercial License 1.0.0: читать, использовать, менять и передавать можно в некоммерческих целях с указанием автора, коммерческое использование нельзя. `LICENSE` теперь официальный текст со строкой Required Notice, `LICENSE-docs` удалён, `NOTICE` перечисляет, чего лицензия не охватывает (имя и логотип, прошивки, ms4x-net, Infineon), в каждом скрипте строка SPDX и Required Notice, `CITATION.cff` и `CONTRIBUTING.md` обновлены, `tests/test_repo.py` проверяет текст лицензии по хэшу.
- Копии, полученные до этого изменения, остаются под прежними лицензиями (README, «Лицензия»).

## 2026-11-04: clean start

**EN**

- The repository starts here with one commit. What it holds: `tools/c166.py` (disassembler, assembler and code walker for the C166 core of the C167), `tools/ms4x_core.py` (`info`: program, labels, both CRC-16s next to the stored ones, on the 430069 the two 32-bit sums, stock or not, free area, patches of a TunerPro patchlist, differences against a stock image), documents 01-02 in English and Russian, tests on the 34 stock images of ms4x-net.
- New material is paused (README, "Status"); error reports are read and fixed.

**RU**

- Репозиторий начинается здесь одним коммитом. Что в нём: `tools/c166.py` (дизассемблер, ассемблер и обход кода для ядра C166 в C167), `tools/ms4x_core.py` (`info`: программа, метки, обе CRC-16 рядом с записанными, у 430069 две 32-битные суммы, заводская ли, свободная область, патчи патчлиста TunerPro, отличия от заводского образа), документы 01-02 на английском и русском, тесты на 34 заводских образах ms4x-net.
- Новое наполнение на паузе (README, «Статус»); сообщения об ошибках читаю и исправляю.
