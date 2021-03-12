```bash

# Создать клон репозитория локально
git clone <github repo>

# Проверить удаленный репо для пуша
git remote

# Пуш новой ветки в удаленный репо, если она не создана
git push --set-upstream origin <название ветки>

# Создать новую ветку и перейти на нее
git checkout -b <branch_name>

# Проверить, какие файлы игнорируются (добавлено в .gitignore)
git status --ignored
```