# Explorez Votre Ville

Application Flutter  pour découvrir et gérer des lieux d'intérêt dans différentes villes.

---

## Auteurs

SEDKAOUI Ilyes | SAADATE Khalil


---

## Description

Application permettant de :
- Rechercher des villes
- Consulter la météo
- Découvrir des lieux par catégorie
- Ajouter et modifier des lieux
- Noter et commenter
- Visualiser sur carte

---

## Structure détaillée

```
lib/
├── main.dart                           Point d'entrée
│
├── models/                             Modèles de données
│   ├── city.dart                       Modèle Ville (id, name, latitude, longitude, country)
│   ├── place.dart                      Modèle Lieu (id, name, category, address, etc.)
│   ├── comment.dart                    Modèle Commentaire (id, placeId, rating, text)
│   └── weather.dart                    Modèle Météo (temperature, description, icon)
│
├── screens/                            Écrans de l'application
│   ├── splash_screen.dart              Écran de démarrage avec animation
│   ├── home_screen.dart                Écran principal (recherche, météo, liste lieux)
│   ├── place_detail_screen.dart        Détails d'un lieu (carte, infos, commentaires)
│   └── add_place_screen.dart           Ajout/modification de lieu (formulaire)
│
├── widgets/                            Composants réutilisables
│   ├── place_card.dart                 Carte d'affichage d'un lieu
│   ├── custom_text_field.dart          Champ de texte personnalisé
│   ├── empty_state.dart                Widget état vide
│   └── loading_indicator.dart          Indicateur de chargement
│
├── providers/                          Gestion d'état avec Provider
│   ├── city_provider.dart              Gestion villes (sélection, météo, favoris)
│   ├── place_provider.dart             Gestion lieux (CRUD, filtres, API)
│   └── theme_provider.dart             Gestion thème (clair/sombre)
│
├── api/                                Services API externes
│   ├── weather_api_service.dart        API OpenWeatherMap (météo)
│   └── place_api_service.dart          API Nominatim (villes) + Overpass (lieux)
│
└── db/                                 Base de données locale
    ├── database_helper.dart            Helper SQLite (CRUD tables)
    └── preferences_service.dart        SharedPreferences (thème, ville épinglée)
```

---

## Dépendances

```yaml
dependencies:
  provider: ^6.1.5+1              # Gestion d'état
  sqflite: ^2.4.2                # Base de données SQLite
  shared_preferences: ^2.5.3      # Stockage préférences
  http: ^1.6.0                   # Requêtes HTTP
  flutter_map: ^8.2.2            # Carte interactive
  latlong2: ^0.9.1               # Coordonnées GPS
  geolocator: ^14.0.2            # Géolocalisation
```

---

## Schéma de la base de données

### Table: cities
```
id | name | latitude | longitude | country | isFavorite | isPinned | createdAt
```

### Table: places
```
id | cityId | name | category | latitude | longitude | address | description
imageUrl | phone | website | openingHours | isFavorite | isFromApi | averageRating | createdAt
```

### Table: comments
```
id | placeId | rating | text | createdAt
```

**Relations :**
- cities (1) -> places (N)
- places (1) -> comments (N)

---

## APIs utilisées

### Nominatim (OpenStreetMap)
- Recherche de villes par nom
- Géocodage inversé (coordonnées -> ville)

### OpenWeatherMap
- Données météo en temps réel
- Température, état du ciel, humidité, vent

### Overpass API
- Récupération de lieux publics (POI)
- Catégories : restaurants, musées, parcs, etc.

---

## Fonctionnalités

### Villes
- Recherche par nom
- Météo en temps réel
- Villes favorites
- Ville épinglée au démarrage

### Lieux
- Ajout/modification/suppression
- Plusieurs catégories disponibles
- Favoris
- Recherche et filtres
- Lieux API (lecture seule)

### Commentaires
- Notes de 0 à 5 étoiles
- Commentaires texte
- Calcul note moyenne

### Carte
- Visualisation des lieux
- Marqueurs par catégorie
- Mode plein écran

### Interface
- Mode clair/sombre
- Responsive
- Animations

---

## Installation

```bash
flutter pub get
flutter run -d linux
```

Première utilisation :
```bash
rm ~/Documents/explorez_votre_ville.db*
```

---

## Utilisation

1. Rechercher une ville
2. Explorer les lieux
3. Ajouter un lieu avec le bouton "+"
4. Cliquer sur un lieu pour les détails
5. Noter et commenter
6. Voir la carte

---

## Captures d'écran

- Home_screen.png : Écran principal
- Darkmode.png : Mode sombre
- Add_place.png : Ajout de lieu
- editer_place.png : Modification
- Menu.png : Menu latéral

