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