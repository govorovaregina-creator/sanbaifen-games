# SANBAIFEN • HSK 3 — интерактивные тесты

`test.html?t=<id>` — универсальный шаблон: читает `data/<id>.json`, картинки `img/<id>/`, аудио `audio/<id>/`.
Новый тест (урок, промежуточный, итоговый): положить JSON + медиа и добавить строку в массив `T` в `index.html`.

Генератор для уроков: `/workspace/hsk-tools/v2/web/make_hsk3_json.py N` (данные `work/HSK3/LTnn/testnn_data.py`).

## Схема JSON
```
{id, level, title, title_zh, note, pass_score:180, max_score:300,
 sections:[{id, name, zh, minutes, parts:[{title, zh, instr, pics?:[{let,src}], bank?:[{let,zh}],
   groups:[{audio?, text?, note?, items:[ITEM]}]}]}]}
ITEM: {n, type, ans, ...}
  pic    — выбор картинки из part.pics
  choice — opts:[{let,zh}], q? (вопрос/★)
  bank   — q (с «（　　）»), q2?, выбор буквы из part.bank
  char   — q с «（）», ru (подсказка), ans = иероглиф (автопроверка)
  sent   — img, word, model, max:2 (самооценка 0/1/2 по образцу)
```
Баллы: в каждом разделе сумма баллов / максимум × 100 (округление); итог — сумма разделов (300), порог 180.
Аудио запускается один раз (повтор уже в записи); таймер на раздел; результат сохраняется в localStorage (`sbf_hsk3_<id>`).
