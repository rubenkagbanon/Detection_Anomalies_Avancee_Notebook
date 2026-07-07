# Détection d'Anomalies Avancée — SOC Hybride (Réseau + Industriel)

Ce projet explore une approche hybride de détection d'anomalies sur deux jeux de données :

- `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` (CICIDS 2017, trafic réseau avec attaque DDoS)
- `SKAB/` (Skoltech, données industrielles de pompes hydrauliques avec anomalies étiquetées)

Le notebook principal est `Detection_Anomalies_Avancee_Notebook.ipynb`.

## Objectif

Construire et comparer plusieurs détecteurs d'anomalies :

- Autoencoder dense (AE)
- Variational Autoencoder (VAE)
- Isolation Forest (IF)
- Approche hybride combinant AE + VAE + IF

Le projet traite aussi des points suivants :

- nettoyage et standardisation des données
- séparation stricte train normal / test normal+anomalies
- seuils de décision et sensibilité au seuil
- justification de seuils basés sur le coût métier
- robustesse face au bruit et à la dérive
- architecture de déploiement en production

## Structure du notebook

1. **Phase 01 — Préparation et exploration des données**
   - Chargement de CICIDS et SKAB
   - Nettoyage des colonnes constantes et gestion des valeurs infinies
   - Standardisation via `RobustScaler`
   - Analyse de la distribution normal/attaque
   - Split strict : entraînement sur normal uniquement, test sur normal+anomalies

2. **Phase 02 — Autoencoder dense**
   - Architecture symétrique : 78 → 64 → 32 → 16 → 32 → 64 → 78
   - Entraînement sur trafic normal uniquement
   - Analyse des courbes de perte
   - Distribution des erreurs de reconstruction
   - Choix du seuil `θ` et analyse de la sensibilité

3. **Phase 03 — VAE probabiliste**
   - Architecture VAE avec encodage `(μ, log σ²)` et reparametrization trick
   - Entraînement avec différents coefficients `β`
   - Score d'anomalie basé sur `MSE + KL` (−ELBO)
   - Analyse de l'impact de `β`
   - Visualisation t-SNE des espaces latents AE vs VAE

4. **Phase 04 — Approche hybride et comparaison**
   - Optimisation d'Isolation Forest sur validation normale
   - Normalisation des scores en `[0,1]`
   - Score hybride pondéré
   - Ablation des pondérations
   - Tableau comparatif des performances et temps d'inférence
   - Test de robustesse par injection de bruit sur SKAB
   - Stratégie d'inspection experte top-50 sans labels

5. **Questions de réflexion**
   - Q1 : dérive conceptuelle (`concept drift`)
   - Q2 : compromis `β` dans le VAE
   - Q3 : choix du seuil selon les coûts métier
   - Q4 : contraintes de déploiement à 10 000 tx/s
   - Q5 : robustesse adversariale et empoisonnement progressif

6. **Conclusion et recommandations SOC**
   - Recommandation d'une approche hybride pour la robustesse
   - Importance d'un seuil calibré sur le coût métier
   - Monitoring de la dérive et validation continue

## Résultats clés

- Le VAE (`β=1.0`) est souvent le meilleur détecteur individuel sur CICIDS.
- L'Autoencoder classique montre un rappel très faible au seuil du 95ᵉ percentile.
- L'Isolation Forest apporte une diversité utile, mais reste le maillon le plus faible.
- L'approche hybride améliore la robustesse globale mais n'augmente pas forcément les métriques brutes par rapport au meilleur modèle isolé.
- Le seuil de détection doit être choisi en fonction du coût des faux négatifs et des fausses alertes, pas seulement d'un percentile fixe.

## Fichiers du projet

- `Detection_Anomalies_Avancee_Notebook.ipynb` : notebook principal avec code, analyses et visualisations.
- `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` : dataset CICIDS 2017 pour l'analyse réseau.
- `SKAB/` : jeu de données industrielles de pompes hydrauliques.

## Exécution

1. Ouvrir `Detection_Anomalies_Avancee_Notebook.ipynb` dans Jupyter ou VS Code.
2. Exécuter les cellules séquentiellement.
3. Vérifier que les fichiers `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` et le dossier `SKAB/data/` sont présents dans le même répertoire.

## Prérequis

Python 3.x avec les librairies suivantes :

- numpy
- pandas
- matplotlib
- scikit-learn
- tensorflow

## Remarques

- Le notebook utilise un split strict d'entraînement normal-only pour simuler un véritable scénario de détection d'anomalies.
- Les scores sont normalisés sur la validation normale pour éviter toute fuite d'information depuis le test.
- Un seuil optimal peut être dérivé de l'analyse de coût lorsque les coûts sont fortement asymétriques.

---

_Ce README est généré à partir du contenu de `Detection_Anomalies_Avancee_Notebook.ipynb`. Si vous modifiez le notebook, mettez à jour ce fichier si nécessaire._
