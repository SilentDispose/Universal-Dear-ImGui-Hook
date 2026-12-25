# Что нового

База: v2.0.10 + фикс гонки MinHook (мьютекс в `platform.cpp` уже внутри).
Распакуй архив в корень репозитория — файлы лягут на свои места, потом коммит и пуш.

## 1. `menuKey = -1` / `unloadKey = -1` — клавиша выключена

```cpp
config.menuKey = -1;    // клавиша меню не ставится, не опрашивается
config.unloadKey = -1;  // клавиша выгрузки не ставится, F11 больше не выгружает
```

Раньше для этого ставили `0`, он тоже продолжает работать. Теперь `-1` и `0`
оба означают «выключено»: код клавиши вообще не читается, `GetAsyncKeyState(-1)`
не вызывается.

Меню при этом открывается как раньше — через `uih::SetMenuOpen(true)`,
например по команде `/ws`, `/graphics`, `/bell`.

## 2. Колбэк WndProc

В `Config` добавилось поле `wndProc` (только Windows). Оно вызывается для
каждого сообщения окна: сначала твой колбэк, потом ImGui, потом игра.

```cpp
bool MyWndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam, LRESULT* result) {
    // Пример: своя клавиша
    if (msg == WM_KEYDOWN && wParam == VK_F1) {
        uih::SetMenuOpen(!uih::IsMenuOpen());
        *result = 0;
        return true;  // проглотить: игра это сообщение не увидит
    }
    return false;     // пропустить дальше как обычно
}

uih::Config config = {};
config.menuKey = -1;
config.unloadKey = -1;
config.wndProc = &MyWndProc;
uih::Start(config);
```

Правила:
- `return true` — сообщение проглочено, игра и ImGui его не видят, в `WndProc`
  вернётся `*result`.
- `return false` — сообщение идёт дальше как обычно.
- Не вызывай ImGui из колбэка и не блокируйся — рисуй только в `render`.

## Файлы в архиве

| Файл | Что изменено |
|---|---|
| `include/uih.h` | `-1` в комментариях, поле `wndProc` в `Config` |
| `src/uih.cpp` | `KeyPressed` не опрашивает клавишу `<= 0`, предупреждения в `Start()` |
| `src/windows/platform.cpp` | `IsKeyDown` / `MenuInputDown` с проверкой `> 0` (+ твой мьютекс) |
| `src/windows/input.cpp` | вызов `wndProc` в `WndProc` перед ImGui и игрой |
| `src/linux/platform.cpp` | та же проверка `> 0` для Linux |

## После распаковки

```cmd
git add .
git commit -m "Add -1 key disable and wndProc callback"
git push origin master
git tag -d v2.0.10
git push origin :refs/tags/v2.0.10
git tag v2.0.10
git push origin v2.0.10
```

Тег надо переставить, иначе плагины с `GIT_TAG v2.0.10` скачают старую версию
без этих изменений. Потом удали `build/` у плагинов и пересобери.
