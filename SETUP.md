# Установка профиля Cyan Meii

В архиве находятся файлы для репозитория профиля `cyanmeii/cyanmeii`.

## 1. Заменить файлы в репозитории

1. Распакуй архив.
2. Открой репозиторий https://github.com/cyanmeii/cyanmeii.
3. Загрузи `README.md` в корень репозитория, заменив старый файл.
4. Загрузи `.github/workflows/snake.yml`, сохранив структуру папок.
5. Сделай commit в ветку `master`.

В README уже указан GitHub username `cyanmeii`, менять его не нужно.

## 2. Включить GitHub Actions для Snake

1. В репозитории открой **Settings → Actions → General**.
2. В разделе **Workflow permissions** разреши запись в репозиторий (Read and write permissions), затем сохрани настройку.
3. Открой вкладку **Actions**.
4. Выбери **Generate Contribution Snake** → **Run workflow**.
5. После успешного запуска появится ветка `output`. В README картинка Snake начнёт отображаться после публикации SVG.

Workflow настроен на `master` и `main`, поэтому подходит для текущей ветки `master` и возможного перехода на `main`.

## 3. Музыкальный блок (необязательно)

Музыкальная карточка выключена, пока не задано имя пользователя Last.fm. Чтобы включить её:

1. Найди закомментированный блок `OPTIONAL` в `README.md`.
2. Замени `YOUR_LASTFM_USERNAME` на свой username Last.fm.
3. Удали строки `<!--` и `-->`, которые обрамляют Markdown-картинку.
4. Сохрани изменения.

Инструкция и параметры виджета: https://github.com/JeffreyCA/lastfm-recently-played-readme

## 4. Статистика

Карточки статистики используют сервис GitHub Readme Stats. Username уже задан. Карточки собирают данные из публичных репозиториев; если в аккаунте пока мало кода, языковая карточка может быть почти пустой.

Документация: https://github.com/anuraghazra/github-readme-stats
