# Outils supply chain — Sabah Rizki

Des outils d'aide à la décision que j'ai conçus pour piloter les stocks et les flux d'une PME ou d'une ETI. Cette page les présente en images ; le code source de l'application reste privé.

Toutes les captures sont réelles, réalisées sur des **données de démonstration** : aucune donnée client n'y figure.

---

## 1. Réapilote — diagnostic complet d'un stock à partir d'un export ERP

![Réapilote : analyse des risques sur données de démonstration](visuels/reapilote.png)

Application Python (Streamlit) qui transforme un simple export de stock en plan d'action :

- **Import d'un export ERP** avec reconnaissance automatique des colonnes (synonymes français et anglais) et contrôle de la qualité des données
- **Classes ABC / XYZ** pour hiérarchiser les références
- **Stock de sécurité, point de commande et quantité économique** (formule de Wilson), en revue continue ou périodique
- **Prévision de la demande** : 5 méthodes, dont Croston pour la demande intermittente, avec mesure d'erreur sur l'historique
- **Repérage des ruptures, des surstocks et des articles dormants**, avec le chiffre d'affaires à risque et le capital immobilisé
- **Synthèse des priorités par IA**, limitée aux chiffres calculés par l'application

Outils : Python, pandas, Streamlit, Plotly, API Claude.

**▶ Démo en ligne : [reapilote.streamlit.app](https://reapilote.streamlit.app)** (accès protégé, mot de passe sur demande via [LinkedIn](https://www.linkedin.com/in/sabah-rizki) ou [Malt](https://www.malt.fr/profile/sabahrizki)). La démo tourne sur un jeu de 1 257 références synthétiques.

---

## 2. Supply Chain OS — un mini-ERP supply chain sur Airtable

![Supply Chain OS : écran Cockpit sur données de démonstration](visuels/supply-chain-os-airtable.png)

Base Airtable prête à déployer chez une PME qui n'a pas d'ERP complet :

- **17 tables reliées** : produits, fournisseurs, clients, commandes d'achat et de vente, réceptions, stock multi-sites, expéditions, anomalies, prévisions S&OP, production, traçabilité lot
- **Environ 35 formules métier** : stock de sécurité statistique (avec variabilité du délai fournisseur), point de commande, livraisons à l'heure (OTD), erreur de prévision (MAPE), coût total d'acquisition, notation des fournisseurs
- **10 écrans de pilotage** publiés dans une interface
- **Import en masse** depuis un ERP, avec reconnaissance des colonnes et mise à jour sans doublon

---

## 3. Automatisations n8n

Une suite de 7 workflows n8n pour automatiser les tâches répétitives de la supply chain, avec **validation humaine** avant toute action engageante :

prévision de la demande · optimisation des stocks · préparation des commandes d'achat · tour de contrôle · surveillance des perturbations · suivi logistique · gestion des erreurs.

---

## 4. Exemples de livrables (données fictives)

| Diagnostic stocks express | Tableau de bord hebdomadaire |
|---|---|
| ![Exemple de diagnostic stocks](visuels/exemple-diagnostic-stocks.png) | ![Exemple de tableau de bord](visuels/exemple-tableau-de-bord.png) |

---

## Contact

Data Analyst certifiée (titre RNCP niveau 6) · Master 2 Supply Chain Internationale, Paris Dauphine-PSL · Certification HEC Paris

LinkedIn : [sabah-rizki](https://www.linkedin.com/in/sabah-rizki)  
Malt : [sabahrizki](https://www.malt.fr/profile/sabahrizki)  
Projets de formation : [portfolio-data-analyst](https://github.com/Sabah-Rizki/portfolio-data-analyst)
