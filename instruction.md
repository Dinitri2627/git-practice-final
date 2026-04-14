# Инструкция по работе с Git

## 1. Регистрация на GitHub и установка Git

### 1.1 Регистрация на GitHub
1. Перейдите на сайт [github.com](https://github.com).
2. Нажмите кнопку **Sign up**.
3. Введите email, пароль и имя пользователя.
4. Пройдите верификацию.
5. Подтвердите email по ссылке в письме.

### 1.2 Установка Git

#### Windows
Скачайте установщик с [git-scm.com](https://git-scm.com/download/win) и следуйте инструкциям.

#### macOS
`brew install git`

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install git
Пример вывода: Reading package lists... Done, затем Setting up git...

1.3 Первоначальная настройка
bash
git config --global user.name "Ваше Имя"
git config --global user.email "your_email@example.com"
Пример: git config --global user.name "Ivan Ivanov"

2. Команды для локальной работы с Git
2.1 Инициализация репозитория
bash
git init
Пример вывода: Initialized empty Git repository in /home/user/project/.git/

2.2 Проверка состояния
bash
git status
Пример вывода: On branch master / Untracked files: (use "git add <file>...")

2.3 Добавление файлов в индекс
bash
git add filename.txt      # добавить конкретный файл
git add .                 # добавить все файлы в текущей папке
Пример: git add README.md

2.4 Создание коммита
bash
git commit -m "Описание изменений"
Пример: git commit -m "Initial commit: added README"

2.5 Просмотр истории
bash
git log --oneline
Пример вывода:

a1b2c3d Initial commit: added README
d4e5f6g Added new feature
2.6 Ветки
bash
git branch new-feature      # создать ветку
git checkout new-feature    # переключиться на ветку
git checkout -b another     # создать и переключиться
git branch                  # список веток (текущая отмечена *)
git merge new-feature       # слить ветку new-feature в текущую
Пример: git checkout -b feature/header

2.7 Отмена изменений
bash
git restore file.txt        # отменить правки в файле (до последнего коммита)
git restore --staged file   # убрать файл из индекса (staging area)
git reset --soft HEAD~1     # откатить последний коммит, сохранив изменения в файлах
git reset --hard HEAD~1     # полностью отменить последний коммит и все изменения
Пример: git restore index.html
=======
3. Работа с удалённым репозиторием и форки
3.1 Клонирование
bash
git clone https://github.com/user/repo.git
3.2 Связывание с удалённым репозиторием
bash
git remote add origin https://github.com/user/repo.git
git remote -v
3.3 Отправка изменений (push)
bash
git push -u origin main
git push
3.4 Получение изменений (pull/fetch)
bash
git fetch origin
git pull origin main
3.5 Форки (Forks)
Алгоритм работы:

Нажать Fork на странице чужого репозитория.

Клонировать свой форк: git clone https://github.com/ваш_логин/репозиторий.git

Добавить связь с оригиналом: git remote add upstream https://github.com/автор/репозиторий.git

Создать ветку, внести изменения, запушить.

На GitHub создать Pull Request.

3.6 Актуализация форка
bash
git checkout main
git pull upstream main
git push origin main

