# Enhancement Two: Algorithms and Data Structures

## Narrative

The artifact I selected for this enhancement is the same weight-tracking Android application I used for my first enhancement, which I originally developed in CS 360: Mobile Architecture and Programming. The application allows users to record their weight, set a goal weight, and view their previous entries. I chose to continue improving this application because it provided an opportunity to demonstrate the skills I have learned throughout my time in the Computer Science program at SNHU. This enhancement focuses on using algorithms and data structures to analyze the information users have recorded.

In this enhancement, I created a separate class, WeightAnalysis, to handle calculations without adding significant code to the main dashboard. ArrayList collections were used to organize weight entries and their corresponding dates, allowing the application to process the information with different algorithms. One of the primary improvements was implementing linear regression to analyze weight trends and estimate how many days it might take a user to reach their weight goal. Calculations for average daily weight changes, the longest streak of consecutive days with recorded weights, and progress milestones based on the percentage of a goal completed were added. These improvements give users more useful information about their progress while encouraging them to continue recording their weight and working toward their goals.

These enhancements demonstrate progress toward course outcome 3, which focuses on designing and evaluating computing solutions using algorithmic principles and computer science practices. Implementing linear regression and other calculations allowed me to apply algorithms to a practical problem while considering how to organize and process the data efficiently. Moving these calculations into a separate class also improved the application's organization and maintainability. I believe this enhancement met my planned course outcome, and I do not currently have any changes to my original outcome-coverage plan.

Working on this enhancement gave me a better understanding of how algorithms can turn data into useful information. The biggest challenge with this enhancement was ensuring the calculations handled different situations correctly. For example, the prediction algorithm needed to recognize when a user was moving away from their goal or had already reached it. It also had to account for situations where there were not enough weight entries to perform calculations. Testing multiple combinations of weights, dates, and goals helped identify issues and improve the logic.

## Artifact

[Download Original Artifact](WeightTrackingApp_Original.zip)

[Download Enhancement Two](WeightTrackingApp_EnhancementTwo.zip)

---

[Return to ePortfolio](./)
