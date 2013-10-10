At first, there will only be video information with multiple choice questions. Later stages will add more formats.

## Contrib Screens
- Section Selector
- Contributor Home
- Contributor Search (Modules, Components, Information...)
- Object Overviews
    - Children, Parents
    - History
    - List Proposals
    - Discussions
- Proposal
    - Create
    - Amend
    - Agree, Consent, Discuss, Dissent...

## Contrib Models

_Versioning_

### Proposal
- id
- created
- modified
- object_id
- object_type
- subject (title, name)
- body (description)

### Component
- id
- created
- modified
- name (title, topic, subject)
- prerequisite_ids (array)

### Integration
- id
- created
- modified
- name (title, topic, subject)
- prerequisite_ids (array)

### Module
- id
- created
- modified
- name (title, topic, subject)

### Learning Objective
- id
- created
- modified
- parent_id
- parent_type
- body (copy, text)

- Internationalization?

### Information
- id
- created
- modified

### Practice

#### Practice: Question
- id
- created
- modified

#### Practice: Answer
- id
- created
- modified

#### Practice: Feedback
- id
- created
- modified

#### Practice: Practice Set
- id
- created
- modified

### Application
- id
- created
- modified

### Discussion
- id
- created
- modified