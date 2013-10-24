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
- _Versioning_
- _Internationalization and Translation_
- _Notifications_
- _Flagging_
- _Discussion_
- _No prereq cycles_
- _Split and merge_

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
- -
- votes (agree, consent, discuss, disagree...)
- amendments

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
- left_type
- left_id
- right_type
- right_id
- -
- no learning objectives

### Module
- id
- created
- modified
- name (title, topic, subject)
- body (description)
- component_ids (array)
- submodule_ids (array)
- -
- and/or logic?
- learner reviews
- duration est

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
- -
- number of attempts allowed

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
- answers
- correct_answer
- radio v checkbox

### Practice: Feedback
- id
- created
- modified

### Practice: Feedback: Multiple Choice: Textual
- id
- created
- modified

### Practice Set
- id
- created
- modified
- practice_ids (array)

### Application
- id
- created
- modified
- parent_type (component, integration, module)
- parent_id
- -
- proposal (information formats), assess (practice formats), evaluate (practice formats), plan (practice formats), act (practice formats), evaluate (practice formats), review (practice formats), reflect (practice formats)
- rubrics
- est duration
- learner reviews
- tech requirements

### Discussion
- id
- created
- modified
- Threads?
- Related Object?

## Contributor Screen Requirements

### Section Selector
- Logo
- Links to sections: Learn, Contribute...
- Menu

### Contributor Home

### Contributor Search (Modules, Components, Information...)

### Object Overviews
- Children, Parents
- History
- List Proposals
- Discussions
- - 
- Create Component
    - Five to eight minutes of information, 30-60 minutes of practice to bronze
- Create/Edit Learning Objectives 
    - Three to five learning objectives
    - Allow subjectives
    - Reordering


### View Proposal
- Agree, Consent, Discuss, Dissent...

### Create Proposal

### Amend Proposal

## Contributor Wireframes