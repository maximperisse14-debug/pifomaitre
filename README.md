# Pifomaître

Appli mobile d'entraînement au **market sizing** (estimation de marché) pour les candidats aux entretiens de conseil et de finance. Modèle **freemium par abonnement**, pour générer des revenus réguliers.

L'idée vient de Chess.com : on joue gratuitement, et on paie pour comprendre ses erreurs. En market sizing, la « partie » du joueur, c'est son raisonnement (décomposition et hypothèses). L'analyse porte donc sur chaque étape, pas seulement sur le chiffre final.

## Modules

1. **Parties d'estimation.** Une question, un chrono, le joueur saisit ses étapes. L'appli les compare à la correction de référence et montre où il a dévié (« ton erreur vient de l'étape 2 »). Trois niveaux de difficulté (voir plus bas).
2. **« Mes ordres de grandeur ».** Des cartes à swiper avec les chiffres repères (population, nombre de foyers, prix moyens…). Elles reviennent vides en rappels espacés (J+1, J+3, J+7, J+30) ; une carte ratée repart à J+1. Réponse à ±20 % = juste, bon ordre de grandeur (×10) = points partiels.
3. **Fiches méthodes.** Calcul mental rapide : pourcentages, multiplier par 25 ou 125, puissances de 10, arrondis. Une astuce gratuite par jour, la bibliothèque complète en payant.
4. **Entretien IA vocal (payant uniquement).** L'IA joue le recruteur : 10 à 30 s de réflexion, le candidat parle, l'IA le challenge sur ses hypothèses. Un second appel (texte) produit un rapport noté. Voir [prompts/entretien-ia.md](prompts/entretien-ia.md).

## Les 3 niveaux de difficulté

| Niveau | Ce que voit le joueur | Chrono | Récompense |
|---|---|---|---|
| Débutant | Toutes les étapes sont indiquées. Le joueur entre les chiffres, le total se calcule automatiquement. | 3 min | XP |
| Entraîné | La structure est donnée en indice (noms des étapes). Le joueur choisit les chiffres et fait le calcul lui-même. | 3 min | XP (plus que Débutant) |
| Pro | Aucune indication : structure, hypothèses et calcul de tête, comme en entretien. | 2 min | Elo |

- **Seules les parties Pro sont classées** et comptent pour l'Elo et le classement. Un Elo pondéré par niveau se contournerait (enchaîner des parties faciles pour grimper), et trois classements séparés diviseraient une communauté encore petite.
- **Débutant et Entraîné rapportent de l'XP** (niveau du joueur) et **débloquent l'accès au Pro**, par exemple après 10 parties Entraîné réussies.
- Le diagnostic « ton erreur vient de l'étape N » est automatique en Débutant. En Entraîné et Pro, le joueur peut écrire son raisonnement, qui est analysé pour le débrief.

## Les 4 types de questions

| Type | Exemple |
|---|---|
| `volume` | Combien de fenêtres y a-t-il à Paris ? |
| `marche` | Combien pèse la réparation de fenêtres à Paris, en euros par an ? |
| `ca_entreprise` | Vous lancez une société de réparation de fenêtres : quel chiffre d'affaires la première année ? |
| `prix` | Vous louez des chèvres pour débroussailler dans le Var : à quel prix vendre ce service ? |

8 thèmes : Alimentation & restauration, Ville & logement, Transport & mobilité, Santé & bien-être, Sport & loisirs, Tech & médias, Énergie & environnement, Mode & consommation.

Chaque chiffre de correction est **sourcé**. Les hypothèses sans source publiée sont signalées (`source: null`).

**Règle des corrigés : calcul mental.** Tous les corrigés (parties, cartes, entretien IA) suivent la démarche d'un humain qui calcule de tête : valeurs arrondies faciles (2 M d'habitants à Paris plutôt que 2,07 M, 2 personnes par logement plutôt que 1,84, donc 1 M de logements) et calculs intermédiaires arrondis (4,8 M ≈ 5 M). La valeur précise et sourcée est gardée à part dans le champ `valeur_precise`.

## Modèle payant

| Formule | Prix indicatif | Contenu |
|---|---|---|
| Gratuit | 0 € | Quelques parties Pro (classées) par jour, 1 analyse complète, 1 astuce, cartes de base |
| Premium | ~7 €/mois | Parties et analyses illimitées, toutes les fiches, profil de biais, plus de cartes |
| Premium+ | ~15 €/mois | Premium + 10 entretiens IA par mois |
| À l'unité | 1,99 € / 7,99 € les 5 | Entretiens IA supplémentaires |

Coût estimé d'un entretien IA de 15 min : 0,30 à 0,60 $ avec un modèle vocal « mini » (à vérifier par un prototype).

**Récompenses quotidiennes** : un pack de 3 cartes s'ouvre après le défi du jour (pas à la simple connexion). Il peut contenir des cartes repères, un bonus d'XP, une fiche premium pour 7 jours, ou rarement un entretien IA offert. Les packs se gagnent, ils ne s'achètent jamais (pas de loot boxes).

## Contenu du dépôt

```
docs/
  configuration-projet.md      Instructions de projet et tâches planifiées proposées
prompts/
  entretien-ia.md              Prompts du recruteur vocal et de l'évaluateur
contenu/
  banque-questions-v0.json     8 thèmes, 4 types, 11 questions corrigées et sourcées
  corrections/
    VIL-042-fenetres-paris.json                 Exemple de correction (volume)
    BIZ-007-ca-reparation-fenetres-paris.json   Exemple de correction (CA, top-down + bottom-up)
```

## Roadmap

**Cette semaine**
- Faire relire les 11 questions par 2 ou 3 personnes passées par des entretiens conseil/finance.
- Tester le concept sans appli avec 5 à 10 étudiants (question à l'oral, chrono, correction).
- Figer le périmètre de la V1 : mode entraînement + « Mes ordres de grandeur » + quelques parties classées.

**2 à 3 semaines**
- Banque de ~120 questions (15 par thème).
- ~100 cartes repères sourcées.
- Maquettes : accueil, question + chrono, saisie des étapes, correction, cartes.

**Ensuite**
- Développer la V1 (React Native ou Flutter, Supabase, RevenueCat pour les abonnements), test fermé.
- Prototyper l'entretien IA : coût réel et latence sur 10 vrais entretiens.
- Nom définitif et dépôt de marque, CGU, politique de confidentialité (RGPD, enregistrements vocaux).
- Lancement : associations conseil/finance des écoles, vidéos courtes « estime ça en 30 secondes ».
