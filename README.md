# прогнозирование диагностики диабета

kaggle competition: [playground series s5e12](https://www.kaggle.com/competitions/playground-series-s5e12)

---

## описание задачи

бинарная классификация: предсказание вероятности диагностики диабета на основе медицинских параметров пациента.

**метрика**: roc-auc

**данные**:
- train: 700,000 записей × 15 признаков
- test: 300,000 записей

---

## структура решения

### 1. eda (exploratory data analysis)
- анализ целевой переменной (баланс классов: 62% диабет)
- типизация признаков (7 numerical, 5 categorical, 3 binary)
- выявление аномалий и пропусков (пропусков нет)
- корреляционный анализ (сильные зависимости: bmi, age, hba1c_level)
- визуализация распределений и зависимостей

### 2. feature engineering
созданы группы признаков:
- **метаболические**: bmi_age_interaction, metabolic_syndrome, risk_score
- **медицинские**: blood_pressure_pulse, cholesterol_ratios, diabetes_risk_markers
- **демографические**: age_bins, high_education, lifestyle_risk
- **полиномиальные**: взаимодействия между ключевыми признаками

итого: 40+ новых признаков

### 3. baseline: lightautoml (lama)
две конфигурации:
- **config 1**: tabulautoml (lgbm + catboost + linear)
- **config 2**: tabulutilizedautoml (extended preset, feature selection)


### 4. custom solution
три модели с оптимизацией:
- **catboost**: n_estimators=5000, depth=6, learning_rate=0.03
- **lightgbm**: n_estimators=5000, max_depth=8, learning_rate=0.02
- **xgboost**: n_estimators=3000, max_depth=7, learning_rate=0.03

**ensemble**: weighted average (веса подобраны grid search)

результаты на validation:
- catboost: ~0.91
- lightgbm: ~0.91
- xgboost: ~0.91
- ensemble: ~0.91+ (лучшая комбинация весов)


## ключевые выводы

### гипотезы:
1. ✅ **метаболический синдром**: комбинация bmi, blood pressure, cholesterol сильно коррелирует с диабетом
2. ✅ **возраст + образ жизни**: связь между возрастом, курением, физической активностью подтверждена
3. ✅ **полиномиальные взаимодействия**: квадратичные признаки улучшили качество модели

### важные признаки (top-5):
1. hba1c_level (гликированный гемоглобин)
2. bmi (индекс массы тела)
3. age (возраст)
4. blood_glucose_level (уровень глюкозы)
5. cholesterol_total (общий холестерин)

### качество кода:
- ✅ pep 8 compliant
- ✅ модульная структура (отдельные функции для каждого этапа)
- ✅ pipeline architecture (preprocessing → feature engineering → model)
- ✅ docstrings для всех функций
- ✅ keyword-only arguments
- ✅ избежание data leakage (train/val split до feature engineering)

---
