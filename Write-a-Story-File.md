[JBehave](https://jbehave.org/reference/stable/story-syntax.html) has provided some documentation describing the syntax of the story files.

Sadly the documentation provided by the JBehave is horribly limited and creates more confusion than clarity (at least for me). More documentation shall be added showing how to use them with OUR. Considering it is built on top of JBehave itself, it shall support all the features provided by JBehave for Story files.

### Heading (Optional)
Add a heading to the story file. It could be the story name itself or a one liner which describes the story best.

### Narrative (Optional)
Provide some more context as to what would be tested via this story file.

### Scenario Name (Mandatory)
The scenario name is mandatory and describes which scenario is going to be tested and what actions shall be taken in the scenario. Make sure that the scenario names are unique or if they cannot be kept unique globally (across all the stories), they should be kept unique among the test stories which shall be run together.

### Meta (Optional)
Meta can be added to the scenarios and can be considered as tags to the scenarios. The tags may be further passed to the `OurConfiguration`, which shall run only the scenarios which are marked with the meta tags being passed to the `OurConfiguration`. If nothing is passed, all scenarios shall be picked.

### Steps or Actions (Mandatory)
The steps in JBehave are started with `Given`, `Then`, `When` and `And`. They are mostly self-explanatory but let us dig bit into it.
