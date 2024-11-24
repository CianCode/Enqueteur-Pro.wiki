# Diagramme
![Untitled diagram-2024-11-24-145605](https://github.com/user-attachments/assets/36c95011-6ff4-4215-b0cf-33b683be3807)
## description du diagramme
Le logiciel de gestion de cas criminels repose sur une série de classes permettant de structurer et d'organiser les informations relatives à des enquêtes, des preuves, des individus impliqués, et des utilisateurs du système. Cette hiérarchie introduit différents niveaux d'abstraction, rendant la gestion des enquêtes efficace et évolutive.

**Case**

Représente un dossier d'enquête criminelle.

1.  Attributs :
* case_id : Identifiant unique du dossier.
* crime_type : Type de crime (par exemple, vol, meurtre).
* location : Lieu du crime.
* open_date et close_date : Dates d'ouverture et de clôture de l'enquête.
* status : État actuel du dossier (ouvert, fermé, en cours).
* evidence_list : Liste des preuves associées (objets Evidence).
* participation_list : Liste des personnes impliquées avec leur rôle (objets TypeParticipation).
2.  Méthodes :
* add_evidence() : Ajoute une preuve au dossier.
* add_participation() : Ajoute un participant au dossier.
* change_status() : Modifie l'état de l'enquête.
* generate_report() : Génère un rapport complet sur l'enquête.
* display_details() : Affiche les détails du dossier.

**Personne**

Représente une personne impliquée dans des enquêtes (suspect, témoin, victime).

1. Attributs :
* person_id : Identifiant unique.
* name : Nom complet.
* date_of_birth : Date de naissance.
* physical_description : Description physique.
* contact_info : Coordonnées.
* involved_cases : Liste des enquêtes liées (objets Case).
2. Méthodes :
* add_case() : Ajoute une enquête dans laquelle la personne est impliquée.
* display_profile() : Affiche les informations personnelles et les dossiers associés.

**TypeParticipation**

Représente un rôle joué par une personne dans une enquête donnée.

1. Attributs :
* participation_id : Identifiant unique.
* type_role : Rôle joué (suspect, témoin, victime).
* linked_case : Référence à l'enquête concernée.
* person : Référence à l'objet Personne.
2. Méthodes :
* display_participation() : Affiche les détails de la participation.

**Evidence**

Représente une preuve associée à une enquête.

1. Attributs :
* evidence_id : Identifiant unique.
* evidence_type : Type de preuve (biologique, électronique, etc.).
* description : Description détaillée de la preuve.
* collection_date et collection_location : Date et lieu de collecte.
* linked_case : Référence à l'enquête liée.
2. Méthodes :
* archive() : Archive la preuve.
* display_details() : Affiche les informations relatives à la preuve.

**User**

Représente un utilisateur du système, comme un enquêteur ou un superviseur.

1. Attributs :
* user_id, name : Identifiant et nom.
* role : Rôle dans le système (par exemple, "Enquêteur").
* access_level : Niveau d'accès.
* tracked_cases : Liste des enquêtes suivies (objets Case).
2.  Méthodes :
* assign_case() : Assigne un dossier à l'utilisateur.
* generate_report() : Génère un rapport pour une enquête spécifique.
* modify_case() : Modifie un dossier existant.
* display_cases() : Affiche les dossiers suivis par l'utilisateur.

**ActionLog**

Journalise les actions effectuées dans le système.

1. Attributs :
* action_id : Identifiant unique.
* action_date : Date de l'action.
* user : Référence à l'utilisateur ayant effectué l'action.
* action_description : Description de l'action.
* linked_case : Référence au dossier concerné.
2.  Méthodes :
* log_action() : Enregistre une action.
* display_history() : Affiche l'historique des actions pour un dossier.
* search_actions() : Recherche des actions spécifiques dans une période donnée.

Report
Représente un rapport généré pour une enquête.

1.  Attributs :
* report_id, report_date : Identifiant et date du rapport.
* content : Contenu du rapport.
* linked_case : Référence à l'enquête concernée.
2.  Méthodes :
* generate_content() : Génère le contenu du rapport.
* export() : Exporte le rapport dans un format donné.
* display_report() : Affiche le contenu du rapport.

**SearchFilter**

Permet de rechercher des dossiers ou des preuves selon des critères spécifiques.

1. Attributs :
* search_criteria : Critères de recherche.
* results : Liste des résultats trouvés.
2. Méthodes :
* execute_search() : Exécute une recherche sur les dossiers.
* apply_filter() : Applique un filtre supplémentaire.
* display_results() : Affiche les résultats.

**CaseStatus**

Gère l'état d'un dossier et son historique.

1. Attributs :
* status : État actuel.
* status_history : Historique des états.
2. Méthodes :
* update_status() : Met à jour l'état.
* display_current_status() : Affiche l'état actuel.
* display_status_history() : Affiche l'historique des états.

**AccessControl**

Gère les niveaux d'accès des utilisateurs.

1. Attributs :
* access_level : Niveau d'accès.
* associated_user : Utilisateur associé.
2. Méthodes :
* set_access(), verify_access(), modify_access() : Gestion des droits d'accès.

# code
classDiagram
    class Case {
        + case_id : int
        + crime_type : str
        + location : str
        + open_date : str
        + close_date : str
        + status : str
        + evidence_list : list<Evidence>
        + participation_list : list<TypeParticipation>
        + add_evidence(evidence : Evidence) void
        + add_participation(participation : TypeParticipation) void
        + change_status(new_status : str) void
        + generate_report() void
        + display_details() void
    }

    class Personne {
        + person_id : int
        + name : str
        + date_of_birth : str
        + physical_description : str
        + contact_info : str
        + involved_cases : list<Case>
        + add_case(case : Case) void
        + display_profile() void
    }

    class TypeParticipation {
        + participation_id : int
        + type_role : str  // "Suspect", "Witness", or "Victim"
        + linked_case : Case
        + person : Personne
        + display_participation() void
    }

    class Evidence {
        + evidence_id : int
        + evidence_type : str  // e.g., "Biological", "Electronic"
        + description : str
        + collection_date : str
        + collection_location : str
        + linked_case : Case
        + archive() void
        + display_details() void
    }

    class User {
        + user_id : int
        + name : str
        + role : str  // e.g., "Investigator", "Supervisor"
        + access_level : str
        + tracked_cases : list<Case>
        + assign_case(case : Case) void
        + generate_report(case : Case) void
        + modify_case(case : Case, modification : str) void
        + display_cases() void
    }

    class ActionLog {
        + action_id : int
        + action_date : str
        + user : User
        + action_description : str
        + linked_case : Case
        + log_action(user : User, description : str, case : Case) void
        + display_history(case : Case) void
        + search_actions(user : User, start_date : str, end_date : str) list<ActionLog>
    }

    class Report {
        + report_id : int
        + report_date : str
        + content : str
        + linked_case : Case
        + generate_content() void
        + export(format : str) void
        + display_report() void
    }

    class SearchFilter {
        + search_criteria : dict<str, any>
        + results : list<Case>
        + execute_search(criteria : dict<str, any>) list<Case>
        + apply_filter(filter_type : str) list<Case>
        + display_results() void
    }

    class CaseStatus {
        + status : str
        + status_history : list<str>
        + update_status(new_status : str) void
        + display_current_status() str
        + display_status_history() list<str>
    }

    class AccessControl {
        + access_level : str
        + associated_user : User
        + set_access(user : User, level : str) void
        + verify_access(user : User) bool
        + modify_access(user : User, new_level : str) void
    }

    Case "1" o-- "0..n" Evidence : contains
    TypeParticipation "1" --> "1.n" Personne : references
    ActionLog "1..n" --> "1" Case : related to
    Report "0..n" --> "1" Case : linked to
    Case "1" *-- "0.n" Report : generates
    User "0..n" --> "0.n" Case : manages
    User "1.n" *-- "0" ActionLog : performs
    Report "1" <-- "0.n" User : created by
    AccessControl "1" *-- "1" User : manages
    CaseStatus "1" --> "1" Case : tracks
    SearchFilter "0" ..> "0.n" Case : depends on
    SearchFilter "1"..> "1.n" Evidence : depends on
    SearchFilter "0"..> "0.n" Personne : depends on
    Case "1.n" --> "0.n" Personne : involve in