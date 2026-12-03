
# ODS Classic ML — Практические задания

[![Course](https://img.shields.io/badge/Course-ODS%20Classic%20ML-blue?style=for-the-badge)](https://ods.ai/tracks/classic-models-autumn25)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

Репозиторий содержит выполненные домашние задания в рамках курса **[ODS Classic ML](https://ods.ai/tracks/classic-models-autumn25)** (осень 2026). Курс посвящён классическим моделям машинного обучения: линейным моделям и ансамблям деревьев решений на табличных данных.

## 📚 О курсе

**ODS Classic ML** — это открытый курс от Open Data Science, который охватывает:

*   **Тема 1. Линейные модели:** линейная и логистическая регрессия, метрики классификации, валидация, генерация признаков.
*   **Тема 2. Деревья и их ансамбли:** построение деревьев, случайный лес, градиентный бустинг.
*   **Тема 3. Дополнительные темы:** интерпретация моделей, A/B-тесты, кластеризация и снижение размерности.

Курс читают Иван Комаров (КоронаТех, НГУ), Артём Шевляков (ТюмГУ), Дмитрий Лапочкин (НГУ) и Георгий Туркия (НГУ).

## 📂 Структура репозитория

| № | Папка | Тема | Статус |
| :--- | :--- | :--- | :--- |
| 01 | [`01-linear-regression`](https://github.com/a44morningstar/ods-classic-ml-practice/tree/main/01-linear-regression) | Линейная регрессия | ✅ Выполнено |
| 02 | [`02-logistic-regression`](https://github.com/a44morningstar/ods-classic-ml-practice/tree/main/02-logistic-regression) | Логистическая регрессия и метрики классификации | ✅ Выполнено |
| 03 | [`03-data-processing-and-ml`](https://github.com/a44morningstar/ods-classic-ml-practice/tree/main/03-data-processing-and-ml) | Выбор модели, предобработка данных, признаки | ✅ Выполнено |
| 04 | [`04-decision-trees`](https://github.com/a44morningstar/ods-classic-ml-practice/tree/main/04-decision-trees) | Деревья решений и построение дерева | ✅ Выполнено |
| 05 | [`05-random-forest`](https://github.com/a44morningstar/ods-classic-ml-practice/tree/main/05-random-forest) | Виды деревьев, классификация и случайный лес | ✅ Выполнено |
| 06 | [`06-gradient-boosting`](https://github.com/a44morningstar/ods-classic-ml-practice/tree/main/06-gradient-boosting) | Градиентный бустинг | ✅ Выполнено |
| 07 | [`07-model-interpretation`](https://github.com/a44morningstar/ods-classic-ml-practice/tree/main/07-model-interpretation) | Интерпретация моделей | ✅ Выполнено |

## 🛠 Инструменты

В заданиях используются следующие библиотеки и инструменты:

*   **Python 3.12**
*   **pandas, NumPy** — обработка и анализ данных
*   **scikit-learn** — модели машинного обучения
*   **statsmodels** — статистическое моделирование
*   **Matplotlib, Seaborn** — визуализация данных
*   **missingno** — анализ пропущенных значений
*   **Jupyter Notebook** — интерактивная среда для выполнения заданий

## 🚀 Как запустить

1.  Клонируйте репозиторий:
```bash
git clone https://github.com/a44morningstar/ods-classic-ml-practice.git
```

2. Создайте и активируйте виртуальное окружение (рекомендуется)

```bash
python -m venv venv
```

**Активация окружения:**

* **Linux / macOS:**
  ```bash
  source venv/bin/activate
  ```
* **Windows (cmd):**
  ```bash
  venv\Scripts\activate
  ```
* **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```

### 3. Установите зависимости

```bash
pip install pandas numpy scikit-learn statsmodels matplotlib seaborn missingno jupyter
```

### 4. Запустите Jupyter Notebook

```bash
jupyter notebook
```

Откройте ноутбук в интересующей папке и выполните ячейки.

## 👤 Автор

**Anastasia Kuzmina**

* GitHub: [@a44morningstar](https://github.com/a44morningstar)

## 📄 Лицензия

Проект создан в учебных целях. Вы можете свободно использовать код для обучения и справки.