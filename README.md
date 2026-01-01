# Git Шпаргалка

Краткая шпаргалка для Git.

---

##  Основные понятия

- **Репозиторий (repo)** — каталог, отслеживаемый Git.
- **Коммит (commit)** — моментальный снимок изменений.
- **Ветка (branch)** — независимая линия разработки.
- **Удалённый репозиторий (remote)** — версия проекта на сервере (например, GitHub или GitLab).
- **Индекс (staging area)** — промежуточная зона перед коммитом.

---

##  Установка и настройка

```bash
# Установка (пример для Ubuntu/Debian)
sudo apt install git

# Настройка имени и email
   git config --global user.name "Ваше Имя"
   git config --global user.email "ваш@email.com"


##  Инициализация проекта

# Создать новый репозиторий

- `git init`: Инициализация нового локального репозитория.
   git init

# Клонировать существующий репозиторий

- `git clone <репозиторий>`: Клонирование существующего репозитория.
   git clone https://github.com/user/repo.git


##  Работа с изменениями

# Проверить статус

- `git status`: Проверка состояния файлов в рабочем каталоге.
   git status

# Добавить файл в индекс

- `git add <файл>`: Подготовка файла для коммита.
   git add <файл>
   git add .          # все изменения

# Сделать коммит

- `git commit -m "Сообщение"`: Создание коммита с сообщением.
   git commit -m "Описание изменений"

# Посмотреть историю
   git log
   git log --oneline  # краткий формат


### Работа с удаленными репозиториями
- `git remote add origin <URL>`: Привязка удаленного репозитория.
   git remote add origin https://github.com/ваш-логин/git-cheatsheet.git
- `git push origin main`: Отправка изменений в удаленный репозиторий.
   git branch -M main
   git push -u origin main 

   git add .
   git commit -m "Обновление шпаргалки"
   git push

   ### Основы ветвления
   - `git branch`: Просмотр всех веток.
   - `git checkout -b <ветка>`: Создание и переключение на новую ветку.

### Ветвление
# Создать и переключиться на ветку
git checkout -b feature-branch

# Переключиться на ветку
git checkout main

# Слияние (merge)
git checkout main
git merge feature-branch

# Удалить ветку
git branch -d feature-branch

### Обновление из удалённого репозитория
git pull origin main


      

