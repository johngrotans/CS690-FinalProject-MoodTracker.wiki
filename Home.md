## Assigned Scenario: A Day in the Life of Ethan
**Morning:**
Ethan wakes up feeling groggy and unmotivated. He wonders if he’s just tired or if this has been happening more often. “I wish I had a way to track how I feel over time,” he thinks, sipping his coffee.  
**Late Morning:**
During a work meeting, Ethan realizes he’s been feeling more stressed than usual. “Have I been under too much pressure lately, or is this just a bad day?” he asks himself. He wishes he had a way to see patterns in his emotions.  
**Lunch:**
Over lunch, Ethan’s friend mentions that they’ve been journaling their mood daily. “It helps me recognize triggers and see what makes me happy,” they explain. Ethan thinks it sounds useful but doesn’t want to spend time writing long journal entries.  
**Afternoon:**
Later, Ethan gets a notification about an upcoming therapy session. He realizes he hasn’t thought about what he wants to discuss. “If I had notes on how I’ve been feeling, this would be easier,” he sighs.  
**Evening:**
As Ethan reflects on his day, he realizes he wants to be more aware of his mental well-being. “If I had a simple way to log my mood, track patterns, and jot down thoughts, I’d understand myself better,” he resolves.

## Business Requirement (BR)
* BR1: Create a console-based program that allows a user to record daily moods, track patterns over time, and add short notes to better understand moods and be aware of mental well-being.

## Use Cases (UC) & Functional Requirements (FR)
* UC1: Log daily mood.
  * [FR1: User can select a mood from a list such as happy, sad, tired, awake, stressed, calm.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/1)
  * [FR2: The software stores and saves the selected mood along with the date.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/2)
* UC2: Analyze mood trends and patterns.
  * [FR3: The software displays the total count of each mood that was selected.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/3)
  * [FR4: The software displays the most frequently selected mood.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/4)
* UC3: Add notes to mood entries.
  * [FR5: User can enter a short note after selecting a mood.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/5)
  * [FR6: The software stores and saves the note linked to the mood.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/6)
* UC4: Review mood and note history.
  * [FR7: List all past moods with their dates in order.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/7)
  * [FR8: Display the notes associated with the mood entries.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/8)
* UC5: Manage mood and note entries.
  * [FR9: User can edit a previously selected mood and note.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/9)
  * [FR10: User can delete a previously selected mood and note.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/10)

## Non-functional requirements (NFR)
* [NFR1: Robustness. The software should continue to function property when met with invalid inputs.](https://github.com/johngrotans/CS690-FinalProject-MoodTracker/issues/11)

## Constraints
* The UI will be console-based.
* You have to use dotnet latest version (10 currently).

## Prototype
<img width="975" height="628" alt="image" src="https://github.com/user-attachments/assets/8f1120bd-22af-40ef-80f9-1c39ef6c2a17" />
* Made in Excalidraw

## Prioritization of the use cases, functional/non-functional requirements

| Case | Description | Priority | Reasoning |
|-----------|-------------|----------|-----------|
| UC1 | Log daily mood. | High | Main business requirement needed for the software to track moods. |
| FR1 | User can select a mood from list such as happy, sad, tired, awake, stressed, calm. | High | Core functionality of the software. |
| FR2 | The software stores and saves the selected mood along with the date. | High | Recording this data is necessary for the requirements to work. |
| UC2 | Analyze mood trends and patterns. | Medium | One of the business requirements to identify trends. |
| FR3 | The software displays the total count of each mood that was selected. | Medium | Part of the requirement to see mood patterns. |
| FR4 | The software displays the most frequently selected mood. | Low | Another data point that could help with recognizing trends. |
| UC3 | Add notes to mood entries. | Medium | Another business requirement that expands on the mood selected.
| FR5 | User can enter a short note after selecting a mood. | Medium | Adds additional insight to the selected mood. |
| FR6 | The software stores and saves the note linked to the mood. | Medium | Needed to be able to recall the entered notes. |
| UC4 | Review mood and note history. | Medium | This helps quickly notice patterns without having to manually review entries. |
| FR7 | List all past moods with their dates in order. | Medium | See mood history in an organized list. |
| FR8 | Display the notes associated with the mood entries. | Low | Further dive into detailed history to see trends. |
| UC5 | Manage mood and note entries. | Low | Not required for the program to function, but supports correcting mistakes. |
| FR9 | User can edit a previously selected mood and note. | Low | Supports undoing mistakes for data accuracy, but not required for basic functionality. |
| FR10 | User can delete a previously selected mood and note. | Low | Supports undoing mistakes for data accuracy, but not required for basic functionality. |
| NFR1 | Robustness. The software should continue to function property when met with invalid inputs. | High | Ensures program is usable without getting stuck. |

## Domain model class diagram
<img width="1467" height="825" alt="image" src="https://github.com/user-attachments/assets/e04cad16-0416-43e4-9b71-ebf456907e4b" />
* Made in Visual Paradigm Online

## Activity diagrams 
<img width="1972" height="777" alt="image" src="https://github.com/user-attachments/assets/9d77a8f6-58f5-4aaa-9772-fcdeb86df891" />
* Made in Visual Paradigm Online

## UI Design
<img width="775" height="271" alt="image" src="https://github.com/user-attachments/assets/e5ed71b9-cc79-410b-b1bf-ceaf07ce71fc" />
* Made in Excalidraw

## Architecture
<img width="1827" height="1095" alt="image" src="https://github.com/user-attachments/assets/fbf2c312-c818-4ee7-af07-59b2ac8dfefe" />

* Made in Excalidraw