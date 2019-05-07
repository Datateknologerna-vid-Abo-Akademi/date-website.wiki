# Events tests

1. Registering to an event, [​test_attending_event](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L16)
  - Testing basic functionality.
2. Trying to attend the event multiple times, [test_duplicate_attendance](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L23)
  - Testing uniqueness of a registration.
3. Registering to an event which is not published/public, [​test_unpublished_event](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L35)
  - Testing forbidden actions. In the templates, the event should not be visible and the backend should respond accordingly.
4. Form input validation, [test_form_validation](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L35)
  - Testing responses of invalid input to the registration form.
5. Registering to an event which is only open for members, [test_member_registration](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L35)
  - Testing forbidden actions. In the templates, the registration should not be visible and the backend should respond accordingly.
6. Fetching the events feed in iCalendar format, [​test_get_event_feed](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L64)
  - Testing basic functionality. Should always return HTTP 200
7. Get-request to an event which exists and one which does not, [​test_get_event_detail]()
  - Testing basic functionality. Event which exists should return HTTP 200, otherwise HTTP 404. Testing existence of arbitrary events.
8. Get-request to events index-page, [​test_get_events_index](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L76)
  - Testing basic functionality. Even if there are no events, the request
should return HTTP 200.
9. Registering to an event which is already full, [​test_full_event](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L81)
  - Testing forbidden actions. In the templates, the registration should not
be visible and the backend should respond accordingly.
10. Registering to an event which has already closed, [test_past_deadline](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/events/tests.py#L93) 
  - Testing forbidden actions. In the templates, the registration should not
be visible and the backend should respond accordingly.