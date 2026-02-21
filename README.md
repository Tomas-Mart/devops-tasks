# DevOps Тестовые задания

## Инициализация проекта

```bash
# Создаем главную папку проекта devops-tasks
mkdir devops-tasks

# Переходим в неё
cd devops-tasks

# Инициализируем Git-репозиторий
git init

# Создаем две отдельные папки для каждого задания
mkdir git-task
mkdir docker-task
```

## Задание 1: Git
**Требование:** Создать репозиторий с файлом main.md, в котором будет 5 последовательных коммитов.

**Команды:**

```bash
cd git-task

echo "# Мой проект" > main.md
git add main.md
git commit -m "git-task: commit 1 - добавлен заголовок"

echo "## Введение" >> main.md
git add main.md
git commit -m "git-task: commit 2 - добавлен раздел Введение"

echo "Это текст введения, описывающий цели проекта." >> main.md
git add main.md
git commit -m "git-task: commit 3 - добавлен текст во введение"

echo "## Основная часть" >> main.md
git add main.md
git commit -m "git-task: commit 4 - добавлен раздел Основная часть"

echo "Здесь находится подробное описание реализации и архитектуры." >> main.md
git add main.md
git commit -m "git-task: commit 5 - добавлен текст в основную часть"
```

## Задание 2: Docker
**Требование:** Запустить 5 статических сайтов для домена tomas-mart.ru в одной сети:

1. tomas-mart.ru
2. git.tomas-mart.ru
3. java.tomas-mart.ru
4. doc.tomas-mart.ru
5. site.tomas-mart.ru

**Команды:**

```bash
cd docker-task
mkdir -p sites/{"tomas-mart.ru","git.tomas-mart.ru","java.tomas-mart.ru","doc.tomas-mart.ru","site.tomas-mart.ru"}
echo '<h1>Main Site - tomas-mart.ru</h1>' > sites/tomas-mart.ru/index.html
echo '<h1>Git Subdomain - git.tomas-mart.ru</h1>' > sites/git.tomas-mart.ru/index.html
echo '<h1>Java Subdomain - java.tomas-mart.ru</h1>' > sites/java.tomas-mart.ru/index.html
echo '<h1>Doc Subdomain - doc.tomas-mart.ru</h1>' > sites/doc.tomas-mart.ru/index.html
echo '<h1>Site Subdomain - site.tomas-mart.ru</h1>' > sites/site.tomas-mart.ru/index.html
```

**Команды для запуска:**

```bash
# Запустите контейнеры
docker-compose up -d

# Проверка статуса контейнеров
docker-compose ps

# Зайдите в контейнер основного домена
docker exec -it tomas-mart.ru sh

# Внутри контейнера выполните ping до каждого поддомена
ping git.tomas-mart.ru
ping java.tomas-mart.ru
ping doc.tomas-mart.ru
ping site.tomas-mart.ru

# Выйдите из контейнера
exit
```

**Проверка в браузере:**

- http://localhost:8081 — tomas-mart.ru
- http://localhost:8082 — git.tomas-mart.ru
- http://localhost:8083 — java.tomas-mart.ru
- http://localhost:8084 — doc.tomas-mart.ru
- http://localhost:8085 — site.tomas-mart.ru