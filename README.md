# Денис Якушанов

**Инженер по безопасности приложений (AppSec) · Москва**

Год работал в Bixis. Проверял веб-приложения и API перед релизами, проводил ревью кода и разбирал результаты SAST, DAST и SCA. Вместе с разработчиками проверял исправления.

Ищу работу в Application Security на полный день. Пишу на Python и JavaScript, автоматизирую проверки в CI/CD.

[Портфолио](https://fieldwork-f3k-portfolio.off122.chatgpt.site/ru) · [English portfolio](https://fieldwork-f3k-portfolio.off122.chatgpt.site/) · [Telegram](https://t.me/lapsusS1) · [LinkedIn](https://www.linkedin.com/in/denisyakushanov/)

## Избранные проекты

### [LabSite](https://github.com/fant3k/labsite-showcase) · тренажёр для ревью кода

Подготовил 147 заданий на русском и английском языках. Участник отмечает проблемные строки и объясняет решение. Сервер проверяет ответ, а тест в GitHub Actions следит, чтобы эталоны не попали в клиентскую сборку.

В [примере с корзиной](https://fieldwork-f3k-portfolio.off122.chatgpt.site/ru?example=extra#labsite) видно, как валидатор отклоняет файл с лишним полем. Можно убрать имя файла или восстановить исходный вариант. В браузере работает та же [проверка структуры каталога](https://github.com/fant3k/labsite-showcase/blob/main/src/catalog-contract.js), что и в [22 автотестах](https://github.com/fant3k/labsite-showcase/tree/main/test).

[Открыть тренажёр](https://project-lab-site.vercel.app/) · [Пример проверки каталога для локального запуска](https://github.com/fant3k/labsite-showcase/tree/main/examples)

### Repo Health · 4-е место в треке Yandex Cloud на ЛЦТ 2026

Был капитаном команды и спроектировал сервис оценки каталога SourceCraft, в котором команда проанализировала 25 954 репозитория. Запретил сканеру читать по символическим ссылкам файлы за пределами рабочей копии. Написал регрессионный тест для README, исходного кода и файла зависимостей.

[Как устроена защита сканера](https://fieldwork-f3k-portfolio.off122.chatgpt.site/ru#how-repo) · [Сравнить три отчёта команды](https://fieldwork-f3k-portfolio.off122.chatgpt.site/repo-health/ru#compare)

### [Vulnerable Notes Lab](https://github.com/fant3k/vulnerable-notes-lab) · контроль доступа

Создал восемь заданий по ревью кода на Python и SQLite с разборами на двух языках. Исправил ошибку доступа к чужим заметкам, добавив проверку владельца в SQL-запрос.

[Проверить, что чужая заметка недоступна](https://fieldwork-f3k-portfolio.off122.chatgpt.site/ru?reader=guest#notes) · [Тесты доступа](https://github.com/fant3k/vulnerable-notes-lab/blob/main/tests/test_ownership.py)

### [TabShift](https://github.com/fant3k/tabshift) · оценка моделей на данных EMBER2024

Сравнил пять моделей на данных за 52 недели. У LightGBM при фиксированном пороге число ложных тревог на 10 000 безопасных файлов Win64 выросло со 181 до 331. Это средние за первые и последние восемь недель. За тот же период ROC AUC изменился с 0,9985 до 0,9958.

[Сравнить периоды на графике](https://fieldwork-f3k-portfolio.off122.chatgpt.site/ru#tabshift) · [Отчёт](https://github.com/fant3k/tabshift/blob/main/REPORT.md) · [Данные по неделям](https://github.com/fant3k/tabshift/blob/main/results/report/tabshift-win64.csv) · [Проверить расчёты на Python](https://github.com/fant3k/tabshift/blob/main/analysis/win64_csv.py)

## Другие проекты

- [SSH Log Analyzer](https://github.com/fant3k/ssh-log-analyzer) — утилита для анализа журналов OpenSSH. В репозитории есть синтетический журнал, четыре правила и экспорт отчётов в JSON и CSV.
- [T-Lab · Yambda RecSys](https://fieldwork-f3k-portfolio.off122.chatgpt.site/ru#project-case-recsys) — отборочное задание по музыкальным рекомендациям. [Отчёт и сравнение пяти методов](https://github.com/fant3k/case-recsys/blob/main/report/REPORT.md).
- [Все 14 проектов](https://fieldwork-f3k-portfolio.off122.chatgpt.site/ru#index)

## Образование и практика

Учусь в РТУ МИРЭА по направлению «Фундаментальная информатика и информационные технологии». Профиль — искусственный интеллект и машинное обучение. Ожидаемый выпуск в 2028 году.

- 1-е место на CodeGuard CTF, участие в WatCTF F25, полуфинал алгоритмического трека True Tech Champ.
- Завершил 9 курсов [Google Cybersecurity](https://www.coursera.org/professional-certificates/google-cybersecurity) на Coursera. В портфолио есть [пять сертификатов за отдельные курсы](https://fieldwork-f3k-portfolio.off122.chatgpt.site/ru#certificate-google).

**Инструменты** · Burp Suite, OWASP ZAP, Semgrep, Trivy, Gitleaks, Docker, GitHub Actions.

**Разработка** · Python, JavaScript, SQL, Bash.

**Языки** · Русский — родной, английский C1, испанский B1.
