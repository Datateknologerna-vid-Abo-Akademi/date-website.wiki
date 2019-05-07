# Events specification

- Logged in user ​with adequate rights​ can create new events with the
following specifications on the admin page:
  1. Event title
  2. Start/end date
  3. Description
  4. Event registration
    - Maximum number of attendees
    - Registration start/end date for members and non-members
    - Registration cancellation
    - Custom fields for registration form
- Newly created events are stored in a external database
- Anonymous and logged in users can view published events
- A member of group “styrelse” can ban events in the event detail page. The
event is not deleted and it can be re-opened from admin-panel.
- Anyone can register to events, according to the availability
(member/non-member, full event, etc.)
  1. Registration form checks the input
  2. The form accepts only valid submissions
  3. Only one registration per email is allowed
- You will receive a confirmation email, when registration is done
- An administrator can publish/unpublish the event
- An administrator can view the attendees in a list
- The list fields can be customised for printing purposes
- Anyone can subscribe to calendar events (iCalendar api)

## Data models

### Event

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|--------------------------------------------|------
|title                       |CharField            |max_length=255, blank=False                 |Event name
|content                     |RichTextField        |blank=True                                  |
|event_date_start            |DateTimeField        |default=timezone.now                        |
|event_date_end              |DateTimeField        |default=timezone.now                        |
|sign_up_max_participants    |IntegerField         |max=1-200 or no limit,default=no limit      |How many participants can register
|sign_up                     |BooleanField         |default=True                                |Enable registering
|sign_up_members             |DateTimeField        |null=True, blank=True,default=timezone.now  |When can members register
|sign_up_others              |DateTimeField        |null=True, blank=True, default=timezone.now |When can others register
|sign_up_deadline            |DateTimeField        |default=days_hence(7), null=True, blank=True|When is the last registering date
|sign_up_cancelling          |BooleanField         |default=True                                |Can registered attenders cancel
|sign_up_cancelling_deadline |DateTimeField        |default=days_hence(5), null=True,blank=True |When is the last cancellation date
|author                      |Member               |__ForeignKey__                              |
|created_time                |DateTimeField        |default=timezone.now                        |
|published_time              |DateTimeField        |editable=False, null=True, blank=True       |
|modified_time               |DateTimeField        |editable=False, null=True, blank=True       |
|published                   |BooleanField         |default=True                                |Is the event publicly available
|slug                        |SlugField            |unique=True,allow_unicode=False             |


### EventRegistrationForm

Model for a field in a registration form. [Event](#event) _can have many_ [EventRegistrationForm](#eventRegistrationForm).

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|--------------------------------------------|------
|event                       |[Event](#event)      |__ForeignKey__                              |Event object
|name                        |CharField            |max_length=255, blank=True                  |Field name
|type                        |CharField            |Text/Select/Checkbox, blank=True            |How the field will be rendered
|required                    |BooleanField         |default=False                               |Must be answered
|published                   |BooleanField         |default=False                               |Is the field visible
|public_info                 |BooleanField         |default=False                               |Is the answer to this field visible for everyone
|choice_list                 |CharField            |max_length=255, blank=True                  |If `type=Select`, then this defines the choices from 1 can be selected

### EventAttendees

Model for attendee registered to an event. [Event](#event) _can have many_ [EventAttendees](#eventAttendees).

|Field name                  |Type                     |Attributes                 |Description
|----------------------------|-------------------------|---------------------------|------
|event                       |[Event](#event)          |__ForeignKey__             |Event object
|attendee_nr                 |PositiveSmallIntegerField|                           |Running number for registered attendees
|user                        |CharField                |blank=False, max_length=255|Attendee name
|email                       |EmailField               |blank=False, null=True     |Attendee email
|preferences                 |JSONField                |default=list, blank=True   |Registered answers to questions defined by the events' EventRegistrationForm
|anonymous                   |BooleanField             |default=False              |Is the name displayed publicly
|time_registered             |DateTimeField            |                           |