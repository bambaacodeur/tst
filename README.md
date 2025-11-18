# Documentation API PatientV2Controller

## Catalogue des endpoints et gestion des erreurs

### Endpoints de recherche et identification

| Endpoint | Méthode | Responsabilité | Scénarios d'erreur | Code HTTP | Exception | Message retourné |
|----------|---------|----------------|-------------------|-----------|-----------|------------------|
| `/beneficiaries/{beneficiaryExternalId}/{organismId}` | GET | Recherche d'un patient via identifiant bénéficiaire externe | Aucun flux d'erreur explicite | 200 | - | Retourne `null` si introuvable |
| `/identifications` | GET | Identification via numéro unique de santé (registre national) | Patient inexistant | 404 | `ResourceNotFoundException` | `Requete invalide : Le patient n'est pas connu du registre national` |
| `/identifications/v2` | GET | Identification enrichie (source locale/nationale) | Numéro manquant ou vide | 400 | - | `Le numéro unique de santé est obligatoire` |
| | | | Aucun patient trouvé | 404 | - | `PatientIdentificationResponse.notFound` (JSON avec `message: "Patient introuvable"` et `uniqueHealthNumber`) |
| | | | Exception technique interne | 500 | - | `Erreur technique lors de la recherche du patient` |
| `/{patient-id}` | GET | Récupération d'un patient par ID | Patient introuvable | 404 | `ResourceNotFoundException` | `Pas de patient avec l'identifiant {id}` |
| `/{patient-id}/drives-included` | GET | Patient + répertoire drive | Patient introuvable | 404 | `ResourceNotFoundException` | `Pas de patient avec l'identifiant {id}` |
| `/passport/{patient-id}/{organismId}` | GET | Recherche par passeport médical | Aucun flux d'erreur | 200 | - | Retourne `null` si introuvable |
| `/params/{search-request}` | GET | Recherche légère (string param) | Aucun flux d'erreur | 200 | - | - |
| `/params/v2/{search-request}` | GET | Recherche légère paginée (offset/limit) | Aucun flux d'erreur | 200 | - | - |
| `/params` | GET | Recherche par query/pin/code | Aucun flux d'erreur | 200 | - | - |
| `/` | GET | Recherche paginée multi-critères | Date de naissance invalide | 400 | `CustomValidationException` | `Le format de la date de naissance est invalide` |
| `{patientId}/detailsresumes` | GET | Récupère un résumé patient | Patient introuvable | 404 | `ResourceNotFoundException` | `Pas de patient avec l'identifiant` |
| `/check-likeness-patient` | POST | Détection de doublons (nom, prénom, date, mobile) | Aucun flux d'erreur | 200 | - | - |

### Endpoints de création et modification

| Endpoint | Méthode | Responsabilité | Scénarios d'erreur | Code HTTP | Exception | Message retourné |
|----------|---------|----------------|-------------------|-----------|-----------|------------------|
| `/` | POST | Création standard d'un patient complet | Validation DTO échouée | 400 | `CustomValidationException` | `Erreur lors de la validation des données d'entrée` (+ détails `FieldErrorDTO`) |
| | | | Numéro de pièce déjà utilisé | 400 | `CustomValidationException` | `Un patient avec ce numéro de pièce d'identité existe déjà` |
| `/vmsas` | POST | Création complète d'un patient MSAS + contacts/soins | Validations métier | 400 | `CustomValidationException` | Messages de `PatientEditionValidation`, `PatientContactEditionValidation`, etc. |
| `/{identifier}` | PATCH | Patch JSON générique (remplacement) | JSON Patch invalide | - | `JSONException` (loggée) | Patch inchangé (pas d'exception levée) |
| | | | Erreurs de validation/patient introuvable | Variable | Exceptions du service | Messages métier du service |
| `/v2/{identifier}` | PATCH | Mise à jour PatientDto directe | Patient introuvable | 404 | `ResourceNotFoundException` | Message du service |
| `/vmsas/{identifier}` | PATCH | Patch JSON sur patient MSAS | Erreurs patch/validation | 400/404 | `CustomValidationException` ou `ResourceNotFoundException` | Messages du patch (champ invalide, patient introuvable) |

### Endpoints de gestion des contacts

| Endpoint | Méthode | Responsabilité | Scénarios d'erreur | Code HTTP | Exception | Message retourné |
|----------|---------|----------------|-------------------|-----------|-----------|------------------|
| `/{patientId}/contacts` | GET | Liste les contacts d'un patient | Patient inexistant | 404 | `ResourceNotFoundException` | `Pas de patients avec l'identifiant {id}` |
| `/{patientId}/contacts/{contactId}` | DELETE | Supprime un contact | Patient inexistant | 404 | `ResourceNotFoundException` | `Pas de patients avec l'identifiant {id}` |
| | | | Contact inexistant | 404 | `ResourceNotFoundException` | `Pas de contact avec l'identifiant {contactId}` |

### Endpoints de gestion du passeport médical

| Endpoint | Méthode | Responsabilité | Scénarios d'erreur | Code HTTP | Exception | Message retourné |
|----------|---------|----------------|-------------------|-----------|-----------|------------------|
| `/passport` | POST | Attribution d'un passeport médical | Identifiant patient manquant | 400 | `CustomValidationException` | `L'identifiant du patient est une information obligatoire` |
| | | | Référence passeport manquante | 400 | `CustomValidationException` | `La référence du passeport médical est une information obligatoire` |
| | | | Patient introuvable | 404 | `ResourceNotFoundException` | `Pas de patient avec l'identifiant {id}` |

### Endpoints de génération de carte de santé

| Endpoint | Méthode | Responsabilité | Scénarios d'erreur | Code HTTP | Exception | Message retourné |
|----------|---------|----------------|-------------------|-----------|-----------|------------------|
| `/generate-health-card` | POST | Génère et stocke la carte de santé PDF | Identifiant patient absent | 400 | `CustomValidationException` | `Veuillez renseigner l'identifiant du patient pour lequel il faut générer la carte` |
| | | | Configuration organisme introuvable | 400 | `CustomValidationException` | `Impossible de récupérer le modèle de carte` |
| | | | Modèle de carte non renseigné | 400 | `CustomValidationException` | `Veuillez renseigner le modèle de carte à utiliser` |
| | | | Erreur serialization JSON | 400 | `CustomValidationException` | `Erreur lors du mapping dans generateHealthCard {cause}` |
| `/generate-health-card/stream-resources/{patientId}` | GET | Télécharge la carte PDF stockée | Patient inexistant | 404 | `ResourceNotFoundException` | `Pas de patient avec l'identifiant {id}` |
| | | | Carte non générée | 200 | - | Corps de réponse `null` (pas d'erreur) |

### Endpoints de migration

| Endpoint | Méthode | Responsabilité | Scénarios d'erreur | Code HTTP | Exception | Message retourné |
|----------|---------|----------------|-------------------|-----------|-----------|------------------|
| `/migration` | POST | Migration des patients uniquement | Erreur récupération token OAuth | 400 | `CustomValidationException` | `Erreur lors de la récupération du token : {stack}` |
| `/migration/medical-records` | POST | Migration patients + dossiers médicaux (asynchrone) | Erreur récupération token OAuth | 400 | `CustomValidationException` | `Erreur lors de la récupération du token : {stack}` |
| `/yone-wi/migration/patient` | GET | Migration vers YoneWi (batch) | Aucun flux d'erreur explicite | 200 | - | Erreurs loggées uniquement |

### Endpoints de synchronisation partenaires

| Endpoint | Méthode | Responsabilité | Scénarios d'erreur | Code HTTP | Exception | Message retourné |
|----------|---------|----------------|-------------------|-----------|-----------|------------------|
| `/partner` | POST | Synchronise un patient côté partenaires (ex: PassMousso) | Patient introuvable | 404 | `ResourceNotFoundException` | `Pas de patient avec l'identifiant {id}` |

### Endpoints de statistiques et rapports

| Endpoint | Méthode | Responsabilité | Scénarios d'erreur | Code HTTP | Exception | Message retourné |
|----------|---------|----------------|-------------------|-----------|-----------|------------------|
| `/patients-by-range-sexes` | GET | Agrégation nb patients par tranches d'âge / sexe (array) | Aucun flux d'erreur | 200 | - | - |
| `/patients-by-range-sexes/v2` | GET | Variante DTO | Aucun flux d'erreur | 200 | - | - |
| `/patients-by-sexes` | GET | Totaux par sexe | Aucun flux d'erreur | 200 | - | - |
| `/patients-by-sexes/v2` | GET | Distribution âge/sexe (DTO) | Aucun flux d'erreur | 200 | - | - |
| `/patients-by-sexes/v3` | GET | Distribution V3 | Aucun flux d'erreur | 200 | - | - |
| `/patients-reports` | GET | Rapports synthétiques (sexe, tranches d'âge) | Aucun flux d'erreur | 200 | - | - |

---

## Notes importantes

### Comportements généraux

- **`findMandatoryOne(...)`** : Toutes les méthodes utilisant `patientService.findMandatoryOne(...)` lèvent systématiquement une `ResourceNotFoundException` avec le message fourni lorsqu'un patient/contact n'existe pas.

- **Validations métier** : Les validations d'entités (`validateInputs`, `PatientEditionValidation`, `PatientContactEditionValidation`, etc.) aboutissent à une `CustomValidationException` contenant une liste de `FieldErrorDTO` qui décrit les champs invalides côté client.

- **Migrations asynchrones** : Les méthodes asynchrones de migration renvoient immédiatement `200 OK` mais journalisent les erreurs dans les tâches `CompletableFuture`. Seul l'échec d'obtention du token est renvoyé au client via `CustomValidationException`.

### Codes de statut HTTP

- **200 OK** : Succès de l'opération
- **400 Bad Request** : Erreur de validation ou données invalides (`CustomValidationException`)
- **404 Not Found** : Ressource introuvable (`ResourceNotFoundException`)
- **500 Internal Server Error** : Erreur technique interne

### Types d'exceptions

- **`ResourceNotFoundException`** : Ressource (patient, contact) inexistante
- **`CustomValidationException`** : Validation métier échouée, contient des `FieldErrorDTO`
- **`JSONException`** : Erreur de parsing JSON (loggée, pas toujours levée)

---

## Matrice de décision rapide

| Vous voulez... | Endpoint à utiliser | Méthode |
|----------------|---------------------|---------|
| Chercher un patient par ID | `/{patient-id}` | GET |
| Chercher par numéro unique de santé | `/identifications/v2` | GET |
| Chercher par passeport médical | `/passport/{patient-id}/{organismId}` | GET |
| Créer un nouveau patient | `/` | POST |
| Créer un patient MSAS complet | `/vmsas` | POST |
| Modifier un patient | `/v2/{identifier}` | PATCH |
| Détecter les doublons | `/check-likeness-patient` | POST |
| Générer une carte de santé | `/generate-health-card` | POST |
| Télécharger une carte de santé | `/generate-health-card/stream-resources/{patientId}` | GET |
| Lister les contacts d'un patient | `/{patientId}/contacts` | GET |
| Obtenir des statistiques | `/patients-by-sexes`, `/patients-reports` | GET |
