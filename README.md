# MoneyFlow AI — Application Flutter

Copilote financier personnel et professionnel piloté par l'IA : saisie
conversationnelle en langage naturel, suivi des dettes/créances/prêts,
budgets, objectifs et statistiques. Architecture **Clean Architecture +
MVVM**, **offline-first** (stockage local en attendant Isar/Firestore
réels).

Ce dépôt a été généré à partir de la spécification complète du produit
(`MoneyFlow_AI_Specification_Complete.md`) : chaque fichier référence dans
ses commentaires la section correspondante (`§3.2`, `§7.1`, `§12.1`, etc.)
pour retrouver facilement le besoin fonctionnel d'origine.

---

## 1. Ce que contient ce dépôt

| Dossier | Contenu |
|---|---|
| `lib/core/` | Design tokens, thèmes clair/sombre, routing (go_router), erreurs, utils (formatters, validators), connectivité, DI Riverpod |
| `lib/domain/` | Entités métier, interfaces de repository, usecases — **aucune dépendance Flutter/Firebase** |
| `lib/data/` | Implémentations de repository, datasources (local/remote/OCR), modèles de sérialisation, jeu de données de démonstration (`demo_seed.dart`) |
| `lib/presentation/` | Design system (`shared_widgets/mf_*.dart`), écrans (`view/`) et ViewModels Riverpod (`viewmodel/`) par fonctionnalité |
| `functions/` | Cloud Functions Firebase (TypeScript) : parsing NLP, résumés IA, rappels, OCR, recalcul de soldes, webhooks d'abonnement |
| `test/` | Tests unitaires (domaine, utils, parseur NLP), tests widgets (design system), test d'intégration (smoke test) |
| `firestore.rules`, `firestore.indexes.json`, `storage.rules`, `firebase.json` | Configuration backend Firebase |
| `android/`, `ios/`, `web/` | Projets de plateforme prêts à l'emploi (icônes générées incluses) — voir limitation `gradle-wrapper.jar` ci-dessous |

### Important — mode démonstration

**Aucune configuration Firebase n'est requise pour lancer l'application.**
Les implémentations dans `lib/data/repositories_impl/` sont des
implémentations **mock in-memory**, seedées avec des données réalistes
(`lib/data/demo_seed.dart`) : comptes, transactions, contacts, prêts,
objectifs, budgets. L'app est donc **entièrement navigable dès le premier
lancement**, ce qui permet de revoir le design et les parcours sans
attendre la mise en place du backend.

Pour brancher le vrai backend (Firebase + Isar + LLM), voir la section
[8. Brancher le backend réel](#8-brancher-le-backend-réel).

---

## 2. Prérequis

- [Flutter SDK](https://docs.flutter.dev/get-started/install) ≥ 3.24 (Dart ≥ 3.3)
- Un éditeur avec l'extension **Dart** + **Flutter** (VS Code recommandé —
  configuration fournie dans `.vscode/`)
- Node.js 20 (uniquement si vous travaillez sur `functions/`)
- Le [Firebase CLI](https://firebase.google.com/docs/cli) (uniquement pour
  déployer le backend réel)

---

## 3. Démarrage rapide

Ce dépôt contient **l'intégralité du projet**, y compris les dossiers de
plateforme `android/`, `ios/` et `web/` : pas besoin d'exécuter
`flutter create .` pour commencer.

```bash
# 1. Se placer dans le dossier du projet
cd moneyflow_ai

# 2. Installer les dépendances
flutter pub get

# 3. Lancer l'application (mode démonstration, aucune config requise)
flutter run
```

### Une seule limitation connue : `gradle-wrapper.jar` (Android)

Le dossier `android/gradle/wrapper/` contient `gradle-wrapper.properties`
(pointant vers Gradle 8.6) mais **pas** `gradle-wrapper.jar` : c'est un
fichier binaire compilé, impossible à produire sous forme de code source
dans ce scaffold. Dans l'immense majorité des cas, **vous n'avez rien à
faire** : la tooling Flutter le régénère automatiquement au premier
`flutter run`/`flutter build apk`. Si un message d'erreur le mentionne
explicitement, voir `android/gradle/wrapper/README.md` pour la commande de
secours (`flutter create . --platforms=android`, non destructif pour `lib/`).

Les dossiers `macos/`, `linux/`, `windows/` ne sont pas fournis (l'app
cible mobile + web) ; générez-les avec
`flutter create . --platforms=macos,linux,windows` si nécessaire — cela
n'affecte aucun fichier existant.

### Vérifier que tout compile

```bash
flutter analyze      # 0 erreur attendue
flutter test         # exécute test/unit, test/widget, test/integration
```

### Personnalisation avant publication

Les identifiants d'application sont des placeholders à changer avant toute
publication sur les stores :
- Android : `applicationId` dans `android/app/build.gradle` (actuellement `com.moneyflow.moneyflow_ai`)
- iOS : `PRODUCT_BUNDLE_IDENTIFIER` dans `ios/Runner.xcodeproj/project.pbxproj` (actuellement `com.moneyflow.moneyflowAi`)

Les icônes fournies (`android/app/src/main/res/mipmap-*/`,
`ios/Runner/Assets.xcassets/AppIcon.appiconset/`, `web/icons/`,
`web/favicon.png`) sont des **placeholders génératifs simples** (carré
dégradé + éclair) cohérents avec le logo du SplashScreen — à remplacer par
votre propre identité visuelle avant publication.

---

## 4. Architecture

```
lib/
├── core/            # Transverse : thème, routing, erreurs, utils, DI
├── domain/          # Entités + interfaces + usecases (pur Dart)
├── data/            # Implémentations concrètes des interfaces domain
└── presentation/    # UI (View) + état (ViewModel), un dossier par feature
```

Règle de dépendance stricte : `presentation → domain ← data`. La
`presentation` ne connaît que les interfaces et entités de `domain` (elle
n'importe jamais directement un fichier de `data/`, sauf `demo_seed.dart`
pour peupler des listes déroulantes en mode démo). Toute l'injection de
dépendances est centralisée dans **`lib/core/di/providers.dart`** : c'est
le seul fichier à modifier pour remplacer une implémentation mock par une
implémentation réelle (Firestore, Isar...).

### Design system

Tous les composants réutilisables vivent dans
`lib/presentation/shared_widgets/` et sont préfixés `MF` (MFButton,
MFCard, MFAmountText, MFConfirmationCard, MFTransactionTile,
MFBalanceCard, MFDonutChart, MFBarChart, MFProgressRing, MFEmptyState,
MFSkeletonLoader, MFStatusBadge, MFBottomSheet, MFSearchBar,
MFSegmentedFilter, MFCategoryChip, MFContactAvatar, MFAIInputBar,
MFBiometricPrompt, MFNotificationBanner, MFFAB). Les tokens (couleurs,
typographie, espacements) sont centralisés dans `lib/core/constants/`.

### Flux de saisie IA (le cœur du produit)

```
Texte utilisateur (MFAIInputBar)
  → ParseTransactionFromTextUseCase (domain/usecases)
    → AIRepository.parseTransactionFromText (domain/repositories)
      → AIRepositoryImpl (data) : LLM cloud si en ligne, sinon
        OnDeviceParser (règles + dictionnaire) en fallback offline
  → TransactionDraft affiché dans MFConfirmationCard, champs éditables
  → validation → CreateTransactionUseCase → mise à jour immédiate du solde
```

Voir `lib/presentation/ai_input/` pour l'implémentation complète de ce
parcours, et `lib/data/datasources/local/on_device_parser.dart` pour la
logique de repli hors-ligne.

---

## 5. Tests

```bash
flutter test                          # tous les tests
flutter test test/unit                # domaine, utils, parseur NLP
flutter test test/widget              # composants du design system
flutter test test/integration         # démarrage de l'app (smoke test)
flutter test --coverage               # avec rapport de couverture
```

Ce qui est couvert :
- `LoanDetail` (calcul de progression, application d'un remboursement)
- `GetDashboardSummaryUseCase` (agrégation revenus/dépenses/soldes)
- `GetContactTimelineUseCase` (construction de la timeline d'un contact)
- `Goal` / `Budget` (ratios de progression, effort mensuel, dépassement)
- `CurrencyFormatter` / `DateFormatter` (formatage GNF/XOF/EUR/USD, libellés relatifs)
- `Validators` (email, mot de passe, montant)
- `OnDeviceParser` (détection de type/montant/devise/contact hors-ligne)
- `MFAmountText` / `MFButton` (composants du design system)
- Démarrage de l'application (`test/integration/app_smoke_test.dart`)

---

## 6. Style et lints

Le projet utilise `flutter_lints` (voir `analysis_options.yaml`). Avant
tout commit :

```bash
dart format lib test
flutter analyze
```

---

## 7. Backend Firebase (Cloud Functions)

Le dossier `functions/` contient les 6 Cloud Functions décrites dans la
spécification (§12.1) :

| Fonction | Déclencheur | Rôle |
|---|---|---|
| `parseTransaction` | Callable HTTPS | Analyse NLP d'une phrase → transaction structurée (§13.1) |
| `generateWeeklySummary` | Scheduled (lundi 7h) | Résumé + insights hebdomadaires (§13.2) |
| `scheduledReminders` | Scheduled (quotidien 8h) | Rappels d'échéances de prêts/dettes |
| `processReceiptOCR` | Callable HTTPS | OCR reçu → transaction structurée (§13.4) |
| `onTransactionWrite` | Firestore trigger | Recalcule solde compte / budget / solde contact à chaque écriture |
| `onSubscriptionWebhook` | HTTPS | Webhook du fournisseur de paiement → met à jour le palier d'abonnement |

**Ces fonctions sont des squelettes documentés, pas des implémentations
prêtes à déployer** : les appels au LLM (`callAnthropicApi`) et à l'OCR
(`runCloudVisionOcr`) sont volontairement laissés en `throw new Error(...)`
avec un commentaire `TODO` — c'est à cet endroit qu'il faut brancher le SDK
Anthropic (clé API en Secret Manager, jamais côté client) et Cloud Vision.

```bash
cd functions
npm install
npm run build     # compile TypeScript → lib/
npm run serve     # lance les émulateurs Firebase en local
```

### Règles de sécurité

- `firestore.rules` : chaque utilisateur n'a accès qu'à
  `/users/{uid}/...` ; les champs calculés côté serveur (soldes,
  `spentAmount`) ne sont modifiables que par l'Admin SDK (Cloud
  Functions), jamais directement par le client.
- `storage.rules` : reçus scannés et photos de profil, limités par
  taille et type MIME, isolés par utilisateur.

---

## 8. Brancher le backend réel

Pour passer du mode démonstration au vrai backend :

1. **Firebase** : `flutterfire configure` génère `lib/firebase_options.dart`.
   Décommenter l'initialisation dans `lib/main.dart`.
2. **Isar** (persistance locale réelle) : annoter les modèles dans
   `lib/data/models/` avec `@collection`, ajouter les `part '*.g.dart';`,
   puis `dart run build_runner build`. Remplacer le stockage en mémoire
   dans `lib/data/datasources/local/` par de vrais appels Isar.
3. **Repositories** : dans `lib/core/di/providers.dart`, remplacer les
   implémentations mock par des implémentations utilisant Firestore/Isar
   réels — c'est le **seul fichier** à modifier grâce à l'architecture en
   couches.
4. **LLM** : implémenter `callAnthropicApi` dans `functions/src/*.ts` avec
   le SDK Anthropic officiel et une clé API stockée en Secret Manager.
5. **Déploiement** : `firebase deploy` (Functions + Firestore rules +
   Storage rules).

---

## 9. Prochaines étapes suggérées

- Générer les fichiers `.arb` dans `lib/l10n/` et migrer les chaînes de
  `AppStrings` vers le système d'i18n officiel Flutter (`flutter gen-l10n`).
- Remplacer les repositories mock par les implémentations Firestore/Isar
  réelles (voir §8 ci-dessus).
- Ajouter les tests de widgets manquants pour les écrans à fort enjeu
  (Dashboard, écran de confirmation IA) avec `mocktail` pour simuler les
  repositories.
- Implémenter l'édition inline complète dans `MFConfirmationCard` pour
  tous les champs (actuellement seul le montant a un picker de démonstration).
