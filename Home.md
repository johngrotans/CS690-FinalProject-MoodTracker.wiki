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
* BR1: Create a console software that allows a user to record daily moods, track patterns over time, and add short notes to better understand moods.

## Use Cases (UC) & Functional Requirements (FR)
* UC1: User selects a daily mood from a list of emotions.
  * FR1: User can select a mood from list such as happy, sad, tired, awake, stressed, calm.
  * FR2: The software stores and saves the selected mood along with the date.
* UC2: Track mood patterns to see trends over time.
  * FR3: The software displays a list of moods inputed and the number of times each mood was selected.
  * FR4: The software displays the most frequently selected mood.
* UC3: User can add a note with the mood selection.
  * FR5: User can enter a short note after selecting a mood.
  * FR6: The software stores and saves the note linked to the mood.
* UC4: User can view past moods and notes.
  * FR7: List all past moods with their dates in order.
  * FR8: Display the notes associated with the mood entries.
* UC5: User can delete or edit entries.
  * FR9: User can delete a previously selected mood or typed note.
  * FR10: User can edit a previously selected mood or typed note.

## Non-functional requirements (NFR)
* NFR1: Robustness. The software shall handle invalid inputs or unexpected actions without crashing.

## Constraints
* The UI will be console-based.
* You have to use dotnet latest version (10 currently)

## Prototype
* Link to prototype: 

## Prioritization of the use cases, functional/non-functional requirements

| Case | Description | Priority | Reasoning |
|-----------|-------------|----------|-----------|
| UC1 | User selects a daily mood from a list of emotions | High | Main business requirement needed for the app to track moods. |
| FR1 | User can select a mood from list such as happy, sad, tired, awake, stressed, calm | High | One of the business requirements. |
| FR2 | The software stores and saves the selection with the date | High | Part of the business requirement needed to track moods over time. |
| UC2 | Track mood patterns to see trends over time | Medium | Software would work without it, but it is a business requirement. |
| FR3 | The software displays list of moods and the number of times they were selected | Medium | Helps with trends and part of requirement. |
| FR4 | The software displays the most common mood | Medium | Helps with patterns. |
| UC3 | User can add a note with the mood selection | Medium | Part of the requirement but main mood tracking would not be impacted. |
| FR5 | User can add a note after the mood is selected | Medium | Part of the requirement. |
| FR6 | The software stores and saves the note | Medium | Needed to save the notes. |
| UC4 | User can view past moods and notes | Medium | The software will still work without this. |
| FR7 | User can view a list of all past moods with dates | Medium | The software will still work without this. |
| FR8 | User can view all notes linked to moods | Medium | The software will still work without this. |
| UC5 | User can delete or edit entries | Low | Not required for basic tracking, but nice for corrections. |
| FR9 | User can delete a mood or note | Low | Not required for basic tracking, but nice for corrections. |
| FR10 | User can edit a mood or note | Low | Not required for basic tracking, but nice for corrections. |
| NFR1 | Robustness: software handles invalid inputs or unexpected actions without crashing | High | Ensures app is usable without crashing. |
