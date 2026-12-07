# Cahier des charges — Application « Scanner État des Lieux »

> Document de spécification pour la création d'une application web via **Bolt.new**, avec paiements par abonnement via **Stripe**.
> Nom de travail : **ConstaLoc** (modifiable). Version 1.0 — 20/09/2026.

---

## 1. Résumé du projet

**En une phrase :** une application web qui permet à un propriétaire, un gîte ou une agence de réaliser un **état des lieux** (entrée ou sortie) directement depuis son téléphone ou son ordinateur — photos pièce par pièce, relevés de compteurs, signatures des deux parties — et de générer un **PDF daté, horodaté et signé** en quelques minutes.

**Le problème résolu :**
- L'état des lieux papier est lent, se perd, et les photos sont dispersées dans la galerie du téléphone.
- Les modèles Word/PDF vierges obligent à tout retaper et n'intègrent pas les photos proprement.
- En cas de litige au départ du locataire, il faut comparer entrée et sortie : c'est très difficile sans outil dédié.

**La cible :**
- Propriétaires bailleurs particuliers (location vide ou meublée).
- Propriétaires de gîtes et locations saisonnières.
- Petites agences et conciergeries qui font des états des lieux à répétition.

**La promesse :** « Faites votre état des lieux en 15 minutes, obtenez un PDF signé, et comparez automatiquement l'entrée et la sortie. »

---

## 2. Modèle économique (abonnement)

Formule **freemium** pour attirer, puis abonnement pour convertir :

| Formule | Prix | Ce qui est inclus |
|---|---|---|
| **Gratuit** | 0 € | 1 état des lieux complet offert (pour tester en conditions réelles), PDF avec un petit filigrane « Réalisé avec ConstaLoc » |
| **Essentiel** | **6,99 €/mois** ou **59 €/an** | États des lieux illimités, PDF sans filigrane, stockage des photos, comparaison entrée/sortie |
| **Pro** | **14,99 €/mois** ou **129 €/an** | Tout Essentiel + logo personnalisé sur les PDF, plusieurs biens, export de tous les documents |

> **Recommandation de lancement :** ne proposer QUE le plan Essentiel au début (mensuel + annuel). On ajoutera le plan Pro plus tard. Plus simple à construire et à vendre.

---

## 3. Périmètre fonctionnel

### 3.1 MVP — à construire en premier (version 1)

**Compte et connexion**
- Inscription / connexion par e-mail + mot de passe.
- Mot de passe oublié.

**Créer un état des lieux**
- Choisir le type : **Entrée** ou **Sortie**.
- Renseigner les informations générales :
  - Adresse du logement.
  - Type de bien (appartement, maison, gîte, studio…).
  - Nom du bailleur / du locataire.
  - Date de l'état des lieux.
- Ajouter des **pièces** (Séjour, Cuisine, Chambre 1, Salle de bain, WC, Extérieur…). Liste par défaut proposée + bouton « ajouter une pièce ».

**Pour chaque pièce**
- Sélectionner l'**état général** : Neuf / Bon état / État moyen / Mauvais état.
- Zone de commentaire libre (ex : « rayure sur le parquet côté fenêtre »).
- Ajouter des **photos** (depuis l'appareil photo ou la galerie), plusieurs par pièce.
- Éléments à cocher/décrire selon la pièce (murs, sol, plafond, fenêtres, équipements…).

**Compteurs et clés**
- Relevés de compteurs : eau, électricité, gaz (numéro + index).
- Nombre de clés / badges remis.

**Signatures**
- Signature tactile (au doigt/souris) du **bailleur** et du **locataire**, sur l'écran.
- Case « fait le … à … ».

**Génération du PDF**
- Bouton « Générer le PDF ».
- Le PDF reprend : en-tête (adresse, type, date, parties), une section par pièce avec état + commentaire + photos, les compteurs, les clés, et les deux signatures.
- Horodatage (date + heure de génération).
- Téléchargement + possibilité de le renvoyer par e-mail.

**Mes documents**
- Liste de tous les états des lieux réalisés, filtrable par bien et par date.
- Retrouver, revoir et retélécharger un PDF.

### 3.2 Version 2 — plus tard (ne PAS construire tout de suite)

- **Comparaison entrée/sortie automatique** : mettre côte à côte l'état d'entrée et de sortie pour repérer les dégradations (fonctionnalité « waouh » qui justifie l'abonnement).
- Envoi du PDF au locataire pour **signature à distance** (lien sécurisé).
- Logo personnalisé (plan Pro).
- Modèles de pièces réutilisables.
- Mode hors-ligne.

---

## 4. Parcours utilisateur (écrans)

1. **Écran d'accueil / connexion** — présentation courte + boutons S'inscrire / Se connecter.
2. **Tableau de bord** — « Nouvel état des lieux » (bouton principal) + liste des documents récents.
3. **Assistant de création** (en étapes) :
   - Étape 1 : type (Entrée/Sortie) + infos générales.
   - Étape 2 : pièces (ajout/édition d'une pièce à la fois).
   - Étape 3 : compteurs + clés.
   - Étape 4 : signatures.
   - Étape 5 : récapitulatif + « Générer le PDF ».
4. **Écran d'une pièce** — état, commentaire, photos.
5. **Aperçu du PDF** — visualisation + téléchargement + envoi e-mail.
6. **Écran abonnement** — les formules + bouton « S'abonner » (redirige vers Stripe).
7. **Mon compte** — infos, abonnement en cours, se déconnecter.

---

## 5. Modèle de données (tables)

**users** (géré par l'authentification)
- id, email, date de création, plan (free / essentiel / pro), statut abonnement.

**properties** (biens)
- id, user_id, adresse, type_de_bien, nom_bailleur.

**inspections** (états des lieux)
- id, user_id, property_id, type (entrée/sortie), date, nom_locataire, statut (brouillon/finalisé), signature_bailleur (image), signature_locataire (image), url_pdf, créé_le.

**rooms** (pièces)
- id, inspection_id, nom, état (neuf/bon/moyen/mauvais), commentaire.

**photos**
- id, room_id, url_image, légende.

**meters** (compteurs)
- id, inspection_id, type (eau/élec/gaz), numéro, index.

---

## 6. Spécifications techniques

**Stack recommandée (celle que Bolt utilise nativement) :**
- **Front-end :** React + Vite + TailwindCSS.
- **Back-end / base de données / stockage photos / authentification :** **Supabase** (intégration native dans Bolt, région d'hébergement **EU** obligatoire — voir RGPD).
- **Génération PDF :** librairie `jsPDF` ou `@react-pdf/renderer` (côté navigateur).
- **Signature :** `react-signature-canvas`.
- **Paiements :** **Stripe** — voir section 7.

**Responsive :** l'application doit être **utilisable prioritairement sur téléphone** (l'état des lieux se fait sur place, mobile en main), tout en restant propre sur ordinateur.

---

## 7. Configuration Stripe (paiements)

**Principe :** Stripe gère l'abonnement récurrent. Quand l'utilisateur clique « S'abonner », il est redirigé vers une page de paiement **Stripe Checkout** (Stripe héberge la page, on ne touche jamais aux numéros de carte).

**À créer dans le tableau de bord Stripe :**
1. Un **produit** « ConstaLoc Essentiel » avec deux **tarifs (prices)** :
   - Mensuel : 6,99 € / mois (récurrent).
   - Annuel : 59 € / an (récurrent).
2. Récupérer les **clés API** (clé publique + clé secrète) — mode Test d'abord, puis Live.
3. Configurer un **webhook** Stripe pointant vers une fonction Supabase (Edge Function) qui met à jour le champ `plan` de l'utilisateur quand :
   - le paiement réussit → plan = essentiel,
   - l'abonnement est annulé/expire → plan = free.
4. **Portail client Stripe** activé (pour que l'utilisateur puisse résilier/changer de carte tout seul).

**Règle métier à coder :** un utilisateur `free` ne peut créer qu'**un seul** état des lieux et son PDF porte le filigrane. Au 2ᵉ, l'app affiche l'écran d'abonnement.

> ⚠️ Sécurité : les clés secrètes Stripe et Supabase ne doivent **jamais** être écrites en dur dans le code front-end. Elles vont dans les variables d'environnement / les Edge Functions.

---

## 8. Structure du PDF généré (important)

Le PDF est le livrable final, il doit être **propre et crédible juridiquement** :

```
ÉTAT DES LIEUX D'ENTRÉE (ou DE SORTIE)
Logement : [adresse] — [type de bien]
Bailleur : [nom]        Locataire : [nom]
Date : [jj/mm/aaaa]     Document généré le [jj/mm/aaaa à hh:mm]

─────────────────────────────
SÉJOUR — État : Bon état
Commentaire : ...
[photo] [photo]
─────────────────────────────
CUISINE — État : État moyen
...
─────────────────────────────
COMPTEURS
Eau  — n° ..... — index .....
Élec — n° ..... — index .....
Gaz  — n° ..... — index .....

CLÉS REMISES : 3 clés + 1 badge

─────────────────────────────
Fait à [ville], le [date]
Signature du bailleur : [image]
Signature du locataire : [image]
```

---

## 9. Aspects légaux et RGPD (à ne pas négliger)

- **Valeur juridique :** un état des lieux signé par les deux parties a valeur de preuve. Ajouter une mention « Les parties reconnaissent l'exactitude des informations ci-dessus. »
- **Hébergement des données en Europe** : configurer Supabase en région EU (les photos de logements + noms sont des données personnelles).
- **RGPD :** prévoir une page **Politique de confidentialité** + **Mentions légales** + **CGV/CGU** (obligatoire pour vendre un abonnement).
- **Droit à l'effacement :** l'utilisateur doit pouvoir supprimer son compte et ses données.
- **Consentement :** case à cocher à l'inscription pour accepter les CGU.

---

## 10. Design / ambiance

- **Sobre, rassurant, professionnel** — c'est un outil sérieux (documents à valeur légale).
- Palette : bleu/gris + une couleur d'accent (vert « validé »).
- Gros boutons tactiles, formulaires simples étape par étape (pas de longs écrans qui font peur).
- Icônes claires par type de pièce.

---

## 11. 🚀 PROMPT À COLLER DANS BOLT.NEW

> Copie-colle tout le bloc ci-dessous dans Bolt.new pour générer la première version. On l'affinera ensuite écran par écran.

```
Crée une application web responsive (mobile-first) nommée "ConstaLoc" qui permet de réaliser des états des lieux immobiliers et de générer un PDF signé.

Stack : React + Vite + TailwindCSS, avec Supabase pour l'authentification, la base de données et le stockage des photos.

Fonctionnalités de la première version :
1. Authentification par email/mot de passe (inscription, connexion, mot de passe oublié) via Supabase.
2. Un tableau de bord avec un gros bouton "Nouvel état des lieux" et la liste des états des lieux déjà réalisés.
3. Un assistant de création en 5 étapes :
   - Étape 1 : choisir le type (Entrée ou Sortie), saisir adresse, type de bien, nom du bailleur, nom du locataire, date.
   - Étape 2 : ajouter des pièces. Pour chaque pièce : un nom, un état (Neuf / Bon état / État moyen / Mauvais état), un commentaire libre, et l'ajout de plusieurs photos (upload vers Supabase Storage). Proposer par défaut : Séjour, Cuisine, Chambre, Salle de bain, WC, Entrée, Extérieur.
   - Étape 3 : relevés de compteurs (eau, électricité, gaz : numéro + index) et nombre de clés remises.
   - Étape 4 : signature tactile du bailleur et du locataire (utilise react-signature-canvas).
   - Étape 5 : récapitulatif puis bouton "Générer le PDF".
4. Génération d'un PDF (avec jsPDF ou @react-pdf/renderer) reprenant l'en-tête, une section par pièce avec l'état + le commentaire + les photos, les compteurs, les clés, et les deux signatures, avec un horodatage. Bouton télécharger.
5. Une page "Mes documents" listant tous les états des lieux, avec possibilité de retélécharger le PDF.
6. Une page "Abonnement" présentant une formule gratuite (1 seul état des lieux, PDF avec filigrane) et une formule Essentiel à 6,99 €/mois ou 59 €/an.

Design sobre et professionnel : palette bleu/gris avec un accent vert, gros boutons tactiles, formulaires en étapes. Mobile-first.

Crée les tables Supabase : properties, inspections, rooms, photos, meters, en les reliant à l'utilisateur connecté. Configure les règles de sécurité (Row Level Security) pour que chaque utilisateur ne voie que ses propres données.
```

**Puis, dans un 2ᵉ temps (une fois l'app de base fonctionnelle), lui demander :**

```
Ajoute l'intégration Stripe pour l'abonnement : un produit "Essentiel" avec un prix mensuel (6,99€) et annuel (59€). Utilise Stripe Checkout pour le paiement et une Supabase Edge Function comme webhook qui met à jour le champ "plan" de l'utilisateur (free / essentiel). Un utilisateur "free" ne peut créer qu'un seul état des lieux ; au-delà, affiche la page d'abonnement. Active le portail client Stripe pour la résiliation.
```

---

## 12. Étapes concrètes pour démarrer

1. Créer un compte **Bolt.new** (gratuit pour tester).
2. Coller le **prompt de la section 11** → laisser Bolt générer l'app.
3. Créer un compte **Supabase** (gratuit) et connecter le projet dans Bolt (Bolt propose l'intégration en un clic) — **région EU**.
4. Tester l'app : créer un compte, faire un état des lieux fictif, générer le PDF.
5. Créer un compte **Stripe**, créer le produit + les 2 tarifs, récupérer les clés (mode **Test**).
6. Coller le **2ᵉ prompt** (Stripe) et brancher les clés.
7. Tester un paiement en mode Test (Stripe fournit une carte de test 4242 4242 4242 4242).
8. Rédiger CGU + Politique de confidentialité + Mentions légales.
9. Passer Stripe en mode **Live**, publier l'app (Bolt permet de déployer), acheter un nom de domaine.

---

## 13. Budget et délais estimatifs

| Poste | Coût |
|---|---|
| Bolt.new | Gratuit au départ, ~20 $/mois si usage intensif |
| Supabase | Gratuit jusqu'à un bon volume, puis ~25 $/mois |
| Stripe | Pas d'abonnement, ~1,5 % + 0,25 € par paiement encaissé |
| Nom de domaine | ~12 €/an |
| **Total pour démarrer et tester** | **~0 à 20 € / mois** |

**Délai réaliste** pour un MVP testable : **1 à 2 semaines** en y consacrant un peu de temps chaque jour, avec mon aide à chaque étape.

---

*Prochaine étape suggérée : on lance Bolt ensemble avec le prompt de la section 11, et je t'accompagne écran par écran.*
