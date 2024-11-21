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