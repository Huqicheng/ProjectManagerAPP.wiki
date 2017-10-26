Introduction: 
CalendarFragment uses the android widget package to create a calendar UI element. Users can select dates that are displayed in this calendar. 

Usage:
Basically, users can scroll and tap on a specific date to start a dateSelected activity, and create a new event in that activity. The date information and event detail information are then saved in a SQLite database. Next time they tap on that date, a dialog will be shown if there is an event on that date. 
Users may edit or delete this event using the buttons in the dialog. If edit button is clicked, an editClicked activity is started and users can edit the event.

Todo:
highlight the important dates, and set up the alarm for due dates.
MaterialCalendarView library is needed in order to implement advanced functions. I'm still working on it.....

MaterialCalendarView library URL: https://github.com/prolificinteractive/material-calendarview

Event interface:
int userId; int assignedBy; String eventName; String eventLocation; String eventDescription; String eventStatus; Date eventDate; List<Int> partnersId;


