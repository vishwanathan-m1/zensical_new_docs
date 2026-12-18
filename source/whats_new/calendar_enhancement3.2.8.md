# Calendar enhancements
{% if isDominoWorkspace %}
{{ fullZensicalProductName }} has the following features and general enhancements.
{% else %} 
HCL Zensical 3.2.8 provides the following features and enhancements related to Zensical Calendar.
{% endif %}{% if isZensical %}
## **Improved details display when hovering over meetings in Find a Time dialog** 
When hovering over calendar events in the **Find a Time** dialog, you can now preview additional details—including the Subject, Location, Room, and Chair.  
!!! note
    - Availability of this information is based on administrative server settings (see [Collecting detailed information from user calendars](https://help.hcl-software.com/domino/14.5.1/admin/conf_collectingdetailedinformationfromusercalendars_t.html)) and individual user sharing configurations (see [Who can see my schedule and free time information?](https://help.hcl-software.com/notes/14.5.1/client/cal_who_view_schedule_t.html)).

    - User sharing configurations are not yet available in Zensical Settings.  

![Preview the details of the chair, location, the room, time](findtime_dialog.png)
{% endif %}

## **Improved availability notification** 
When scheduling or rescheduling a meeting, you'll now receive an immediate warning if:   
- The meeting conflicts with another scheduled meeting.  
- The meeting is outside your configured working/available hours.  

![prompt "The meeting conflicts with an existing calendar events in data collection dialogue box](chair_unavailable.png)

For more on how to set your availability go to [How do I set my availability preferences?](../user/how_do_i_set_my_availability_preferences_for_others.md)  

## **Receive updates for delegated meeting invitations**   
When delegating a meeting to someone else, you can now select a checkbox to keep receiving updates made for that meeting.    
![check box to delegate meetings updates](update_delegatedmeetings.png)

See [How do I delegate a meeting?](../user/how_do_i_delegate_meeting.md) for more information.

## **Display recurring meeting dates**
When creating or editing a repeating meeting, there is a View Dates action. Clicking this action allows you to see the dates of the repeating instances.
    
![display the dates of reccurring meetings.](recurring_meeting_dates.png)   
See [How do I schedule a meeting?](../user/faq_calendar_bar_create.md) for more information.


**Parent topic:** [What's new in Zensical 3.2.8?](whats_new_3.2.8/index.md)