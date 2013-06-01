## descovrir
_Learner-generated algorithmic adaptive learning._

- Based on learning psychology and neuroscience research.
- Synthesis of human and machine learning.
- Learner-generated modules and assessments.
- Open-source.
- [Site], [Blog], [Facebook], [Twitter], [Google+]

[Site]: http://descovrir.org
[Blog]: http://descovrirorg.wordpress.com/
[Facebook]: http://facebook.com/descovrir
[Twitter]: http://twitter.com/descovrirorg
[Google+]: https://plus.google.com/u/102422704401628739470/102422704401628739470

All contents are licensed under [AGPLv3](https://raw.github.com/heiskr/descovrir/master/license.txt).

Currently in research and planning stage; all contents will change dramatically. Feel free to report issues and make suggestions in the issues tab!

## Overview

### What descovrir is

- Open-source and freely available.
- Learner-generated modules and assessments.
- Community-driven and generated.
- Adaptive to the learner.
- Flexibly stored.
- Data-driven.
- Based on learning science and neuroscience research.
- Discussion oriented.

### What descovrir is not
- A learning management system.
- A courseware system.
- A flashcard system.
- A wiki.
- Designed for schools or corporate use.
- Designed rigorously by subject experts.
- Assessment-oriented.
- Limited to specific subjects.
- Designed to exist in isolation.

### Guiding principles

- Learning should be accessible to everyone at every level.
- Open-source and user-generated content is the only way to scale.
- Science and data should guide our decisions; behaviors are more important than opinions.
- Analytics should be open to everyone.
- The community can make better decisions than individuals.
- That said, not all views are equal. Someone has to make a decision.
- Small and connected is better than big and monolithic.
- Minimalism and iteration are key to success.
- Managing memory is vital to successful learning.
- Technological design should account for the whole person, not just performance.
- There is more to learning than information presentation and assessment.
- The best learners are in control of their learning.
- That said, humans are only effective at doing one thing at a time.
- There's some truth in everything.

### Who will use it?

- **Learners**
    - Pick a subject
    - Receive diagnostic assessment
    - Build prerequisite skills
    - Get information and practice 
    - System adapts to time, effort, prior knowledge
    - Receive feedback, integrate, assess, evaluate, plan, apply, analyze, and reflect
    - Participate in peer review of qualitative skills
    - Track progress
    - Find similar topics
    - Ask questions and get answers
    - Discuss subject with other learners and mentors
    - Teach to learn
    - Get certification
    - Review as needed to retain
- **Contributors**
    - Share topic knowledge
    - Upload in multiple formats
    - Provide practice
    - Edit, verify, and collaborate content
    - Describe relationships to other topics
    - Integrate with other courses/courseware
- **Mentors**
    - Assist learners in gaining knowledge
    - Learn and review by means of teaching
- **Moderators**
    - Ensure content and assessment quality remains high
    - Edit, verify, and collaborate content
    - Keep community balanced and progressing
- **Developers**
    - Build skill-specific functions
    - Add capabilities to empower instruction, practice, application, and organization

## An overview of relevant learning science research

- Memory and cognitive load
- Transfer
- Practice
- Deliberation
- Scaffolding
- Memory aids
- Attention
- Diagnostic assessment
- Prior knowledge, linking knowledge
- Learner motivation
- Relevance
- Development of expertise
- Integration and application
- Social learning
- Peer feedback
- Metacognitive skills
- Strategizing
- Analysis and reflection
- Mapping and organization, mental models
- Prediction
- Temporal management and pacing
- Compare and contrast
- Error management
- Feedback
- Articulation and clarity
- Expectations
- Learning objectives
- Learner control and discovery
- Diversity and inclusion
- Teaching to learn
- Contextualization
- Adaptive expertise
- Instructional methods
- Instructional architectures
- Near-transfer
- Managing expert overloading
- Spatialized learning
- Distractions
- Problem-solution modeling
- Evidence and learning statistics (analytics)
- *Bloom's Taxonomy*
    - Understand
    - Remember
    - Analyze
    - Evaluate
    - Apply
    - Create

## How we will structure data


### Components
- A small learning lesson, may contain about 10-15 minutes of information and 30-60 minutes of practice
- **Information**
    - Formatting: Text, Audio, Video, Interactive
    - Multiple per component: languages, formats, approaches
    - Motivations: ethos, logos, pathos
    - Worked examples
    - Application examples
- **Practice**
    - Formats:
        - Multiple choice
        - Fill in (pattern, short, long)
        - Peer review
        - Concept map
- **Application**
    - Proposal
    - Analysis
    - Action
        - Individual, collaborative, team
    - Evaluation
    - Review
    - Reflection
- **Relationships**
    - Prerequisite (pre/post)
    - Corequisite

### Integrations
- Defined as a relationship between
    - Two components
    - A component and an integration
    - Two integrations
- Contains information, practice, and application

### Metamodules
- Defined by a set of components, integrations, applications, and other metamodules
- Describes larger sets of goals and objectives, such as American Sign Language or Japanese Art History
- May contain application units

* * *

*Side note - Six diverse sample subjects for planning examples*
- Japanese Art History
- American Sign Language
- Online Broadcast Journalism
- Physical Therapy
- Classical Guitar
- Statistics

## How users will achieve their goals


## What technology we will use

- Infrastructure
    - Server: Chef/Vagrant (easy to build local dev, consistency, scalability)
    - Python: Num+SciPy, Scikit Learn, NLPT, PyBrain, Web App Frameworks...
    - Database (MongoDB?)
    - Memory (Redis?)
    - ORM
    - Routing & Controllers (Concurrent?)
    - Interface (Formatting)
    - Views (Unique for each UI?)
- Responsive, as little styling as possible
- Split into several sections:
    - Core (API)
        - API core build first, separate from UIs
        - Database, Analysis
    - Contribute UI
        - Interface for uploading content, practice, and designing application
        - Developing content relationships
        - Content feedback and peer review
    - Learn UI
        - Primary learner interface
        - Learner data and progress
        - Most adaptive UI, language, technology, location...
    - Analyze UI
        - Open anonymous statistics
        - Large-to-small picture
        - Useful for data scientists and educational scientists
        - Allows some querying
    - Moderate UI
        - Additional interface for moderating discussion, content, conflicts
        - Promote conflict resolution strategies
        - Use democracy
    - Mentor UI
        - Interface for learning by teaching
        - Answer learner questions on given topic
        - Suggest content changes by learner issues
- Subdomains for each section
- Keep technology consistent yet separate; one style sheet, one template language etc.
- Only the Core runs on a web-server, rest are just CDN

## A plan for development



***

## Licensing

    descovrir, learner-generated algorithmic adaptive learning.
    Copyright (C) 2013  Kevin Heis and associates

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU Affero General Public License as
    published by the Free Software Foundation, either version 3 of the
    License, or (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU Affero General Public License for more details.

    You should have received a copy of the GNU Affero General Public License
    along with this program.  If not, see <http://www.gnu.org/licenses/>.