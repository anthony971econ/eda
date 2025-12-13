# Анализатор многомерных временных рядов с коинтеграцией и причинным анализом

Комплексный инструмент для анализа многомерных временных рядов с проверкой на коинтеграцию, оценкой моделей VAR, анализом причинности по Грэнджеру и генерацией синтетических макроэкономических данных.

## 🌟 Основные возможности
### 📊 Статистический анализ
+ Тест Дики-Фуллера на стационарность (ADF тест)

+ Парная коинтеграция по Энглу-Грейнджеру

+ Многомерная коинтеграция по Йохансену

+ Корреляционный анализ с визуализацией

### 🔍 Причинный анализ
+ Тест причинности по Грэнджеру для всех пар переменных

+ Матрица причинности с p-значениями

+ Детальные тесты между конкретными переменными

+ Декомпозиция дисперсии ошибки прогноза

### 📈 Моделирование и прогнозирование
+ Модели VAR с автоматическим выбором лагов

+ Функции импульсного отклика (IRF)

+ Прогнозирование на несколько периодов вперед

+ Генерация синтетических данных с контролируемыми свойствами

### 🎨 Визуализация и отчетность
+ Автоматическая генерация графиков (PNG)

+ Комплексные отчеты в текстовом формате

+ Матрицы корреляции и причинности

+ Графики прогнозов с доверительными интервалами

## 🚀 Быстрый старт
Установка зависимостей
```bash
pip install numpy pandas matplotlib statsmodels scipy
```
Запуск полного анализа
```python
python multivariate_ts_analyzer.py
```
Простое использование
```python
from multivariate_ts_analyzer import MultivariateTimeSeriesAnalyzer, SyntheticMacroDataGenerator

# 1. Генерация данных
generator = SyntheticMacroDataGenerator(n_observations=200)
data = generator.generate_cointegrated_series(n_series=4, coint_rank=2)

# 2. Анализ
analyzer = MultivariateTimeSeriesAnalyzer(data)

# 3. Проверка стационарности
for col in data.columns:
    result = analyzer.test_stationarity(data[col])
    print(f"{col}: Стационарность = {result['is_stationary']}")

# 4. Анализ причинности
causality_matrix = analyzer.analyze_granger_causality(maxlag=4)
print("Матрица причинности:")
print(causality_matrix.round(4))

# 5. Прогнозирование
analyzer.fit_var_model()
forecast = analyzer.forecast(steps=12)
```

## 📁 Структура проекта
```text
multivariate_ts_analyzer/
│
├── multivariate_ts_analyzer.py    # Основной скрипт
├── README.md                      # Документация (этот файл)
├── requirements.txt               # Зависимости (создать из установленных пакетов)
│
├── generated_macro_data.csv       # Пример сгенерированных данных
├── var_forecasts.csv             # Прогнозы модели VAR
├── var_generated_data.csv        # Данные VAR процесса
├── analysis_report.txt           # Полный отчет анализа
│
└── images/                       # Автоматически создаваемые графики
    ├── time_series_plots.png
    ├── forecast_plots.png
    ├── cointegration_analysis.png
    └── correlation_causality_matrix.png
```
## 🔧 Ключевые классы и методы
1. `MultivariateTimeSeriesAnalyzer`

Основной класс для анализа временных рядов.

Основные методы:
|Метод	|Описание	|Возвращает|
|---|---|---|
|`test_stationarity(series)`	|ADF тест на стационарность	|dict с результатами|
|`test_cointegration_pairwise()`	|Парная коинтеграция	|DataFrame p-values|
|`johansen_cointegration_test()`	|Многомерная коинтеграция	|dict с результатами|
|`analyze_granger_causality()`	|Матрица причинности	|DataFrame p-values|
|`test_granger_causality_between()`	|Тест между двумя переменными	|dict с деталями|
|`fit_var_model()`	|Оценка VAR модели	|dict с моделью|
|`forecast()`	|Прогнозирование	|DataFrame прогнозов|
|`get_irf()`	|Функции импульсного отклика	|dict с IRF|
|`calculate_variance_decomposition()`	|Декомпозиция дисперсии	|dict с результатами|

2. `SyntheticMacroDataGenerator`

Класс для генерации синтетических данных с различными свойствами.

Методы генерации:
|Метод	|Параметры|	Описание|
|---|---|---|
|`generate_cointegrated_series()`	|n_series, coint_rank, rho	|Коинтегрированные ряды|
|`generate_var_process()`	|n_series, lags, persistence	|VAR процесс|
|`generate_causal_structure()`	|n_series, causal_strength	|Данные с причинными связями|
|`add_structural_breaks()`	|data, n_breaks, break_size	|Добавление структурных breaks|
## 📊 Примеры использования
Пример 1: Полный анализ с генерацией отчета
```python
import pandas as pd
from multivariate_ts_analyzer import MultivariateTimeSeriesAnalyzer, SyntheticMacroDataGenerator

# Генерация данных
generator = SyntheticMacroDataGenerator(n_observations=250)
data = generator.generate_cointegrated_series(
    n_series=5, 
    rho=0.85,
    coint_rank=3,
    noise_level=0.2
)

# Добавление структурных изменений
data_with_breaks = generator.add_structural_breaks(data, n_breaks=2)

# Создание анализатора
analyzer = MultivariateTimeSeriesAnalyzer(data_with_breaks)

# Проверка стационарности
print("Результаты тестов стационарности:")
for col in data.columns:
    result = analyzer.test_stationarity(data[col])
    print(f"  {col}: p-value={result['p_value']:.4f}")

# Анализ причинности
print("\nАнализ причинности по Грэнджеру:")
causality_matrix = analyzer.analyze_granger_causality(maxlag=4)
print(causality_matrix.round(4))

# Прогнозирование
analyzer.fit_var_model(maxlags=8)
forecast = analyzer.forecast(steps=12)
print(f"\nПрогноз на 12 периодов: {forecast.shape}")
```
Пример 2: Анализ реальных финансовых данных
```python
import yfinance as yf

# Загрузка данных акций
tickers = ['AAPL', 'MSFT', 'GOOGL', 'AMZN', 'TSLA']
data = yf.download(tickers, start='2020-01-01', end='2023-01-01')['Adj Close']

# Логарифмические доходности
returns = np.log(data / data.shift(1)).dropna()

# Анализ
analyzer = MultivariateTimeSeriesAnalyzer(returns)

# Проверка коинтеграции
print("Тест коинтеграции Йохансена:")
johansen_result = analyzer.johansen_cointegration_test(lag=1)
print(f"Ранг коинтеграции: {johansen_result['suggested_ranks']}")

# Анализ причинности между акциями
print("\nПричинность по Грэнджеру (p-values):")
causality = analyzer.analyze_granger_causality(maxlag=3)
print(causality.round(4))
```
Пример 3: Генерация данных для тестирования
```python
from multivariate_ts_analyzer import SyntheticMacroDataGenerator

generator = SyntheticMacroDataGenerator(n_observations=300, random_seed=123)

# 1. Сильно коинтегрированная система
high_coint = generator.generate_cointegrated_series(
    n_series=6, 
    coint_rank=5,  # Высокая коинтеграция
    rho=0.9
)

# 2. Данные с причинной структурой
causal_data, causal_matrix = generator.generate_causal_structure(
    n_series=4,
    causal_strength=0.7
)

# 3. VAR процесс со структурными изменениями
var_data = generator.generate_var_process(
    n_series=5,
    lags=3,
    persistence=0.6
)
var_with_breaks = generator.add_structural_breaks(var_data, n_breaks=3)
```
## 📈 Методология анализа
1. Проверка стационарности
+ ADF тест: Проверка нулевой гипотезы о наличии единичного корня

+ Интерпретация: p-value < 0.05 → ряд стационарен

2. Коинтеграционный анализ
+ Engle-Granger: Тест парной коинтеграции

+ Johansen: Многомерный тест с определением ранга коинтеграции

+ Trace тест: Сравнение статистик с критическими значениями

3. Анализ причинности по Грэнджеру
+ Гипотеза: X не является причиной Y (H₀)

+ Тест: F-тест на значимость лагов X в уравнении для Y

+ Интерпретация: p-value < 0.05 → X является причиной Y

4. VAR моделирование
+ Выбор лагов: AIC/BIC критерии

+ Оценка: Метод максимального правдоподобия

+ Проверка: Анализ остатков, устойчивость

## 📊 Выходные файлы
Скрипт автоматически создает следующие файлы:

### Данные:
1. `generated_macro_data.csv` - сгенерированные временные ряды

2. `var_forecasts.csv` - прогнозы на будущие периоды

3. `var_generated_data.csv` - данные VAR процесса

### Отчеты:
4. `analysis_report.txt` - полный текстовый отчет

Статистика данных

Результаты тестов

Рекомендации по моделированию

### Графики:
5. `time_series_plots.png` - графики всех временных рядов

6. `forecast_plots.png` - прогнозы с историческими данными

7. `cointegration_analysis.png` - результаты теста Йохансена

8. `correlation_causality_matrix.png` - матрицы корреляции и причинности

## 🎯 Применение в экономике и финансах
### Макроэкономический анализ
+ Анализ взаимосвязей между ВВП, инфляцией, процентными ставками

+ Проверка долгосрочных равновесий в макроэкономических системах

+ Прогнозирование ключевых экономических показателей

### Финансовые рынки
+ Pairs trading - поиск коинтегрированных пар активов

+ Причинный анализ между рынками и секторами

+ Risk management - моделирование совместных движений

### Эконометрические исследования
+ Тестирование экономических теорий

+ Анализ передаточных механизмов политических решений

+ Моделирование структурных изменений

## ⚠️ Ограничения и предупреждения
### Методологические ограничения:
1. Линейные модели: VAR модели предполагают линейные взаимосвязи

2. Стационарность: Некоторые тесты требуют стационарности рядов

3. Объем данных: Для надежных результатов требуется достаточное количество наблюдений

4. Структурные изменения: Модели могут быть неустойчивы к структурным breaks

### Практические рекомендации:
+ Проверяйте остатки моделей на автокорреляцию и гетероскедастичность

+ Тестируйте устойчивость результатов на разных подвыборках

+ Рассматривайте альтернативные спецификации моделей

+ Интерпретируйте результаты с учетом экономической теории

## 🔬 Расширение функциональности
### Добавление новых тестов:
```python
class ExtendedAnalyzer(MultivariateTimeSeriesAnalyzer):
    def test_structural_breaks(self, method='cusum'):
        """Тест на структурные изменения"""
        # Реализация тестов Chow, CUSUM и др.
        pass
    
    def test_heteroskedasticity(self):
        """Тест на гетероскедастичность остатков"""
        # Тесты White, Breusch-Pagan
        pass
    
    def perform_bootstrap(self, n_iterations=1000):
        """Бутстрап для оценки доверительных интервалов"""
        # Бутстрап-процедура
        pass
```
### Интеграция с ML:
```python
# Использование с scikit-learn
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import TimeSeriesSplit

# Использование с Prophet
from prophet import Prophet

# Использование с нейронными сетями
import tensorflow as tf
from tensorflow.keras.models import Sequential
```
## 📚 Теоретические основы
### Коинтеграция
Два или более нестационарных временных ряда называются коинтегрированными, если существует их линейная комбинация, которая является стационарной. Это означает, что ряды имеют долгосрочное равновесное соотношение.

### Причинность по Грэнджеру
Временной ряд X считается причиной ряда Y по Грэнджеру, если прошлые значения X содержат информацию, полезную для прогнозирования Y сверх той, что содержится в прошлых значениях самого Y.

### VAR модели
Векторная авторегрессия (VAR) - это модель, в которой каждый эндогенный переменный моделируется как линейная функция его собственных лагов и лагов других переменных в системе.
