At first, there will only be video information with multiple choice questions with textual questions, answers, and feedback. Later stages will add more formats.

## Contributor Screens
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

## Contributor Models

_Versioning_

### Proposal
- id
- created
- modified
- object_id
- object_type
- subject (title, name)
- body (description)
- type (create, update, delete)
- fields (changes, updates)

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
- ordinal (order)
- -
- Internationalization?
- Subobjective?

### Information
- id
- created
- modified
- format
- learning_objective_id
- categories (worked example, application, motivational, compare and contrast...)
- Internationalization?

#### Information: Video Format
- id
- created
- modified
- duration
- url
- - 
- Question interjection?

### Practice
- id
- created
- modified
- learning_objective_id

### Practice: Question
- id
- created
- modified

### Practice: Question: Textual
- id
- created
- modified
- question

### Practice: Answer
- id
- created
- modified

### Practice: Answer: Multiple Choice
- id
- created
- modified

### Practice: Feedback
- id
- created
- modified

### Practice: Feedback: Textual
- id
- created
- modified

### Practice Set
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
- Threads?
- Related Object?

## Contributor Screen Requirements

Create Component
- Five to eight minutes of information, 30-60 minutes of practice to bronze

Create Edit Learning Objectives 
- Three to five learning objectives
- Allow subjectives
- Reordering

## Contributor Wireframes