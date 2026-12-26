# Денис Якушанов

**Инженер по безопасности приложений (AppSec) · Москва**

Год работал в Bixis. Проверял веб-приложения и API перед релизами, проводил ревью кода и разбирал результаты SAST, DAST и SCA. Вместе с разработчиками проверял исправления.

Ищу работу или стажировку в Application Security. Особенно интересны ревью кода и автоматизация проверок в CI/CD.

[Telegram](https://t.me/lapsusS1) · [LinkedIn](https://www.linkedin.com/in/denisyakushanov/) · [Демо LabSite](https://project-lab-site.vercel.app/)

## Избранные проекты

### [LabSite](https://github.com/fant3k/labsite-showcase) · тренажёр для ревью кода

Подготовил 147 заданий на русском и английском языках. Участник отмечает проблемные строки и объясняет решение. Сервер проверяет ответ, а тест в GitHub Actions следит, чтобы эталоны не попали в клиентскую сборку.

В открытом репозитории есть [проверка структуры каталога](https://github.com/fant3k/labsite-showcase/blob/main/src/catalog-contract.js), [учебный пример](https://github.com/fant3k/labsite-showcase/blob/main/examples/catalog.json) и [тесты](https://github.com/fant3k/labsite-showcase/blob/main/test/catalog.test.js). Для запуска достаточно Node.js.

### Repo Health · 4-е место в треке Yandex Cloud на ЛЦТ 2026

Был капитаном команды и спроектировал сервис оценки каталога SourceCraft, в котором около 26 тыс. репозиториев. Запретил сканеру читать по символическим ссылкам файлы за пределами рабочей копии. Написал регрессионный тест для README, исходного кода и файла зависимостей.

### [TabShift](https://github.com/fant3k/tabshift) · оценка моделей на данных EMBER2024

Сравнил пять моделей на данных за 52 недели. У LightGBM при фиксированном пороге число ложных тревог на 10 000 безопасных файлов Win64 выросло со 181 до 331. Это средние за первые и последние восемь недель. За тот же период ROC AUC изменился с 0,9985 до 0,9958.

[Отчёт](https://github.com/fant3k/tabshift/blob/main/REPORT.md) · [Проверка расчётов на Python](https://github.com/fant3k/tabshift/blob/main/analysis/review.py) · [Проверка на разных временных интервалах](https://github.com/fant3k/tabshift/blob/main/ERROR_ANALYSIS.md)

## Ещё два примера кода

- [SSH Log Analyzer](https://github.com/fant3k/ssh-log-analyzer) — утилита для анализа журналов OpenSSH. В репозитории есть синтетический журнал, четыре правила и экспорт отчётов в JSON и CSV.
- [Vulnerable Notes Lab](https://github.com/fant3k/vulnerable-notes-lab) — учебное приложение на Python и SQLite. Восемь сценариев с разборами на двух языках. Отдельные тесты на уровне БД проверяют, что заметку получает только владелец.

## Образование и практика

Учусь в РТУ МИРЭА по направлению «Фундаментальная информатика и информационные технологии». Профиль — искусственный интеллект и машинное обучение. Ожидаемый выпуск в 2028 году.

- 1-е место на CodeGuard CTF, участие в WatCTF F25, полуфинал алгоритмического трека True Tech Champ.
- Более 130 решённых заданий PortSwigger Web Security Academy.
- Google Cybersecurity Professional Certificate.

**Инструменты** · Burp Suite, OWASP ZAP, Semgrep, Trivy, Gitleaks, Docker, GitHub Actions.

**Разработка** · Python, JavaScript, SQL, Bash.

**Языки** · Русский — родной, английский C1, испанский B1.
