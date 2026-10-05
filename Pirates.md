# Практическое занятие: игра «Поиск клада» (Linux + MySQL + Tkinter)

## Идея

> Поле 10×10 из кнопок. Под кнопками спрятаны ориентиры (дерево, скала, пещера, река, болото) и один клад. Игрок вводит имя, при первом запуске создаётся пользователь, при повторном — загружается из БД вместе со своими очками. За 6 попыток нужно найти клад, ориентируясь по подсказкам. Результат сохраняется в MySQL.

### Код разбит на 4 файла:

> db.py — подключение к MySQL и работа с пользователями/очками

> logic.py — игровая логика (генерация поля, проверка хода)

> gui.py — Tkinter-интерфейс

> main.py — точка входа

## База данных для игры:
```sql
CREATE TABLE players (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL,
    total_score INT DEFAULT 0
);

CREATE TABLE games (
    id INT AUTO_INCREMENT PRIMARY KEY,
    player_id INT NOT NULL,
    score INT NOT NULL,
    attempts_used INT NOT NULL,
    played_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (player_id) REFERENCES players(id)
);
```

## Установки в wsl
```bash
sudo apt update
sudo mysql
sudo apt install mysql-server python3-tk -y
pip install mysql-connector-python
sudo service mysql start
```

### Тестирование tkinter
```bash
python3 -c "import tkinter; tkinter._test()"
```