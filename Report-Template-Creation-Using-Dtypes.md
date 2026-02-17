Using Lx-Data-Types to generate a new medical report is straightforward.
# Report Template YAML Constraints

This document defines the concrete YAML contract for report-template data in `lx_dtypes`.

It is based on:
- parser behavior in `lx_dtypes/utils/parser.py`
- report-template models in `lx_dtypes/models/knowledge_base/report_template/`
- export logic in `lx_dtypes/models/interface/KnowledgeBase.py`

## 1) File-Level Constraints

Each YAML file must satisfy all of these:

- File extension is `.yaml` or `.yml`.
- File content is a top-level list.
- Each list item is a mapping/object.
- Each item contains a `model` key.
- `model` must map to a known KB model name.

Alias:
- `model: finding_validator` is accepted and mapped to `findings_validator`.

Common fields:
- Every item must have `name` (inherited from `KnowledgebaseBaseModel`).
- `name_de`, `name_en`, `description` are optional; they default/fallback.

## 2) Supported Report-Template Model Entries

The report-template infrastructure uses these model entries:

- `report_finding`
- `report_template_section`
- `findings_validator` (or alias `finding_validator`)
- `examination_validator`
- `report_template`

## 3) Field Constraints Per Model

### 3.1 `report_finding`

Required:
- `name: str`
- `finding: str`

Optional:
- `required: bool` (default `false`)
- `multiple_allowed: bool` (default `false`)
- `classifications: list` (default `[]`)

`classifications` item shape:
- `classification: str` (required)
- `required: bool` (default `false`)

### 3.2 `report_template_section`

Required:
- `name: str`

Optional:
- `position: int` (default `0`)
- `types: list[str]` (default `[]`)
- `findings: list` (default `[]`)

`findings` accepts mixed item types:
- `str`: interpreted as either
  - reference to a `report_finding` by `name`, or
  - plain finding name fallback if no `report_finding` exists
- object with inline requirement:
  - `finding: str` (required)
  - `required: bool` (default `false`)
  - `multiple_allowed: bool` (default `false`)
  - `classifications: list` (default `[]`, same item shape as above)

### 3.3 `findings_validator`

Required:
- `name: str`

Optional:
- `query: dict[str, Any]` (default `{}`)
- `finding: str` (default internal `"unknown"`, recommend setting explicitly)
- `operator: str` (default `"exists"`)

Notes:
- `query` is schema-light (`dict[str, Any]`), so nested validator logic is not hard-validated here.

### 3.4 `examination_validator`

Required:
- `name: str`

Optional:
- `finding_validators: str | list[str]` (default `[]`)
- `examination_validators: str | list[str]` (default `[]`)

Coercion:
- Single string is accepted and converted to list.
- Comma-separated string is also accepted and split into list.

### 3.5 `report_template`

Required:
- `name: str`
- `examination: str`

Optional:
- `report_sections: str | list[str]` (default `[]`)
- `validators: object` (default empty validator lists)

`validators` shape:
- `examination_validators: list[str]` (default `[]`)
- `findings_validators: list[str]` (default `[]`)

Coercion:
- `report_sections` accepts string/list and is normalized to list.

## 4) Reference Constraints

These references are used during export and should be consistent:

- `report_template.report_sections` should reference existing `report_template_section.name`.
- `report_template.validators.examination_validators` should reference existing `examination_validator.name`.
- `report_template.validators.findings_validators` should reference existing `findings_validator.name`.
- `report_template_section.findings` string entries may reference:
  - `report_finding.name`, or
  - raw finding names.

## 5) Runtime Resolution Behavior (Important)

During `KnowledgeBase.export_report_template(name)`:

- Section names are looked up directly in `self.report_template_section[section_name]`.
  - Missing section names raise `KeyError`.
- Finding references in section:
  - If string matches `report_finding`, it is expanded.
  - Else it is emitted as `{ "finding": "<string>", required: false, multiple_allowed: false, classifications: [] }`.
- Validator names:
  - If found in validator dictionaries, they are expanded to objects.
  - If not found, original string is kept in output.

So:
- Missing section references are hard failures.
- Missing validator references are soft (pass-through strings).

## 6) Minimal Valid Example

```yaml
- model: report_finding
  name: rf_polyp
  finding: esophagus_polyp
  required: false
  multiple_allowed: true
  classifications:
    - classification: lesion_size
      required: true

- model: report_template_section
  name: baseline
  position: 0
  findings:
    - rf_polyp
    - finding: esophagus_polyp
      required: false
      multiple_allowed: true
      classifications: []

- model: findings_validator
  name: polyp_has_lst_if_large
  finding: esophagus_polyp
  operator: exists
  query:
    finding: esophagus_polyp
    operator: exists

- model: examination_validator
  name: baseline_present
  finding_validators:
    - polyp_has_lst_if_large
  examination_validators: []

- model: report_template
  name: star_upper_gi_main
  examination: star_upper_gi_endoscopy
  report_sections:
    - baseline
  validators:
    examination_validators:
      - baseline_present
    findings_validators:
      - polyp_has_lst_if_large
```

## 7) Recommended Authoring Rules

- Use ASCII for `name` and reference keys.
- Always set `finding` and `operator` on `findings_validator` explicitly.
- Prefer explicit list form over comma-separated strings for readability.
- Keep section/validator references resolvable to avoid export surprises.

## 1. Import or define a new Report Template

Using a new report template means adding the report template to the

# Report Template YAML Constraints

This next part defines the concrete YAML contract for report-template data in `lx_dtypes`.

It is based on:
- parser behavior in `lx_dtypes/utils/parser.py`
- report-template models in `lx_dtypes/models/knowledge_base/report_template/`
- export logic in `lx_dtypes/models/interface/KnowledgeBase.py`

## 1) File-Level Constraints

Each YAML file must satisfy all of these:

- File extension is `.yaml` or `.yml`.
- File content is a top-level list.
- Each list item is a mapping/object.
- Each item contains a `model` key.
- `model` must map to a known KB model name.

Alias:
- `model: finding_validator` is accepted and mapped to `findings_validator`.

Common fields:
- Every item must have `name` (inherited from `KnowledgebaseBaseModel`).
- `name_de`, `name_en`, `description` are optional; they default/fallback.

## 2) Supported Report-Template Model Entries

The report-template infrastructure uses these model entries:

- `report_finding`
- `report_template_section`
- `findings_validator` (or alias `finding_validator`)
- `examination_validator`
- `report_template`

## 3) Field Constraints Per Model

### 3.1 `report_finding`

Required:
- `name: str`
- `finding: str`

Optional:
- `required: bool` (default `false`)
- `multiple_allowed: bool` (default `false`)
- `classifications: list` (default `[]`)

`classifications` item shape:
- `classification: str` (required)
- `required: bool` (default `false`)

### 3.2 `report_template_section`

Required:
- `name: str`

Optional:
- `position: int` (default `0`)
- `types: list[str]` (default `[]`)
- `findings: list` (default `[]`)

`findings` accepts mixed item types:
- `str`: interpreted as either
  - reference to a `report_finding` by `name`, or
  - plain finding name fallback if no `report_finding` exists
- object with inline requirement:
  - `finding: str` (required)
  - `required: bool` (default `false`)
  - `multiple_allowed: bool` (default `false`)
  - `classifications: list` (default `[]`, same item shape as above)

### 3.3 `findings_validator`

Required:
- `name: str`

Optional:
- `query: dict[str, Any]` (default `{}`)
- `finding: str` (default internal `"unknown"`, recommend setting explicitly)
- `operator: str` (default `"exists"`)

Notes:
- `query` is schema-light (`dict[str, Any]`), so nested validator logic is not hard-validated here.

### 3.4 `examination_validator`

Required:
- `name: str`

Optional:
- `finding_validators: str | list[str]` (default `[]`)
- `examination_validators: str | list[str]` (default `[]`)

Coercion:
- Single string is accepted and converted to list.
- Comma-separated string is also accepted and split into list.

### 3.5 `report_template`

Required:
- `name: str`
- `examination: str`

Optional:
- `report_sections: str | list[str]` (default `[]`)
- `validators: object` (default empty validator lists)

`validators` shape:
- `examination_validators: list[str]` (default `[]`)
- `findings_validators: list[str]` (default `[]`)

Coercion:
- `report_sections` accepts string/list and is normalized to list.

## 4) Reference Constraints

These references are used during export and should be consistent:

- `report_template.report_sections` should reference existing `report_template_section.name`.
- `report_template.validators.examination_validators` should reference existing `examination_validator.name`.
- `report_template.validators.findings_validators` should reference existing `findings_validator.name`.
- `report_template_section.findings` string entries may reference:
  - `report_finding.name`, or
  - raw finding names.

## 5) Runtime Resolution Behavior (Important)

During `KnowledgeBase.export_report_template(name)`:

- Section names are looked up directly in `self.report_template_section[section_name]`.
  - Missing section names raise `KeyError`.
- Finding references in section:
  - If string matches `report_finding`, it is expanded.
  - Else it is emitted as `{ "finding": "<string>", required: false, multiple_allowed: false, classifications: [] }`.
- Validator names:
  - If found in validator dictionaries, they are expanded to objects.
  - If not found, original string is kept in output.

So:
- Missing section references are hard failures.
- Missing validator references are soft (pass-through strings).

## 6) Minimal Valid Example

```yaml
- model: report_finding
  name: rf_polyp
  finding: esophagus_polyp
  required: false
  multiple_allowed: true
  classifications:
    - classification: lesion_size
      required: true

- model: report_template_section
  name: baseline
  position: 0
  findings:
    - rf_polyp
    - finding: esophagus_polyp
      required: false
      multiple_allowed: true
      classifications: []

- model: findings_validator
  name: polyp_has_lst_if_large
  finding: esophagus_polyp
  operator: exists
  query:
    finding: esophagus_polyp
    operator: exists

- model: examination_validator
  name: baseline_present
  finding_validators:
    - polyp_has_lst_if_large
  examination_validators: []

- model: report_template
  name: star_upper_gi_main
  examination: star_upper_gi_endoscopy
  report_sections:
    - baseline
  validators:
    examination_validators:
      - baseline_present
    findings_validators:
      - polyp_has_lst_if_large
```

## 7) Recommended Authoring Rules

- Use ASCII for `name` and reference keys.
- Always set `finding` and `operator` on `findings_validator` explicitly.
- Prefer explicit list form over comma-separated strings for readability.
- Keep section/validator references resolvable to avoid export surprises.
