# How to Use Synk to Log Your Time
This guide will walk you through the process of adding a new time entry using the start-synk.command script.

## Step 1: Start the Tool
To begin, find the synk-main folder on your computer and double-click the start-synk.command file. A new terminal window will open, and the tool will start.

## Step 2: Answer the Questions
Synk will ask you a series of questions to gather the details for your time entry.

### 1. Enter the Date

```
Please enter the date (YYYY-MM-DD), or leave empty for today
```

* For today's entries: Simply press Enter without typing anything.
* For a past date: Type the date in YYYY-MM-DD format (e.g., 2024-07-30) and press Enter.

### 2. Select a Project

```
What project did you work on?
[ 1] Customer A / Project X
[ 2] Customer B / Project Y Project number
```
* Synk displays a list of all your active, assigned projects, sorted by customer.
* Type the number corresponding to the project you worked on and press Enter.

### 3. Select a Task

```
What task did you work on? (empty for 'CH: Main')
[ 1] CH: Main
[ 2] Conception Task number
```
* A list of active tasks for the selected project will be shown.
* To select a task: Type its number and press Enter.
* To use the default task (if offered): Simply press Enter without typing a number.
* You can define, which task is selected by default in your .env file!

### 4. Add a JIRA Ticket (Optional)
```
JIRA ticket? (e.g., PROJ-123, empty to skip)
```
* This step is completely optional.
* If you worked on a JIRA ticket: Type the ticket ID (e.g., GVBDEV-1234) and press Enter. Synk will verify the ticket exists.
* If you did not work on a ticket: Press Enter to skip this step.

### 5. Add a Comment (Optional)

```
Anything to add (comment)?
```
* Type any additional notes or comments about the work you did and press Enter. This is helpful for adding more context to your time entry.

### 6. Enter the Start Time

```
When did you start? ('last' for 09:15)
```
* To start a new entry: Type the start time in HH:mm format (e.g., 09:30) and press Enter.
* To start immediately after your last entry: Type the word last and press Enter. The tool will automatically use the end time of your previous entry.

### 7. Enter the End Time or Duration

```
When did you finish? (start: 09:30) (HH:mm or decimal hours)
```
You have two options here:
* Enter the end time: Type the time you finished in HH:mm format (e.g., 11:00).
* Enter the duration: Type the duration as a decimal number (e.g., 1.5 for 1 hour and 30 minutes, or 0.25 for 15 minutes).

## Step 3: Confirm and Save
After you've answered all the questions, Synk will show you a summary of the entry.

```
--- Summary --- 
Project: Customer A / 
Project X Task: CH: Main 
JIRA Ticket: PROJ-1234
Time: 09:30 - 11:00 (1.50 hours)
Description: PROJ-1234 Meeting with team (09:30-11:00)
💾 Save this entry? [Y/n]:
```
Review the details to make sure everything is correct.
* Press Y or simply Enter to save the entry to Moco and JIRA.
* Press N to cancel and start over.

## Step 4: Add Another Entry or Finish
After saving, Synk will ask if you want to add another entry for the same day.
```
➕ Add another entry for this date? [Y/n]:
```
* Press Y or Enter to loop back and add another time entry.
* Press N to finish. The terminal window will close automatically.

That's it! You've successfully logged your time

