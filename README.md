# 🌋 Analyse et Prévision des Émissions de CO₂ du Mont Etna

## 📊 Aperçu du Projet

Analyse approfondie des émissions mensuelles de dioxyde de carbone du volcan Etna (1993-2024) utilisant des techniques avancées de séries chronologiques. Ce projet compare six méthodes de prévision différentes et identifie les modèles optimaux selon différents critères de performance.

**Période d'analyse :** Février 1993 - Décembre 2024 (32 ans, 382 observations)  
**Objectif :** Modéliser les patterns saisonniers complexes et prévoir les émissions futures avec précision maximale

---

## 🎯 Résultats Clés

### Performance des Modèles (RMSE sur ensemble de test 2023-2024)

| Rang | Méthode | RMSE | Caractéristique |
|------|---------|------|-----------------|
| 🥇 | **ETS (M,A,A)** | **0.336** | Meilleure précision globale |
| 🥈 | Combinaison (moyenne) | 0.554 | Robustesse accrue |
| 🥉 | ARIMA(0,1,9)(0,1,1)₁₂ | 0.568 | Meilleur AIC (132.74) |
| 4 | STL | 0.612 | Décomposition structurelle |
| 5 | Holt-Winters | 0.687 | Approche classique |
| 6 | TBATS | 0.723 | Saisonnalité complexe |

### Découvertes Principales

- **Saisonnalité forte** avec périodicité annuelle identifiée (période = 12 mois)
- **Décomposition multiplicative** appropriée pour capturer l'hétéroscédasticité
- **ARIMA(0,1,9)(0,1,1)₁₂** : modèle optimal selon AIC/BIC après test de 16 spécifications
- **ETS surpasse ARIMA** en prévision out-of-sample malgré un AIC moins favorable
- **Combinaison de méthodes** réduit les erreurs extrêmes mais ne surpasse pas ETS individuellement

---

## 🛠️ Méthodologie

### 1. Analyse Exploratoire
- Visualisation de la série temporelle et tendances
- Test d'homoscédasticité (transformation Box-Cox : λ = 1.02 ≈ 1)
- Décomposition multiplicative (tendance, saisonnalité, résidus)
- Analyse de saisonnalité (ggseasonplot)

### 2. Modélisation Box-Jenkins (SARIMA)
```
Étapes suivies :
1. Tests de stationnarité (ADF, KPSS)
2. Différenciation saisonnière (D=1) et ordinaire (d=1)
3. Analyse ACF/PACF pour identification des ordres
4. Estimation de 16 modèles SARIMA candidats
5. Sélection selon AIC/BIC/AICc et validation des résidus
```

**Modèle retenu :** ARIMA(0,1,9)(0,1,1)₁₂ avec paramètres fixés  
- MA1, MA3, MA9 : coefficients significatifs (p < 0.05)
- SMA1 : terme saisonnier significatif
- Résidus : bruit blanc confirmé (Ljung-Box p = 0.89)

### 3. Méthodes de Lissage Exponentiel
- **ETS automatique** : modèle (M,A,A) - erreur multiplicative, tendance additive, saisonnalité additive
- **Holt-Winters** : saisonnalité additive avec 24 mois de prévision
- **TBATS** : modèle avec transformation Box-Cox et multiples saisonnalités
- **STL** : décomposition par loess avec ajustement de biais

### 4. Validation et Robustesse
- Ensemble d'entraînement : 1993-2022
- Ensemble de test : 2023-2024 (24 observations)
- Métriques : RMSE, MAE, MAPE
- Tests de résidus : Ljung-Box, Shapiro-Wilk, t-test

---

## 📈 Visualisations Générées

1. **Série temporelle complète** avec décomposition multiplicative
2. **Graphiques de saisonnalité** (seasonal plot)
3. **Corrélogrammes ACF/PACF** avant et après différenciation
4. **Résidus de chaque modèle** avec diagnostics
5. **Comparaison des prévisions** (6 méthodes sur graphique zoom 2020-2027)
6. **Intervalles de confiance** pour ARIMA et ETS
7. **Graphique comparatif des RMSE** (barplot des performances)

---

## 💻 Technologies Utilisées

### Langages et Environnement
- **R 4.x** - Analyse statistique
- **RStudio** - IDE de développement

### Packages Principaux
```r
forecast      # Modèles ARIMA, ETS, auto.arima()
fpp2, fpp3    # Fonctions de prévision avancées
tseries       # Tests de stationnarité (ADF, KPSS)
seasonal      # Ajustement saisonnier
astsa         # Analyse de séries temporelles
ggplot2       # Visualisations professionnelles
TSA           # Time Series Analysis
```

### Techniques Statistiques
- Méthodologie Box-Jenkins
- Tests de stationnarité (ADF, KPSS)
- Transformation Box-Cox
- Critères d'information (AIC, BIC, AICc)
- Tests de résidus (Ljung-Box, Shapiro-Wilk)
- Validation croisée temporelle

---

## 🚀 Utilisation

### Installation des Dépendances
```r
install.packages(c("tseries", "fpp2", "fpp3", "forecast", 
                   "ggplot2", "astsa", "seasonal", "TSA"))
```

### Exécution
```r
# Charger le script principal
source("analyse_etna.R")

# Le script génère automatiquement :
# - Tous les graphiques d'analyse
# - Comparaisons de modèles
# - Prévisions 24 mois
# - Tableau de performances RMSE
```

### Structure des Données
```
dioxcar.txt : Fichier texte avec valeurs mensuelles
Format : Une valeur par ligne (émissions en ppm)
Période : Février 1993 - Décembre 2024
```

---

## 📊 Résultats Détaillés

### Modèle ARIMA Optimal
```
ARIMA(0,1,9)(0,1,1)[12]
Paramètres fixés : θ₁, θ₃, θ₉, Θ₁

AIC : 132.74
BIC : 145.89
RMSE (test) : 0.568
```

### Modèle ETS Optimal
```
ETS(M,A,A)
- Erreur : Multiplicative
- Tendance : Additive
- Saisonnalité : Additive

AIC : 1584.32
RMSE (test) : 0.336 ⭐ (meilleur)
```

### Comparaison AIC (top 5 modèles ARIMA testés)
| Modèle | AIC | BIC | AICc |
|--------|-----|-----|------|
| ARIMA(0,1,9) fixé | 132.74 | 145.89 | 133.17 |
| ARIMA(0,1,3) | 135.81 | 145.25 | 136.00 |
| ARIMA(1,1,3) fixé | 136.94 | 150.09 | 137.37 |
| ARIMA(0,1,1) | 137.12 | 143.85 | 137.23 |
| ARIMA(2,1,1) | 137.67 | 147.11 | 137.86 |

---

## 🎓 Compétences Démontrées

### Statistiques Avancées
- ✅ Analyse de séries chronologiques (SARIMA, ETS, TBATS, STL)
- ✅ Tests d'hypothèses (stationnarité, normalité, autocorrélation)
- ✅ Sélection de modèles (AIC/BIC, validation croisée)
- ✅ Diagnostics de résidus (bruit blanc, Ljung-Box)

### Programmation R
- ✅ Manipulation de séries temporelles (`ts`, `xts`)
- ✅ Automatisation de comparaisons (16 modèles testés)
- ✅ Visualisations professionnelles (`ggplot2`, `autoplot`)
- ✅ Code structuré et commenté (500+ lignes)

### Démarche Scientifique
- ✅ Méthodologie rigoureuse (Box-Jenkins)
- ✅ Comparaison objective de méthodes multiples
- ✅ Validation out-of-sample (2 ans de test)
- ✅ Interprétation critique des résultats

---

## 📝 Conclusions

1. **ETS (M,A,A) offre les meilleures prévisions** avec RMSE = 0.336, surpassant ARIMA malgré un AIC moins favorable
2. **ARIMA(0,1,9)(0,1,1)₁₂ optimise les critères d'information** et capture efficacement la structure saisonnière
3. **La combinaison de méthodes** améliore la robustesse mais ne bat pas la meilleure méthode individuelle
4. **Patterns saisonniers complexes** nécessitent une modélisation soignée avec différenciation saisonnière
5. **Validation rigoureuse essentielle** : le meilleur modèle in-sample (ARIMA) n'est pas le meilleur out-of-sample (ETS)

---

## 📧 Contact

**Salem Nkunda Nyisingize**  
📧 salem.nkunda-nyisingize.1@ulaval.ca | salemnknd@gmail.com  
🌐 [salemnyisingize.com](https://salemnyisingize.com)  
💻 [GitHub: 42edelweiss](https://github.com/42edelweiss)

---

## 📄 Licence

Projet académique réalisé dans le cadre du cours STT-4630 (Séries chronologiques)  
Université Laval - Hiver 2025

---

*Dernière mise à jour : Janvier
