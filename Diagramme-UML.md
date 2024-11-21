# Diagramme

![Untitled diagram-2024-11-21-231831](https://github.com/user-attachments/assets/f7984476-d3c6-45b6-98e1-58dc29edf159)


## Explication du diagramme

Le système de gestion de cas criminels implémente une série de classes permettant une organisation hiérarchique des données et une simplification de la logique métier. Ce système offre un modèle extensible pour gérer des cas criminels, leurs participants, les preuves associées, et bien plus.

Case (Dossier de Cas)
Un objet Case représente un cas criminel unique. Il inclut les informations nécessaires à son suivi et à sa gestion.

Attributes:

case_id : identifiant unique du cas.
crime_type : type de crime (vol, agression, etc.).
location : lieu de l’incident.
open_date / close_date : dates d'ouverture et de clôture.
status : état actuel du cas (ouvert, clos, en cours d’enquête).
evidence_list : liste des preuves liées au cas.
participation_list : liste des participants impliqués dans le cas.
Méthodes:

add_evidence() : Ajoute une preuve à la liste en créant une relation avec un objet Evidence.
add_participation() : Enregistre une participation en lien avec un objet TypeParticipation.
change_status() : Modifie l'état actuel du dossier.
generate_report() : Génère un rapport synthétisant les détails du cas.
display_details() : Affiche les informations principales du cas pour consultation rapide.
Personne
Un objet Personne représente une personne impliquée dans un ou plusieurs cas (suspect, témoin, victime).

Attributes:

person_id : identifiant unique de la personne.
name : nom de la personne.
date_of_birth : date de naissance.
physical_description : description physique.
contact_info : informations de contact.
involved_cases : liste des cas dans lesquels cette personne est impliquée.
Méthodes:

add_case() : Ajoute un cas à la liste des cas liés.
display_profile() : Affiche les informations personnelles et leur historique de participation.
TypeParticipation
Cette classe décrit la participation d'une personne dans un cas donné.

Attributes:

participation_id : identifiant unique de la participation.
type_role : rôle de la personne ("Suspect", "Témoin", ou "Victime").
linked_case : objet Case lié.
person : objet Personne participant.
Méthodes:

display_participation() : Montre les détails de la participation (rôle, cas, personne impliquée).
Evidence
La classe Evidence représente une preuve collectée lors d'une enquête.

Attributes:

evidence_id : identifiant unique de la preuve.
evidence_type : type de preuve (biologique, électronique, etc.).
description : description détaillée.
collection_date : date de collecte.
collection_location : lieu de collecte.
linked_case : cas auquel cette preuve est associée.
Méthodes:

archive() : Archive la preuve une fois traitée.
display_details() : Affiche les détails de la preuve pour référence.
User (Utilisateur)
Les utilisateurs du système sont modélisés via la classe User.

Attributes:

user_id : identifiant unique.
name : nom de l’utilisateur.
role : rôle de l’utilisateur (enquêteur, superviseur, etc.).
access_level : niveau d'accès de l’utilisateur.
tracked_cases : liste des cas suivis par l'utilisateur.
Méthodes:

assign_case() : Associe un cas à l’utilisateur.
generate_report() : Génère un rapport pour un cas suivi.
modify_case() : Permet de modifier les détails d’un cas (en fonction des autorisations).
display_cases() : Affiche la liste des cas suivis.
ActionLog (Journal d’Actions)
ActionLog est une classe qui enregistre l'historique des actions effectuées par les utilisateurs sur les cas.

Attributes:

action_id : identifiant unique.
action_date : date de l’action.
user : utilisateur ayant effectué l’action.
action_description : description de l’action.
linked_case : cas concerné par l’action.
Méthodes:

log_action() : Enregistre une action dans le journal.
display_history() : Affiche l’historique des actions pour un cas donné.
search_actions() : Recherche des actions spécifiques en fonction de critères (utilisateur, période, etc.).
Report
Un objet Report représente un rapport généré pour un cas.

Attributes:

report_id : identifiant unique.
report_date : date du rapport.
content : contenu détaillé.
linked_case : cas concerné.
Méthodes:

generate_content() : Produit le contenu du rapport à partir des données.
export() : Exporte le rapport au format souhaité (PDF, CSV, etc.).
display_report() : Affiche le rapport généré.
SearchFilter (Filtre de Recherche)
Permet de rechercher des cas selon des critères spécifiques.

Attributes:

search_criteria : dictionnaire de critères.
results : liste des cas correspondant.
Méthodes:

execute_search() : Effectue une recherche basée sur les critères spécifiés.
apply_filter() : Applique des filtres additionnels.
display_results() : Affiche les résultats de la recherche.
CaseStatus
La classe CaseStatus suit l’évolution d’un cas au fil du temps.

Attributes:

status : statut actuel du cas.
status_history : historique des statuts.
Méthodes:

update_status() : Met à jour le statut et ajoute une entrée à l’historique.
display_current_status() : Montre le statut actuel.
display_status_history() : Affiche tout l’historique des statuts.
AccessControl
Permet de gérer les niveaux d’accès des utilisateurs.

Attributes:

access_level : niveau d’accès.
associated_user : utilisateur associé.
Méthodes:

set_access() : Définit un niveau d’accès pour un utilisateur.
verify_access() : Vérifie si un utilisateur possède les droits nécessaires.
modify_access() : Modifie le niveau d’accès d’un utilisateur.
Contrôleurs
Les contrôleurs assurent l’interface entre la logique métier et l’interface utilisateur ou la base de données. Ils vérifient la validité des actions avant de modifier la base et utilisent les classes ci-dessus pour garantir la cohérence et la lisibilité du code.
### Code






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

    Case "1" *-- "0..n" TypeParticipation : inclut
    Case "1" *-- "0..n" Evidence : contient
    TypeParticipation "1" *-- "1" Personne : référence
    Evidence "1" *-- "1" Case : appartient à
    ActionLog "1" *-- "0..n" Case : est lié à
    Report "1" *-- "1" Case : référence
    CaseStatus "1" *-- "1" Case : suit l'évolution
    AccessControl "1" *-- "1" User : gère les accès