# zoho-creator-overdue-task-reminder

![Zoho Creator](https://img.shields.io/badge/Zoho-Creator-blue) ![Deluge](https://img.shields.io/badge/Language-Deluge-orange) ![Topic](https://img.shields.io/badge/Topic-Project%20Management-green)

## Business Problem

Tasks go overdue silently. Project managers don't know which tasks are stuck until a client escalates. There is no automated daily visibility into overdue work.

## Solution

A scheduled Deluge function runs each morning, fetches all overdue open tasks, groups them by assignee, and sends one consolidated digest email per person — not one per task.

## Use Case

Any team using Zoho Creator for task or project management. Reduces forgotten tasks and keeps the team accountable without micromanagement.

## Trigger

**Scheduler — Daily at 8:00 AM**

## Fields Required

| Field Link Name | Type | Notes |
|---|---|---|
| task_name | Single Line | |
| due_date | Date | |
| task_status | Dropdown | Not Started/In Progress/Completed/Cancelled |
| assigned_to_email | Email | |
| escalation_flag | Checkbox | Set for tasks > 7 days overdue |
| last_reminder_sent | Date | Auto-updated daily |

## Setup

1. Go to Creator App Settings > Scheduler and create new scheduler.
2. Set schedule to Daily at 8:00 AM.
3. Add this Deluge function to the scheduler.

## Deluge Script

```javascript
// ============================================================
// SCRIPT: Scheduled Daily Overdue Task Digest
// TRIGGER: Scheduler - Daily 8:00 AM
// AUTHOR: Rafiullah Nikzad | rafiullahnikzad.netlify.app
// ============================================================

todayDate = today();

overdueTasks = Project_Tasks
    [task_status != "Completed"
     && task_status != "Cancelled"
     && due_date < todayDate];

if(overdueTasks.count() == 0) { return; }

assigneeMap = map();

for each task in overdueTasks
{
    assigneeEmail = task.assigned_to_email;
    daysOverdue = task.due_date.daysBetween(todayDate);
    taskLine = "- " + task.task_name + " | Due: " + task.due_date
               + " | " + daysOverdue + " days overdue";

    if(assigneeMap.containsKey(assigneeEmail))
    {
        assigneeMap.put(assigneeEmail, assigneeMap.get(assigneeEmail) + "\n" + taskLine);
    }
    else
    {
        assigneeMap.put(assigneeEmail, taskLine);
    }

    if(daysOverdue > 7)
    {
        update row in Project_Tasks [ID == task.ID] [escalation_flag = true]
    }
    update row in Project_Tasks [ID == task.ID] [last_reminder_sent = todayDate]
}

for each assigneeEmail in assigneeMap.keys()
{
    sendmail
    [
        from: zoho.adminuserid
        to: assigneeEmail
        subject: "Overdue Tasks Reminder - " + todayDate
        message: "Your overdue tasks:\n\n" + assigneeMap.get(assigneeEmail)
                 + "\n\nPlease update your task statuses."
    ]
}
```

## Notes

- Add manager CC for tasks with escalation_flag == true.
- Change Project_Tasks to your actual form link name.
- Adjust scheduler time based on your team timezone in Creator settings.

---
**Author:** Rafiullah Nikzad — Senior Zoho Developer
**Portfolio:** rafiullahnikzad.netlify.app | **Community:** Zoho Afghanistan on LinkedIn
