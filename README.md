# Лабораторная работа №4. Облачное хранилище данных (Amazon S3)

## Цель работы
Познакомиться с сервисом **Amazon S3 (Simple Storage Service)** и отработать основные операции:

Познакомиться с сервисом Amazon S3 (Simple Storage Service) и освоить основные принципы работы с объектным хранилищем данных, включая создание публичных и приватных бакетов, загрузку и организацию объектов, выполнение операций через AWS CLI (копирование, перемещение, синхронизация), настройку версионирования и шифрования, использование режима статического веб-хостинга (S3 Static Website Hosting), а также применение Lifecycle-правил для автоматического архивирования и удаления устаревших данных.

---

## Шаг 1. Подготовка

1. Выбрала регион **eu-central-1 (Frankfurt)**.
2. На локальном компьютере создала рабочую директорию `s3-lab/`.
3. Внутри неё вручную создала структуру каталогов и файлов:

```
s3-lab/
├── public/
│   ├── avatars/
│   │   ├── user1.jpg
│   │   └── user2.jpg
│   └── content/logo.png
├── private/
│   └── logs/
│       └── activity.csv
└── README.md
```

4. Подготовила тестовые изображения и CSV-файл, которые использовались при загрузке в бакеты.

---

## Шаг 2. Создание бакетов

### Публичный бакет
- **Имя:** `cc-lab4-pub-k21`
- **Регион:** `eu-central-1 (Frankfurt)`
- **Object Ownership:** `ACLs enabled (Can be configured using ACLs)`

  <img width="468" height="248" alt="image" src="https://github.com/user-attachments/assets/6459773e-f396-4de0-8bdf-041ec4998a17" />

- **Block all public access:** сняла галочку (разрешила публичный доступ)

  <img width="468" height="216" alt="image" src="https://github.com/user-attachments/assets/058e8352-3d85-4140-b5b2-8a92241d9a56" />

- Подтвердила предупреждение и нажала **Create bucket**

  <img width="468" height="180" alt="image" src="https://github.com/user-attachments/assets/fdbe5dc4-1f6c-4882-938b-0d03a3be6b7a" />

- Аналогично создала приватный бакет с именем `cc-lab4-priv-kXX` (Но в **Block all public access:** галочку не снимала).

  <img width="468" height="209" alt="image" src="https://github.com/user-attachments/assets/1f0c52aa-7afb-44ad-9e55-7832b816370a" />

**Что значит “Block all public access”?**  
Эта опция блокирует любые публичные разрешения для бакета и его объектов.  
Для лабораторной работы я сняла галочку, чтобы можно было открывать изображения по прямым ссылкам.

**Результат:**  
Созданы два бакета — публичный и приватный.  
Режим `ACLs enabled` позволяет управлять доступом на уровне отдельных объектов, что удобно для демонстрации принципов S3.

---

## Шаг 3. Загрузка объектов через AWS Management Console

1. Перешла в бакет **cc-lab4-pub-k21**.
2. Открыла директорию **avatars/** и нажала **Upload**.
3. Выбрала файл **user1.jpg** из локальной папки `s3-lab/public/avatars/`.
4. В разделе **Permissions** установила флаг **Grant public-read access**, чтобы файл стал публичным.

   <img width="468" height="412" alt="image" src="https://github.com/user-attachments/assets/5046f002-2f5f-42e9-8de0-edb6072be257" />

5. Завершила загрузку кнопкой **Upload**.

   <img width="468" height="243" alt="image" src="https://github.com/user-attachments/assets/f84d1c8b-6074-49de-8949-5913aefd5823" />

6. Проверила, что у объекта появился **Public URL**, доступный без авторизации.

### Что такое object key и чем он отличается от имени файла?
**Object key (ключ объекта)** — это полный путь к объекту внутри бакета.  
Например:
```
avatars/user1.jpg
```
Здесь `user1.jpg` — это имя файла, а весь путь `avatars/user1.jpg` — **object key**.  
Ключ уникален в рамках бакета и задаёт структуру хранения, аналогичную пути в файловой системе.

---

## Шаг 4. Загрузка объектов через AWS CLI

1. Проверила, что AWS CLI установлен и настроен (команда `aws configure`).
2. Выполнила команду для загрузки второго аватара:
   ```bash
   aws s3 cp s3-lab/public/avatars/user2.jpg s3://cc-lab4-pub-k21/avatars/user2.jpg --acl public-read
   ```
   
   <img width="468" height="55" alt="image" src="https://github.com/user-attachments/assets/fe305205-05ac-42c7-a2dc-cc5718c08d42" />\

   
   <img width="468" height="102" alt="image" src="https://github.com/user-attachments/assets/b699dfae-4c3a-4c63-b51d-b8ea43b21b39" />

3. Загрузила логотип:
   ```bash
   aws s3 cp s3-lab/public/content/logo.png s3://cc-lab4-pub-k21/content/logo.png --acl public-read
   ```

   <img width="468" height="37" alt="image" src="https://github.com/user-attachments/assets/f94ac4cf-fb66-47de-8cf9-2a748b26eb1e" />\


   <img width="468" height="132" alt="image" src="https://github.com/user-attachments/assets/4cb43fbf-447b-48ce-b1f6-7c60a76517d8" />

4. Загрузила приватный файл без публичного доступа:
   ```bash
   aws s3 cp s3-lab/private/logs/activity.csv s3://cc-lab4-priv-k21/logs/activity.csv
   ```

   <img width="468" height="48" alt="image" src="https://github.com/user-attachments/assets/ba1113ff-0f5d-4477-947b-e1ebd32e247d" />

### Разница между командами `cp`, `mv` и `sync`
Команда `aws s3 cp` используется для копирования отдельных файлов или каталогов между локальной системой и бакетом S3, `aws s3 mv` — для перемещения файлов (копирует объект в новое место и удаляет оригинал), а `aws s3 sync` предназначена для синхронизации содержимого папок, при этом она копирует только новые или изменённые файлы, что удобно при регулярном обновлении данных между локальным хранилищем и S3.

### Параметр `--acl public-read`
Флаг `--acl public-read` делает объект публичным, предоставляя права чтения всем пользователям интернета.  
Без него доступ к файлу будет только у владельца бакета.

---

## Шаг 5. Проверка доступа к объектам

- Публичный объект доступен по ссылке:
  ```
  https://cc-lab4-pub-k21.s3.eu-central-1.amazonaws.com/avatars/user1.jpg
  ```
  В браузере открылось изображение.

  <img width="468" height="345" alt="image" src="https://github.com/user-attachments/assets/627bdc38-4eb1-417c-9c92-7333f1c30eb8" />

- Приватный объект:
  ```
  https://cc-lab4-priv-k21.s3.eu-central-1.amazonaws.com/logs/activity.csv
  ```
  При попытке открыть появилось сообщение **Access Denied**, что подтверждает корректные права доступа.

  <img width="468" height="103" alt="image" src="https://github.com/user-attachments/assets/6000cfc1-1bab-489c-ab01-a5449896a0ab" />

---

## Шаг 6. Включение версионирования объектов

1. В консоли AWS S3 открыла оба бакета — публичный и приватный.
2. Перешла во вкладку Properties → Bucket Versioning → Edit.
3. Включила опцию Enable versioning и сохранила изменения.

  <img width="468" height="175" alt="image" src="https://github.com/user-attachments/assets/49372412-d50d-4f99-b5f4-25f7b9d4e041" />\
  <img width="468" height="178" alt="image" src="https://github.com/user-attachments/assets/df3afdf8-ae21-4d4f-a656-16449785812e" />\
  <img width="468" height="56" alt="image" src="https://github.com/user-attachments/assets/babf66a3-3a30-48a4-a51a-844aa02b7f19" />


4. Изменила локальный файл logo.png и повторно загрузила его в бакет с тем же именем.

   <img width="468" height="51" alt="image" src="https://github.com/user-attachments/assets/f1f10d55-ee39-4c2c-a9e2-973658eef005" />

5. В разделе Versions появились две версии одного объекта: старая и новая.

   <img width="468" height="148" alt="image" src="https://github.com/user-attachments/assets/71445a7f-9195-48a2-b73a-9f65386b4991" />

**Что произойдёт, если выключить версионирование после его включения?**  
Если версионирование выключить, существующие версии останутся в бакете и будут доступны для просмотра и восстановления. Однако новые объекты или загрузки поверх существующих больше не будут создавать новые версии — S3 просто будет перезаписывать файл. Таким образом, версионирование нельзя полностью удалить, его можно только приостановить (режим Suspended).

---

## Шаг 7. Создание Lifecycle-правил для приватного бакета

1. Открыла приватный бакет → вкладка Management → Lifecycle rules → Create rule.

   <img width="468" height="248" alt="image" src="https://github.com/user-attachments/assets/ce324b28-5243-47c0-9682-d543ac44363e" />

2. Имя правила: logs-archive.
3. Префикс: logs/.

   <img width="468" height="422" alt="image" src="https://github.com/user-attachments/assets/c321fe10-444c-401b-aeb5-86735392d893" />

4. Добавила действия:
   - Transition → Standard-IA через 30 дней.
   - Transition → Glacier Deep Archive через 365 дней.
   - Expiration → удалить через 1825 дней (5 лет).

   <img width="468" height="275" alt="image" src="https://github.com/user-attachments/assets/d3a563a7-a1ec-4e1e-964f-bd3057babe24" />\


   <img width="468" height="221" alt="image" src="https://github.com/user-attachments/assets/ddb313d0-4890-4f3b-82c1-a1a6f0d6c287" />\


   <img width="403" height="499" alt="image" src="https://github.com/user-attachments/assets/e2f7578e-8d3b-4041-b0e0-e32ab962e379" />

5. Сохранила правило (Create rule).

   <img width="468" height="163" alt="image" src="https://github.com/user-attachments/assets/f403ba0a-1617-4cee-a265-eb9aa7502125" />

Теперь лог-файлы из папки logs/ будут автоматически переходить в более дешёвые классы хранения и удаляться через 5 лет.

**Что такое Storage Class в Amazon S3 и зачем они нужны?**  
Storage Class — это уровень хранения данных, определяющий стоимость, частоту доступа и скорость восстановления объектов. Например, S3 Standard используется для активных данных, Standard-IA для редко запрашиваемых, а Glacier или Deep Archive для архивов. Используя разные классы хранения и Lifecycle-правила, можно оптимизировать расходы на долговременное хранение информации.

---

## Шаг 8. Создание статического веб-сайта на базе S3

1. Создала новый бакет cc-lab4-web-k21.
   - Region: eu-central-1
   - Object Ownership: ACLs enabled
   - Block all public access: сняла галочку (разрешила публичность)
   - Нажала Create bucket.

   <img width="468" height="233" alt="image" src="https://github.com/user-attachments/assets/934c8752-f2da-432d-ae35-2e0369419324" />

2. После создания перешла во вкладку Properties → Static website hosting → Edit.

   <img width="468" height="91" alt="image" src="https://github.com/user-attachments/assets/cc11b685-3d40-473b-8977-e9b797ee33f3" />

3. Включила опцию Enable static website hosting.
4. 6. Настроила параметры:
   - Hosting type: Host a static website
   - Index document: index.html

   <img width="468" height="430" alt="image" src="https://github.com/user-attachments/assets/7524e5bd-f720-4cb6-af85-8e17de765cd8" />\


   <img width="468" height="71" alt="image" src="https://github.com/user-attachments/assets/0b6d5269-811e-4cf0-992e-7cb4062497a3" />


5. Скопировала файлы веб-сайта в бакет и установила для них права public-read.

   <img width="468" height="124" alt="image" src="https://github.com/user-attachments/assets/e2ab8533-6491-4d29-af8e-6dfa98c7e81f" />\


   <img width="468" height="208" alt="image" src="https://github.com/user-attachments/assets/1743ff86-45c5-434f-ab3a-70ed11f18088" />

6. Открыла ссылку на статический сайт, указанную в настройках — сайт успешно открылся.

    <img width="468" height="264" alt="image" src="https://github.com/user-attachments/assets/4312260f-bffe-4e75-a6c3-869728acf50f" />

**Вывод:**  
В ходе выполнения лабораторной работы была изучена структура и принципы работы объектного хранилища Amazon S3. Я создала публичный, приватный и веб-бакеты, загрузила объекты через консоль и AWS CLI, проверила различия в доступе и настроила автоматическое управление жизненным циклом данных с помощью Lifecycle-правил. Также было включено версионирование объектов и реализован статический веб-сайт на базе S3. В результате я научилась создавать, настраивать и администрировать облачные хранилища, понимать различия между уровнями хранения (Storage Classes) и применять их для оптимизации затрат и эффективного управления данными в AWS.
