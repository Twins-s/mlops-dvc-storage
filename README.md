# mlops-dvc-storage

Хранилище DVC для лабораторных работ курса «Технологии MLOps» (вариант 6,
Default of Credit Card Clients).

Регистрация на DagsHub закрыта, поэтому S3-хранилище DagsHub заменено этим
репозиторием. Структура каталога `files/md5/…` — стандартная раскладка
удалённого хранилища DVC 3: объекты адресуются по MD5-хешу содержимого.

* **Чтение** (`dvc pull`, в том числе в GitHub Actions): HTTP-remote
  `https://raw.githubusercontent.com/Twins-s/mlops-dvc-storage/main`,
  токен не нужен.
* **Запись** (`dvc push`): в локальный клон этого репозитория
  (remote `storage-push`, путь задаётся через `dvc remote add --local`),
  затем `git push` клона. Скрипт `scripts/dvc_push.py` в репозиториях
  лабораторных делает оба шага.

Вручную файлы здесь не редактируются.
