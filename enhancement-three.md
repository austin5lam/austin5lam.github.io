# Enhancement Three: Databases

## Narrative

The selected artifact is the same one I have used in my other enhancements, a weight-tracking application originally developed in CS 360: Mobile Architecture and Programming. The application is built with Java in Android Studio and allows users to create an account, log their daily weight, and set a goal weight. The original application used SQLite to store user accounts, weight entries, and goal weights. The database in the original version provided the basic functionality needed, but there were several areas where its structure, security, and functionality could be improved.

This artifact was selected because it provided an opportunity to expand my understanding of database management beyond basic operations such as inserting, retrieving, updating, and deleting records. The database was improved by establishing relationships between the tables using foreign keys and ensuring that weight entries and goals were associated with individual user accounts. Password hashing and salting were implemented to prevent passwords from being stored as plain text. Database indexes were added to improve query efficiency, and the database upgrade process was modified to preserve existing data when adding the indexes. The data filtering functionality was moved into the database, and a report feature was implemented that allows users to export and share their weight history as a CSV file for a selected date range.

The planned objectives met with this enhancement were course outcomes one and five. Outcome one was addressed by allowing users to generate and share customized reports with others, such as personal trainers or healthcare professionals, to support informed decision-making. Outcome five was addressed by identifying and improving security vulnerabilities in the original application, including how passwords were stored and how user data was accessed. These enhancements also reinforced outcome four by demonstrating additional database development practices. After all three enhancements, all course outcomes have now been addressed, and I don’t have any additional changes to my outcome-coverage plans.

With this enhancement, I gained a better understanding of relational databases, database security, and data integrity. Some challenges I faced included adapting existing code to the updated database structure and implementing secure file sharing. Testing multiple accounts helped verify that user data remained separate.

## Artifact

[Download Original Artifact](WeightTrackingApp_Original.zip)

[Download Enhancement Three](WeightTrackingApp_EnhancementThree.zip)

---

[Return to ePortfolio](./)
