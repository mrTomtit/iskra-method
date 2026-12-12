# Как опубликовать

## 1. GitHub

1. Создай на github.com/mrTomtit пустой репозиторий `iskra-method` — без README, без лицензии: они уже есть в этой папке.
2. В этой папке выполни:

```
git init -b main
git add .
git commit -m "Метод «Искра»: публикация 1.0"
git remote add origin https://github.com/mrTomtit/iskra-method.git
git push -u origin main
```

## 2. Zenodo (автоматический архив через GitHub)

1. Войди на zenodo.org через GitHub.
2. Settings → GitHub → найди репозиторий `iskra-method` и включи переключатель.
3. В GitHub создай Release: тег `v1.0.0`, название «Метод «Искра», версия 1.0».
4. Через минуту Zenodo заберёт архив, прочитает `.zenodo.json` и выдаст DOI.
5. Вставь DOI в `README.md`, `VERSION.md` и `CITATION.cff`, затем запушь:

```
git add . && git commit -m "DOI 10.5281/zenodo.XXXXXXX" && git push
```

В `CITATION.cff` после публикации добавь две строки рядом с `repository-code`:

```
doi: "10.5281/zenodo.XXXXXXX"
url: "https://doi.org/10.5281/zenodo.XXXXXXX"
```

## 3. Проверка после публикации

- `git status` — чисто; `git log --oneline -3` — тег и DOI в истории.
- На Zenodo: запись открыта, лицензия CC BY 4.0, тип Publication → Article, связана с `10.5281/zenodo.25107199`.
- Скачай архив с Zenodo и сверь состав: `article-ru.md`, `README.md`, `LICENSE`, `CITATION.cff`, `VERSION.md`.

## 4. Хабр (по желанию)

Текст для поста — `article-ru.md`. В публикации убрать шапку «Пакет публикации…» и таблицу файлов, финальную строку с автором оставить. Лицензия текста — CC BY 4.0, в конце поста — ссылка на DOI.
