# Detailed Data Model for QAFlow Automation Platform

## 1. Modeling Approach

The platform should use a **hybrid data model** with 3 layers:

### A. Source Integration Layer
Stores metadata and imported snapshots from upstream systems:
- QC database
- business process database
- Power BI exports
- CSV / Excel imports

### B. Operational Application Layer
Stores:
- workflow tasks
- forms
- deviations
- CAPA records
- approvals
- user actions
- rules outcomes
- audit logs

### C. Analytics / Reporting Layer
Stores:
- calculated metrics
- trend results
- exception summaries
- dashboard aggregates

This separation is important because in regulated QA environments you do **not** want raw imported data, user-edited operational data, and derived analytics all mixed together without lineage.

## 2. Core Design Principles

### 2.1 Human Review First
Any autofill, rule output, or AI-generated suggestion should be stored separately from:
- original source values
- user-reviewed values
- final approved values

### 2.2 Full Lineage
Every key business object should be traceable back to:
- source system
- source record
- ingestion run
- transformation rule version
- approving user

### 2.3 Versioning
Forms, rules, and workflow definitions should be versioned because:
- regulated processes change over time
- you need to know which version was active when a record was processed

### 2.4 Controlled Flexibility
Some forms and workflows are standardized, but fields vary by process. Use:
- normalized tables for critical entities
- configurable form schemas for controlled variability

## 3. High-Level Entity Groups

The model can be grouped into these domains:

1. **Identity and Access**
2. **Source Data and Ingestion**
3. **QC / Process Data**
4. **Workflow and Task Orchestration**
5. **Forms and Autofill**
6. **Quality Event Management**
7. **Rules, Validation, and Exceptions**
8. **Analytics and Trend Detection**
9. **Approvals and Electronic Signatures**
10. **Audit and Change History**
11. **Reference / Master Data**
12. **AI Assistance and Human Review**

## 4. Detailed Entity Model

### 4.1 Identity and Access

#### Entity: `users`
Represents application users.

**Key fields**
- `user_id` (PK)
- `employee_number` (nullable, unique)
- `first_name`
- `last_name`
- `email` (unique)
- `status` (active, inactive, locked)
- `department_id` (FK)
- `title`
- `timezone`
- `auth_provider`
- `last_login_at`
- `created_at`
- `updated_at`

**Purpose**
Used for ownership, approval, audit, and task assignment.

#### Entity: `roles`
Defines role-based access.

**Fields**
- `role_id` (PK)
- `role_name`
- `role_code`
- `description`
- `is_system_role`
- `created_at`

Examples:
- QA_ANALYST
- QA_MANAGER
- COMPLIANCE_REVIEWER
- SYSTEM_ADMIN
- PROCESS_OWNER

#### Entity: `user_roles`
Many-to-many between users and roles.

**Fields**
- `user_role_id` (PK)
- `user_id` (FK)
- `role_id` (FK)
- `assigned_by_user_id` (FK)
- `assigned_at`
- `expires_at` (nullable)

#### Entity: `permissions`
Optional fine-grained permissions.

**Fields**
- `permission_id` (PK)
- `permission_code`
- `permission_name`
- `description`

#### Entity: `role_permissions`
Maps permissions to roles.

**Fields**
- `role_permission_id` (PK)
- `role_id` (FK)
- `permission_id` (FK)

#### Entity: `departments`
Reference for organizational grouping.

**Fields**
- `department_id` (PK)
- `department_name`
- `department_code`
- `manager_user_id` (FK, nullable)

### 4.2 Source Data and Ingestion

#### Entity: `source_systems`
Defines integrated source systems.

**Fields**
- `source_system_id` (PK)
- `source_name`
- `source_type`  
  Examples: SQL_DB, POWER_BI_EXPORT, CSV_IMPORT, EXCEL_IMPORT, API
- `description`
- `is_active`
- `owner_department_id` (FK)
- `connection_reference`
- `created_at`
- `updated_at`

#### Entity: `source_objects`
Represents specific tables, views, reports, or files from source systems.

**Fields**
- `source_object_id` (PK)
- `source_system_id` (FK)
- `object_name`
- `object_type`  
  Examples: table, view, report, file_template
- `schema_name`
- `file_pattern`
- `refresh_frequency`
- `is_validated_source`
- `created_at`

Examples:
- `qc_measurements_view`
- `deviation_export_report`
- `weekly_ncr_csv`

#### Entity: `ingestion_runs`
Tracks each import/extract job.

**Fields**
- `ingestion_run_id` (PK)
- `source_system_id` (FK)
- `source_object_id` (FK)
- `run_status`  
  Values: pending, running, completed, failed, partially_completed
- `started_at`
- `completed_at`
- `trigger_type`  
  scheduled, manual, api
- `triggered_by_user_id` (nullable FK)
- `records_read_count`
- `records_loaded_count`
- `records_rejected_count`
- `error_summary`
- `checksum`
- `pipeline_version`
- `created_at`

#### Entity: `source_record_registry`
Tracks unique source records and lineage.

**Fields**
- `source_record_id` (PK)
- `source_system_id` (FK)
- `source_object_id` (FK)
- `external_record_key`
- `external_parent_key` (nullable)
- `ingestion_run_id` (FK)
- `record_hash`
- `effective_timestamp`
- `raw_payload_json`
- `created_at`

**Purpose**
Allows traceability back to source records even if transformed downstream.

#### Entity: `ingestion_errors`
Stores row-level or file-level ingestion failures.

**Fields**
- `ingestion_error_id` (PK)
- `ingestion_run_id` (FK)
- `source_record_id` (nullable FK)
- `error_type`
- `error_code`
- `error_message`
- `field_name` (nullable)
- `rejected_value` (nullable)
- `created_at`

### 4.3 QC / Process Data

This section stores normalized operational data derived from source systems.

#### Entity: `products`
Medical device or product family reference.

**Fields**
- `product_id` (PK)
- `product_code`
- `product_name`
- `product_family`
- `device_class`
- `is_active`
- `created_at`

#### Entity: `manufacturing_lots`
Represents production lots/batches.

**Fields**
- `lot_id` (PK)
- `lot_number`
- `product_id` (FK)
- `manufacture_date`
- `expiration_date` (nullable)
- `status`
- `source_record_id` (nullable FK)
- `created_at`
- `updated_at`

#### Entity: `work_orders`
Operational work orders tied to lots/processes.

**Fields**
- `work_order_id` (PK)
- `work_order_number`
- `lot_id` (FK)
- `product_id` (FK)
- `status`
- `opened_at`
- `closed_at`
- `source_record_id` (nullable FK)

#### Entity: `process_steps`
Defines process stages where QC/business data is collected.

**Fields**
- `process_step_id` (PK)
- `process_code`
- `process_name`
- `sequence_number`
- `description`
- `is_quality_critical`
- `created_at`

Examples:
- Incoming Inspection
- In-Process Inspection
- Final Release Review
- Packaging Verification

#### Entity: `qc_samples`
Represents a sampled inspection unit or sample group.

**Fields**
- `sample_id` (PK)
- `lot_id` (FK)
- `work_order_id` (nullable FK)
- `process_step_id` (FK)
- `sample_identifier`
- `sample_type`
- `sample_size`
- `collected_at`
- `collected_by_user_id` (nullable FK)
- `source_record_id` (nullable FK)
- `created_at`

#### Entity: `qc_test_definitions`
Master list of QC tests/measurements.

**Fields**
- `test_definition_id` (PK)
- `test_code`
- `test_name`
- `test_category`
- `description`
- `unit_of_measure`
- `data_type`  
  numeric, categorical, boolean, text
- `is_critical_to_quality`
- `lower_spec_limit` (nullable)
- `upper_spec_limit` (nullable)
- `target_value` (nullable)
- `method_reference`
- `active_version_id` (nullable FK to `test_definition_versions`)
- `created_at`

#### Entity: `test_definition_versions`
Versioned definition of test methods and limits.

**Fields**
- `test_definition_version_id` (PK)
- `test_definition_id` (FK)
- `version_number`
- `effective_from`
- `effective_to` (nullable)
- `lower_spec_limit` (nullable)
- `upper_spec_limit` (nullable)
- `target_value` (nullable)
- `sampling_plan`
- `procedure_reference`
- `approved_by_user_id` (FK)
- `approved_at`

#### Entity: `qc_results`
Stores actual measured or observed QC results.

**Fields**
- `qc_result_id` (PK)
- `sample_id` (FK)
- `test_definition_id` (FK)
- `test_definition_version_id` (FK)
- `result_value_numeric` (nullable)
- `result_value_text` (nullable)
- `result_value_boolean` (nullable)
- `result_unit`
- `result_status`  
  pass, fail, warning, inconclusive, pending_review
- `observed_at`
- `entered_at`
- `entered_by_user_id` (nullable FK)
- `source_record_id` (nullable FK)
- `is_auto_imported`
- `is_manually_corrected`
- `correction_reason` (nullable)
- `review_status`
- `created_at`
- `updated_at`

#### Entity: `qc_result_annotations`
Human comments or context on results.

**Fields**
- `annotation_id` (PK)
- `qc_result_id` (FK)
- `annotation_type`
- `comment_text`
- `created_by_user_id` (FK)
- `created_at`

#### Entity: `process_metrics`
Operational process KPIs imported or computed.

**Fields**
- `process_metric_id` (PK)
- `metric_definition_id` (FK)
- `product_id` (nullable FK)
- `lot_id` (nullable FK)
- `work_order_id` (nullable FK)
- `process_step_id` (nullable FK)
- `metric_timestamp`
- `metric_value_numeric`
- `metric_value_text` (nullable)
- `source_record_id` (nullable FK)
- `created_at`

Examples:
- cycle time
- rework count
- inspection queue time
- yield percentage

#### Entity: `metric_definitions`
Master definition for business/process metrics.

**Fields**
- `metric_definition_id` (PK)
- `metric_code`
- `metric_name`
- `metric_category`
- `description`
- `unit_of_measure`
- `aggregation_type`
- `threshold_low` (nullable)
- `threshold_high` (nullable)
- `is_active`

### 4.4 Workflow and Task Orchestration

#### Entity: `workflow_definitions`
Defines reusable workflow templates.

**Fields**
- `workflow_definition_id` (PK)
- `workflow_code`
- `workflow_name`
- `description`
- `workflow_type`  
  deviation, capa, review, release, report_generation
- `version_number`
- `status`
- `effective_from`
- `effective_to` (nullable)
- `created_by_user_id` (FK)
- `created_at`

#### Entity: `workflow_instances`
A specific workflow execution.

**Fields**
- `workflow_instance_id` (PK)
- `workflow_definition_id` (FK)
- `related_entity_type`
- `related_entity_id`
- `status`  
  pending, in_progress, on_hold, completed, cancelled
- `started_at`
- `completed_at`
- `initiated_by_user_id` (nullable FK)
- `trigger_source`  
  manual, rule_engine, scheduled_job, ai_suggestion
- `priority`
- `current_step_code`
- `created_at`
- `updated_at`

Examples of `related_entity_type`:
- deviation
- capa
- report
- form_instance

#### Entity: `workflow_steps`
Defines steps within a workflow template.

**Fields**
- `workflow_step_id` (PK)
- `workflow_definition_id` (FK)
- `step_code`
- `step_name`
- `sequence_number`
- `step_type`  
  review, approve, enter_data, investigate, complete_form, close
- `required_role_id` (nullable FK)
- `sla_hours` (nullable)
- `is_mandatory`
- `created_at`

#### Entity: `workflow_tasks`
Task instances assigned during workflow execution.

**Fields**
- `workflow_task_id` (PK)
- `workflow_instance_id` (FK)
- `workflow_step_id` (FK)
- `assigned_to_user_id` (nullable FK)
- `assigned_to_role_id` (nullable FK)
- `task_status`
- `due_at` (nullable)
- `started_at` (nullable)
- `completed_at` (nullable)
- `completion_notes`
- `created_at`
- `updated_at`

### 4.5 Forms and Autofill

#### Entity: `form_templates`
Standardized form definitions.

**Fields**
- `form_template_id` (PK)
- `form_code`
- `form_name`
- `form_category`  
  deviation, capa, ncr, review, release, summary
- `version_number`
- `status`
- `effective_from`
- `effective_to` (nullable)
- `requires_signature`
- `created_by_user_id` (FK)
- `approved_by_user_id` (nullable FK)
- `approved_at` (nullable)

#### Entity: `form_fields`
Defines fields within a form template.

**Fields**
- `form_field_id` (PK)
- `form_template_id` (FK)
- `field_name`
- `field_label`
- `field_type`  
  text, textarea, number, date, datetime, dropdown, checkbox, radio
- `is_required`
- `is_read_only`
- `default_value` (nullable)
- `validation_rule_id` (nullable FK)
- `display_order`
- `data_binding_path` (nullable)
- `help_text` (nullable)

**Purpose**
`data_binding_path` maps the field to a source attribute or internal attribute for autofill.

#### Entity: `form_instances`
Created forms for actual business events.

**Fields**
- `form_instance_id` (PK)
- `form_template_id` (FK)
- `related_entity_type`
- `related_entity_id`
- `status`  
  draft, in_review, approved, rejected, submitted, superseded
- `created_by_user_id` (FK)
- `assigned_reviewer_user_id` (nullable FK)
- `created_at`
- `submitted_at` (nullable)
- `approved_at` (nullable)
- `version_number`

#### Entity: `form_field_values`
Stores field values entered or auto-populated.

**Fields**
- `form_field_value_id` (PK)
- `form_instance_id` (FK)
- `form_field_id` (FK)
- `proposed_value_text` (nullable)
- `proposed_value_numeric` (nullable)
- `proposed_value_date` (nullable)
- `final_value_text` (nullable)
- `final_value_numeric` (nullable)
- `final_value_date` (nullable)
- `value_source_type`  
  manual, source_data, rules_engine, ai_assist, copied_forward
- `source_record_id` (nullable FK)
- `confidence_score` (nullable)
- `review_status`  
  pending, accepted, rejected, modified
- `reviewed_by_user_id` (nullable FK)
- `reviewed_at` (nullable)
- `change_reason` (nullable)

This is one of the most important tables in the model because it separates:
- proposed/autofilled values
- final approved values

#### Entity: `form_attachments`
Files attached to a form.

**Fields**
- `form_attachment_id` (PK)
- `form_instance_id` (FK)
- `file_name`
- `file_type`
- `storage_uri`
- `uploaded_by_user_id` (FK)
- `uploaded_at`

### 4.6 Quality Event Management

#### Entity: `deviations`
Deviation or nonconformance events.

**Fields**
- `deviation_id` (PK)
- `deviation_number`
- `title`
- `description`
- `severity`
- `status`
- `source_type`  
  manual, threshold_rule, imported, workflow_trigger
- `detected_at`
- `reported_at`
- `reported_by_user_id` (nullable FK)
- `product_id` (nullable FK)
- `lot_id` (nullable FK)
- `work_order_id` (nullable FK)
- `process_step_id` (nullable FK)
- `form_instance_id` (nullable FK)
- `workflow_instance_id` (nullable FK)
- `initial_disposition`
- `final_disposition` (nullable)
- `closed_at` (nullable)
- `closed_by_user_id` (nullable FK)

#### Entity: `deviation_impacted_results`
Links deviations to specific QC results.

**Fields**
- `deviation_impacted_result_id` (PK)
- `deviation_id` (FK)
- `qc_result_id` (FK)
- `impact_type`
- `created_at`

#### Entity: `capa_records`
Corrective and preventive action records.

**Fields**
- `capa_id` (PK)
- `capa_number`
- `title`
- `description`
- `source_deviation_id` (nullable FK)
- `status`
- `priority`
- `owner_user_id` (FK)
- `opened_at`
- `due_at`
- `closed_at` (nullable)
- `effectiveness_check_due_at` (nullable)
- `effectiveness_status` (nullable)

#### Entity: `capa_actions`
Specific action items under a CAPA.

**Fields**
- `capa_action_id` (PK)
- `capa_id` (FK)
- `action_type`
- `action_description`
- `assigned_to_user_id` (nullable FK)
- `due_at` (nullable)
- `completed_at` (nullable)
- `status`
- `verification_required`
- `verification_user_id` (nullable FK)
- `verification_at` (nullable)

#### Entity: `investigations`
Investigation records associated with deviations/CAPA.

**Fields**
- `investigation_id` (PK)
- `related_entity_type`
- `related_entity_id`
- `investigation_number`
- `summary`
- `root_cause_category`
- `root_cause_description`
- `started_at`
- `completed_at`
- `owner_user_id` (FK)
- `status`

### 4.7 Rules, Validation, and Exceptions

#### Entity: `business_rules`
Reusable rules for validation, threshold checks, and automation triggers.

**Fields**
- `rule_id` (PK)
- `rule_code`
- `rule_name`
- `rule_category`  
  validation, threshold, workflow_trigger, autofill, alerting
- `description`
- `rule_expression`
- `severity`
- `is_active`
- `version_number`
- `effective_from`
- `effective_to` (nullable)
- `created_by_user_id` (FK)
- `approved_by_user_id` (nullable FK)
- `approved_at` (nullable)

Examples:
- defect rate > threshold for 3 consecutive lots
- missing required sample value
- autofill lot number into deviation form

#### Entity: `rule_execution_runs`
Tracks rule engine processing runs.

**Fields**
- `rule_execution_run_id` (PK)
- `run_type`
- `started_at`
- `completed_at`
- `status`
- `triggered_by`
- `context_scope`
- `error_summary` (nullable)

#### Entity: `rule_results`
Stores output of rules applied to records.

**Fields**
- `rule_result_id` (PK)
- `rule_execution_run_id` (FK)
- `rule_id` (FK)
- `entity_type`
- `entity_id`
- `result_status`  
  passed, failed, warning, triggered
- `result_message`
- `proposed_action_type` (nullable)
- `proposed_action_payload_json` (nullable)
- `created_at`

#### Entity: `validation_rules`
Field-level or object-level validation definitions.

**Fields**
- `validation_rule_id` (PK)
- `validation_code`
- `validation_name`
- `applies_to_entity`
- `expression`
- `error_message`
- `severity`
- `is_active`

#### Entity: `validation_results`
Stores validation output on forms/data.

**Fields**
- `validation_result_id` (PK)
- `validation_rule_id` (FK)
- `entity_type`
- `entity_id`
- `field_name` (nullable)
- `result_status`
- `message`
- `created_at`

#### Entity: `exceptions`
Tracks system-detected exceptions needing review.

**Fields**
- `exception_id` (PK)
- `exception_type`
- `related_entity_type`
- `related_entity_id`
- `severity`
- `status`  
  open, under_review, resolved, dismissed
- `summary`
- `detected_by`  
  ingestion, rule_engine, analytics, manual
- `detected_at`
- `assigned_to_user_id` (nullable FK)
- `resolved_at` (nullable)
- `resolution_notes` (nullable)

Examples:
- missing required QC data
- conflicting lot association
- out-of-trend metric
- autofill confidence below threshold

### 4.8 Analytics and Trend Detection

#### Entity: `analysis_definitions`
Defines reusable analyses.

**Fields**
- `analysis_definition_id` (PK)
- `analysis_code`
- `analysis_name`
- `analysis_type`
- `description`
- `calculation_logic`
- `schedule_frequency`
- `is_active`
- `version_number`

Examples:
- rolling defect trend
- lot failure trend
- repeated deviation category trend
- process cycle time trend

#### Entity: `analysis_runs`
Execution history for analyses.

**Fields**
- `analysis_run_id` (PK)
- `analysis_definition_id` (FK)
- `started_at`
- `completed_at`
- `status`
- `run_scope`
- `error_summary` (nullable)

#### Entity: `analysis_results`
Stores outputs of analytical routines.

**Fields**
- `analysis_result_id` (PK)
- `analysis_run_id` (FK)
- `entity_type`
- `entity_id`
- `result_period_start`
- `result_period_end`
- `metric_name`
- `metric_value`
- `threshold_breach_flag`
- `trend_direction`
- `result_summary`
- `result_payload_json`
- `created_at`

#### Entity: `trend_signals`
Stores detected trends that may trigger action.

**Fields**
- `trend_signal_id` (PK)
- `analysis_result_id` (FK)
- `signal_type`
- `severity`
- `signal_title`
- `signal_description`
- `recommended_action`
- `requires_human_review`
- `review_status`
- `reviewed_by_user_id` (nullable FK)
- `reviewed_at` (nullable)

Examples:
- 4-week increasing defect rate
- repeated failure in same test type
- CAPA recurrence pattern

#### Entity: `dashboard_snapshots`
Precomputed dashboard aggregates.

**Fields**
- `dashboard_snapshot_id` (PK)
- `snapshot_date`
- `dashboard_type`
- `dimension_json`
- `metric_json`
- `generated_at`

### 4.9 Approvals and Electronic Signatures

#### Entity: `approvals`
Generic approval records.

**Fields**
- `approval_id` (PK)
- `entity_type`
- `entity_id`
- `approval_type`
- `approval_status`  
  pending, approved, rejected, withdrawn
- `requested_by_user_id` (FK)
- `requested_at`
- `decided_by_user_id` (nullable FK)
- `decided_at` (nullable)
- `decision_comments` (nullable)

Examples:
- form submission approval
- deviation closure approval
- CAPA effectiveness approval
- rule version approval

#### Entity: `electronic_signatures`
Stores signature events for regulated approval.

**Fields**
- `signature_id` (PK)
- `approval_id` (FK)
- `user_id` (FK)
- `signed_at`
- `signature_meaning`
- `auth_method`
- `signature_hash`
- `reason_for_signature`

Important note: actual implementation should align with your electronic records/signature requirements.

### 4.10 Audit and Change History

#### Entity: `audit_events`
Central immutable audit log.

**Fields**
- `audit_event_id` (PK)
- `event_timestamp`
- `user_id` (nullable FK)
- `system_actor`
- `entity_type`
- `entity_id`
- `action_type`  
  create, update, delete, approve, reject, import, autofill_proposed, autofill_accepted, rule_triggered
- `old_value_json` (nullable)
- `new_value_json` (nullable)
- `change_reason` (nullable)
- `session_id` (nullable)
- `ip_address` (nullable)
- `correlation_id`

This is essential for audit readiness.

#### Entity: `entity_versions`
Optional point-in-time snapshots for critical objects.

**Fields**
- `entity_version_id` (PK)
- `entity_type`
- `entity_id`
- `version_number`
- `snapshot_json`
- `created_at`
- `created_by_user_id` (nullable FK)

Useful for forms, deviations, CAPAs, and rule definitions.

### 4.11 Reference / Master Data

#### Entity: `status_codes`
Central status configuration.

**Fields**
- `status_code_id` (PK)
- `domain_name`
- `status_code`
- `status_label`
- `description`
- `display_order`
- `is_active`

#### Entity: `severity_levels`
Reference table for severity ratings.

**Fields**
- `severity_id` (PK)
- `severity_code`
- `severity_label`
- `severity_rank`
- `description`

#### Entity: `root_cause_categories`
Reference for investigations/CAPA.

**Fields**
- `root_cause_category_id` (PK)
- `category_code`
- `category_name`
- `description`
- `is_active`

Examples:
- human error
- training gap
- equipment issue
- supplier issue
- process design
- documentation issue

#### Entity: `disposition_codes`
Reference for quality event disposition.

**Fields**
- `disposition_code_id` (PK)
- `disposition_code`
- `disposition_label`
- `description`

### 4.12 AI Assistance and Human Review

#### Entity: `ai_assistance_requests`
Tracks AI assist requests.

**Fields**
- `ai_request_id` (PK)
- `request_type`  
  summarization, anomaly_explanation, draft_form_text, trend_summary
- `entity_type`
- `entity_id`
- `prompt_template_version`
- `requested_by_user_id` (FK)
- `requested_at`
- `status`
- `model_name`
- `input_context_hash`

#### Entity: `ai_assistance_outputs`
Stores AI-generated suggestions.

**Fields**
- `ai_output_id` (PK)
- `ai_request_id` (FK)
- `output_text`
- `output_structured_json` (nullable)
- `confidence_label` (nullable)
- `risk_flag`
- `requires_human_review`
- `created_at`

#### Entity: `ai_output_reviews`
Human review of AI outputs.

**Fields**
- `ai_output_review_id` (PK)
- `ai_output_id` (FK)
- `reviewed_by_user_id` (FK)
- `review_status`  
  accepted, rejected, modified, informational_only
- `review_comments`
- `reviewed_at`

This is critical because AI output should never silently become final record content.

## 5. Important Relationships

Here are the most important relationship chains.

### 5.1 Source to Operational Record
`source_systems`  
→ `source_objects`  
→ `ingestion_runs`  
→ `source_record_registry`  
→ downstream entities like `qc_results`, `process_metrics`, `form_field_values`

This gives lineage from any record back to the original source.

### 5.2 QC Event to Deviation to CAPA
`manufacturing_lots`  
→ `qc_samples`  
→ `qc_results`  
→ `deviation_impacted_results`  
→ `deviations`  
→ `capa_records`  
→ `capa_actions`

This supports classic QA traceability.

### 5.3 Workflow-Driven Form Completion
`workflow_definitions`  
→ `workflow_instances`  
→ `workflow_tasks`

and

`form_templates`  
→ `form_fields`  
→ `form_instances`  
→ `form_field_values`

A workflow can require a form to be completed and approved before moving forward.

### 5.4 Rule / Analytics to Action
`business_rules`  
→ `rule_execution_runs`  
→ `rule_results`  
→ `exceptions` or `workflow_instances`

and

`analysis_definitions`  
→ `analysis_runs`  
→ `analysis_results`  
→ `trend_signals`  
→ `approvals` / `workflow_instances`

### 5.5 Approval and Audit
`approvals`  
→ `electronic_signatures`

and everything material emits to:

`audit_events`

## 6. Recommended Database Structure by Schema

A practical relational implementation could use separate schemas:

### `iam`
- users
- roles
- user_roles
- permissions
- role_permissions
- departments

### `integration`
- source_systems
- source_objects
- ingestion_runs
- source_record_registry
- ingestion_errors

### `quality`
- products
- manufacturing_lots
- work_orders
- process_steps
- qc_samples
- qc_test_definitions
- test_definition_versions
- qc_results
- qc_result_annotations
- metric_definitions
- process_metrics

### `workflow`
- workflow_definitions
- workflow_steps
- workflow_instances
- workflow_tasks

### `forms`
- form_templates
- form_fields
- form_instances
- form_field_values
- form_attachments

### `events`
- deviations
- deviation_impacted_results
- investigations
- capa_records
- capa_actions

### `rules`
- business_rules
- rule_execution_runs
- rule_results
- validation_rules
- validation_results
- exceptions

### `analytics`
- analysis_definitions
- analysis_runs
- analysis_results
- trend_signals
- dashboard_snapshots

### `governance`
- approvals
- electronic_signatures
- audit_events
- entity_versions

### `reference`
- status_codes
- severity_levels
- root_cause_categories
- disposition_codes

### `ai`
- ai_assistance_requests
- ai_assistance_outputs
- ai_output_reviews

## 7. Example Data Flow Through the Model

### Scenario: Out-of-spec QC result creates a deviation draft

#### Step 1: Import
A QC measurement is imported:
- `ingestion_runs`
- `source_record_registry`
- `qc_results`

#### Step 2: Rule evaluation
Threshold rule executes:
- `rule_execution_runs`
- `rule_results`

#### Step 3: Exception created
Because the result is out of spec:
- `exceptions`

#### Step 4: Workflow started
Deviation draft workflow begins:
- `workflow_instances`
- `workflow_tasks`

#### Step 5: Form draft created
Deviation form created and autofilled:
- `form_instances`
- `form_field_values`

#### Step 6: Human review
User accepts some fields, edits others:
- `form_field_values.review_status`
- `audit_events`

#### Step 7: Deviation record finalized
- `deviations`
- `approvals`
- `electronic_signatures` if required

## 8. Data Model Controls for Compliance

To make this safe in a regulated environment, the model should enforce these controls:

### 8.1 No Overwriting of Original Source Values
Source values remain in:
- `source_record_registry.raw_payload_json`
- imported operational records with source linkage

Do not overwrite them with user-edited values.

### 8.2 Proposed vs Final Values
For autofill and AI:
- proposed values go into `proposed_value_*`
- accepted values go into `final_value_*`

### 8.3 Versioned Rules and Templates
Never update business logic in place without versioning:
- `workflow_definitions.version_number`
- `form_templates.version_number`
- `business_rules.version_number`

### 8.4 Immutable Audit Trail
Every create/update/review/approval should emit `audit_events`.

### 8.5 Signature Support
Where required, approvals should be linked to `electronic_signatures`.

## 9. Suggested Physical Design Notes

### Primary database
Use **PostgreSQL** for the operational store.

Why:
- strong relational integrity
- JSON support for flexible payloads
- excellent audit/event compatibility
- mature ecosystem

### Analytics layer
Use one of:
- PostgreSQL read replica/materialized views for smaller environments
- Snowflake / SQL Server / Fabric warehouse for larger analytics volumes

### Search / history
Optional:
- Elasticsearch / OpenSearch for fast document and audit search
- object storage for attachments and report archives

## 10. Suggested Key Indexes

Examples of useful indexes:

### `qc_results`
- index on `(test_definition_id, observed_at)`
- index on `(lot_id)` via join path or denormalized lookup
- index on `(result_status, observed_at)`

### `deviations`
- unique index on `deviation_number`
- index on `(status, severity, detected_at)`

### `workflow_tasks`
- index on `(assigned_to_user_id, task_status, due_at)`

### `form_instances`
- index on `(form_template_id, status, created_at)`

### `audit_events`
- index on `(entity_type, entity_id, event_timestamp)`
- index on `(user_id, event_timestamp)`

### `exceptions`
- index on `(status, severity, detected_at)`

### `analysis_results`
- index on `(analysis_definition_id, result_period_start, result_period_end)`

## 11. Recommended Minimal MVP Data Model

For MVP, you do not need every table above. The minimum solid foundation is:

### Identity
- users
- roles
- user_roles

### Integration
- source_systems
- source_objects
- ingestion_runs
- source_record_registry
- ingestion_errors

### Quality
- products
- manufacturing_lots
- process_steps
- qc_samples
- qc_test_definitions
- qc_results

### Forms
- form_templates
- form_fields
- form_instances
- form_field_values

### Workflow
- workflow_definitions
- workflow_instances
- workflow_tasks

### Events
- deviations

### Rules / Exceptions
- business_rules
- rule_results
- exceptions

### Governance
- approvals
- audit_events

### AI
- ai_assistance_requests
- ai_assistance_outputs
- ai_output_reviews

That is enough to support:
- import QC data
- detect threshold exceptions
- draft deviation forms
- route review tasks
- track approvals
- preserve audit history

## 12. Example ERD Summary in Words

At the center of the model are four operational anchors:

### Anchor 1: `qc_results`
Represents quality evidence.

### Anchor 2: `form_instances`
Represents structured documentation.

### Anchor 3: `workflow_instances`
Represents operational process execution.

### Anchor 4: `deviations` / `capa_records`
Represents quality events and actions.

These are connected through:
- rules
- approvals
- audit
- source lineage
- user ownership

## 13. Assumptions I Made

1. Your QA process includes deviations and CAPA-like follow-up workflows.
2. Some forms are standardized and should be version-controlled.
3. QC data comes from at least one structured database source.
4. You need to keep Excel initially, not eliminate it on day one.
5. AI assistance is optional and must never bypass human review.
6. Traceability and reviewability matter more than maximum automation speed.

## 14. Recommendation

For implementation, I would recommend these next design artifacts:

1. **ERD diagram**
2. **PostgreSQL schema DDL**
3. **API contract for core entities**
4. **workflow state machine definitions**
5. **form autofill mapping spec**
6. **audit trail design spec**
7. **validation plan / CSV for IQ/OQ/PQ traceability**

The best next step is to convert this logical model into a **physical schema** with:
- exact SQL table definitions
- column data types
- foreign keys
- enums
- index strategy
- partitioning guidance for audit and analytics tables

