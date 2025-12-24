# Producteurs_Mali.db
/* PROJET : Analyse de Recouvrement Agricole - Mali
AUTEUR : Amadou Bamia, PhD
OUTIL : SQL (SQLite / PostgreSQL Compatible)
CONTEXTE : Base de données de 100 000 producteurs.
*/

-- =======================================================
-- NIVEAU 1 : ANALYSE GLOBALE (KPIs)
-- Objectif : Vérifier la santé financière du projet.
-- =======================================================

SELECT 
    COUNT(*) as Nombre_Producteurs,
    SUM(Prix_Unitaire) as Montant_Total_Attendu,
    SUM(Montant_Paye) as Montant_Total_Recouvre,
    ROUND((SUM(Montant_Paye) * 100.0 / SUM(Prix_Unitaire)), 2) as Taux_Recouvrement_Global
FROM producteurs;

-- =======================================================
-- NIVEAU 2 : PERFORMANCE PAR ZONE (Aggrégation)
-- Objectif : Identifier les zones les plus performantes.
-- =======================================================

SELECT 
    Zone,
    COUNT(ID) as Nb_Producteurs,
    SUM(Prix_Unitaire) as Attendu,
    SUM(Montant_Paye) as Recouvre,
    ROUND((SUM(Montant_Paye) * 100.0 / SUM(Prix_Unitaire)), 2) as Taux_Recouvrement
FROM producteurs
GROUP BY Zone
ORDER BY Taux_Recouvrement DESC;

-- =======================================================
-- NIVEAU 3 : SEGMENTATION CLIENT (Logique Conditionnelle)
-- Objectif : Catégoriser les producteurs pour les agents de terrain.
-- Utilisation de CASE WHEN pour créer des catégories.
-- =======================================================

SELECT 
    ID,
    Nom_et_prenom,
    Zone,
    Reste_a_Payer,
    CASE 
        WHEN Reste_a_Payer = 0 THEN 'Client Soldé (Gold)'
        WHEN Reste_a_Payer < 5000 THEN 'Risque Faible'
        WHEN Reste_a_Payer BETWEEN 5000 AND 20000 THEN 'Risque Modéré'
        ELSE 'Risque Critique (Action Requise)'
    END as Categorie_Risque
FROM producteurs
WHERE Reste_a_Payer > 0
ORDER BY Reste_a_Payer DESC
LIMIT 20;

-- =======================================================
-- NIVEAU 4 : CLASSEMENT AVANCÉ (Window Functions)
-- Objectif : Faire un classement des Villages par zone sans perdre de lignes.
-- Utilisation de DENSE_RANK() (Compétence très recherchée).
-- =======================================================

SELECT 
    Zone,
    Village,
    SUM(Montant_Paye) as CA_Village,
    DENSE_RANK() OVER (PARTITION BY Zone ORDER BY SUM(Montant_Paye) DESC) as Classement_Dans_La_Zone
FROM producteurs
GROUP BY Zone, Village
ORDER BY Zone, Classement_Dans_La_Zone;

-- =======================================================
-- NIVEAU 5 : ANALYSE TEMPORELLE (Mois)
-- Objectif : Suivre l'évolution des paiements mois par mois.
-- =======================================================

SELECT 
    Mois,
    SUM(Montant_Paye) as Cash_Flow,
    ROUND(AVG(Montant_Paye), 0) as Panier_Moyen
FROM producteurs
GROUP BY Mois
ORDER BY 
    CASE Mois
        WHEN 'Octobre' THEN 1
        WHEN 'Novembre' THEN 2
        WHEN 'Décembre' THEN 3
        ELSE 4
    END;
