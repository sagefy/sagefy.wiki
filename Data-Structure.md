This document covers the overall architecture of Sagefy's data structure. This data structure allows Sagefy to be both open-content as well as highly adaptive and flexible while maintaining practicality.

![Data Structure Example: Statistics](https://docs.google.com/drawings/d/1idC1i8udNsD5C1yj1K7qKp6cwSkyhwjLXzG-xsXG6gE/pub?w=735&amp;h=280)

Summary
-------

**Card**. A card is a single learning activity. Examples include a short video, a multiple choice question, or a single math problem. For more card kinds, see [[Data Structure: Card Kinds]]. Cards are the smallest entity in the Sagefy data structure system. A card always belongs to a single unit.

**Unit**. A unit is a single learning goal. A unit is similar to an hour long daily lesson, though probably smaller in scope. An example would be, "describe the differences between mean, median, and mode." A unit is the medium size entity in the Sagefy data structure system. A single unit has many cards. A unit belongs to many sets.

**Set**. A set is a collection of units and other sets. Sets are like classes or courses, and vary greatly in scale. Examples could be, "learn central tendency", "descriptive statistics", or "introduction to statistics". A set is the large size in the Sagefy system. A set contains many units and other sets.

Requirements
------------

- All entities must have a name.

### Cards

- Cards are language specific.
- A card must belong to a single unit.
- A card must belong to a single unit of the same language.
- A card can have requires (prerequisites). Requires cannot form a cycle.

### Unit

- A unit must have a written goal.
- A unit must be a single learning objective than cannot be easily divided.
- A unit must have at least 2 cards to be active.
- A unit can have requires (prerequisites). Requires cannot form a cycle.

### Set

- A set must contain at least one unit or set.
- Sets may only contain units and sets of the same language.
- Sets, unlike cards and units, cannot have requires.

Guidelines
----------

### Cards

- Cards should be shorter than 3 minutes, but may vary in length.
- Based on kind, cards can vary greatly in the fields they contain.

### Unit

- A unit may also represent an **integration** of other units.
- Some unit tags may include [Bloom's Taxonomy](https://en.wikipedia.org/wiki/Bloom's_taxonomy).
- Most sets should be described as either a collection of units or a collection of sets.