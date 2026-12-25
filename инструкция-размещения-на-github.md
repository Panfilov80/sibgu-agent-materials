# Инструкция по размещению проекта на GitHub

Проект: ИИ-агент-посредник по направлению подготовки (СибГУ им. М.Ф. Решетнева)  
Каталог проекта: `C:\Users\Huawei\Documents\MultiTool\Учебный проект`

## 1. Что понадобится

- Аккаунт GitHub: <https://github.com>.
- Git для Windows. В текущем окружении команда `git` пока не найдена, поэтому сначала установите Git:
  - через установщик с официального сайта: <https://git-scm.com/download/win>;
  - или через winget в PowerShell: `winget install --id Git.Git -e --source winget`.
- После установки закройте и снова откройте PowerShell, затем проверьте:
  ```powershell
  git --version
  ```
- Выберите видимость репозитория: `Private` (для внутренней работы) или `Public` (для открытой публикации). Перед публикацией проверьте, что в проекте нет паролей, токенов и персональных данных.

## 2. Подготовка проекта

1. Откройте PowerShell в папке проекта:
   ```powershell
   Set-Location "C:\Users\Huawei\Documents\MultiTool\Учебный проект"
   ```
2. Создайте в корне проекта файл `.gitignore` со следующим содержимым:
   ```gitignore
   .office-verify/
   ~$*
   *.tmp
   Thumbs.db
   .DS_Store
   ```
   Назначение: не отправлять в GitHub служебную папку проверки DOCX `.office-verify/`, временные файлы Word, начинающиеся с `~$`, и системный мусор.
3. Проверьте состав будущего репозитория:
   ```powershell
   Get-ChildItem -Force
   ```
   В репозиторий должны попасть инструкции, `competency-csv\`, `кейсы\`, `схема-взаимодействия-агентов.svg/.png`, `структура-проекта.md`, `протоколы-тестов.md`, `итоговый-отчёт-по-проекту.md`, `итоговый-отчет-по-проекту.docx` и исходные материалы.

## 3. Создание пустого репозитория на GitHub

1. Войдите в GitHub и нажмите **+ → New repository**.
2. Укажите имя, например `sibgu-agent-materials` (или другое латинское имя без пробелов).
3. Выберите видимость: **Private** или **Public**.
4. **Не добавляйте** README, `.gitignore` и лицензию при создании, если будете загружать готовую папку через Git — так репозиторий останется пустым и не возникнет конфликта первых коммитов.
5. Нажмите **Create repository**.
6. Скопируйте HTTPS-адрес вида:
   ```text
   https://github.com/<username>/<repo>.git
   ```

## 4. Инициализация Git в проекте

Выполните в PowerShell в папке проекта:

```powershell
git init -b main
git config user.name "Ваше Имя"
git config user.email "you@example.com"
```

Если команда `git init -b main` недоступна в вашей версии Git, выполните:

```powershell
git init
git checkout -b main
```

Проверьте, какие файлы будут добавлены, и создайте первый коммит:

```powershell
git status
git add .
git status
git commit -m "Первичное размещение проекта"
```

Проверка результата:

```powershell
git log --oneline -1
```

## 5. Подключение GitHub и отправка проекта

Замените `<username>` и `<repo>` на свои значения:

```powershell
git remote add origin https://github.com/<username>/<repo>.git
git remote -v
git push -u origin main
```

При запросе логина и пароля:

- логин — имя пользователя GitHub;
- пароль — **Personal Access Token (PAT)**, а не обычный пароль аккаунта GitHub.

Токен создаётся в GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens** (или Tokens classic). Для репозитория достаточно прав на чтение и запись содержимого (Contents: Read and write). Храните токен в менеджере учётных данных Windows/Git Credential Manager и не добавляйте его в файлы проекта.

После успешного `git push` откройте страницу `https://github.com/<username>/<repo>` и убедитесь, что файлы и папки проекта отображаются.

## 6. Если репозиторий на GitHub уже содержит README или другие файлы

Если при создании репозитория были добавлены README, `.gitignore` или лицензия, сначала подтяните удалённую историю, затем отправьте локальный коммит:

```powershell
git pull --rebase origin main
git push -u origin main
```

При конфликтах откройте указанные Git файлы, разрешите конфликт, затем выполните:

```powershell
git add .
git rebase --continue
git push -u origin main
```

## 7. Обновление проекта в дальнейшем

После изменения файлов:

```powershell
git status
git add .
git commit -m "Обновление материалов проекта"
git push
```

Если нужно обновить конкретные файлы, можно добавлять их выборочно:

```powershell
git add "инструкция-агент-по-направлению.md" "итоговая-инструкция-агента.md"
git commit -m "Актуализация инструкций"
git push
```

## 8. Частые проблемы

| Проблема | Решение |
|---|---|
| `git : Имя "git" не распознано` | Установите Git для Windows и перезапустите PowerShell; проверьте `git --version`. |
| `remote origin already exists` | `git remote set-url origin https://github.com/<username>/<repo>.git` |
| `Authentication failed` при push | Используйте Personal Access Token вместо пароля либо настройте SSH-ключ. |
| `Updates were rejected because the remote contains work` | Выполните `git pull --rebase origin main`, разрешите конфликты, затем `git push -u origin main`. |
| В статусе появляется `~$оговый-отчет-по-проекту.docx` | Это временный файл открытого Word-документа; закройте Word. Он исключён в `.gitignore`. |
| Служебная папка `.office-verify/` мешает | Она исключена в `.gitignore`; не добавляйте её в репозиторий. |
| В `git status` русские имена показаны escape-последовательностями | Можно выполнить `git config --global core.quotepath false` (только отображение имён). |

## 9. Альтернатива: загрузка через веб-интерфейс GitHub

Если Git CLI недоступен, можно создать репозиторий и нажать **Add file → Upload files**, перетащив папки и файлы проекта. Этот способ подходит для первичной публикации, но менее удобен для последующих обновлений и больших проектов. Служебные `.office-verify/` и временные `~$*.docx` загружать не следует.
