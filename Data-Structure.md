This document covers the overall architecture of Sagefy's data structure. This data structure allows Sagefy to be both open-content as well as highly adaptive and flexible while maintaining practicality.

![Data Structure Example: Statistics](https://docs.google.com/drawings/d/1idC1i8udNsD5C1yj1K7qKp6cwSkyhwjLXzG-xsXG6gE/pub?w=735&amp;h=280)

There are three types of entities in Sagefy: cards, units, and sets.

**Card**. A card is a single learning activity. Examples include a short video, a multiple choice question, or a single math problem. For more card kinds, see [[Data Structure: Card Kinds]]. Cards are the smallest entity in the Sagefy data structure system. A card always belongs to a single unit.

**Unit**. A unit is a single learning goal. A unit is similar to an hour long daily lesson, though probably smaller in scope. An example would be, "describe the differences between mean, median, and mode." A unit is the medium size entity in the Sagefy data structure system. A single unit has many cards. A unit belongs to many sets.

**Set**. A set is a collection of units and other sets. Sets are like classes or courses, and vary greatly in scale. Examples could be, "learn central tendency", "descriptive statistics", or "introduction to statistics". A set is the large size in the Sagefy system. A set contains many units and other sets.

Also see [[Data Structure: Requirements and Guidelines]].