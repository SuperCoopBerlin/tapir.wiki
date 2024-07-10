Shifts are a nice a good representation of what the state of Tapir is: some parts are old, some parts are new. Some are simple, some are complex. Some are well tested, others... less. 
* First we'll go through the shift attendance process, from a member registering to a shift to it's shift score being updated, highlighting which parts of the code are responsible for what.
* Then we'll see different ways to structure our code and which we try to prioritize in Tapir
* Finally, we'll look at how this gets tested.

# Vocabulary
## ABCD vs Non-ABCD shifts
As explained in our [vocabulary section](https://github.com/SuperCoopBerlin/tapir/blob/master/CONTRIBUTING.md#vocabulary), ABCD shifts are represented by the `ShiftTemplate` model, while Non-ABCD shifts are represented by the `Shift` model. When we say just "shift", we usually mean "non-abcd shift". We'll use that convention for the rest of this page. 

## Shift instance
Some shifts happen only once and are created manually, for example inventory shifts or specific responsibilities during an event. However, most shifts are an instance of an ABCD shift. For example, [Supermarkt Tue, 09 Jul 2024 08:15 - 11:15 (B)](https://members.supercoop.de/shifts/shift/7395/) is an instance of [Supermarkt Dienstag 08:15 (B)](https://members.supercoop.de/shifts/shifttemplate/222).

Each instance has its own database object (a `Shift`). They are created automatically using the `tapir.shifts.utils.generate_shifts_up_to` function, which is called automatically by celery with the `generate_shifts` task, defined in `settings.py`.

## Registration
Often, we colloquially say "register to a shift", which is wrong: a member registers to a slot within a shift, not to a shift. 

## Attendance states
The possible states of an attendance are defined in `tapir.shifts.models.ShiftAttendance.State`:
* PENDING is the default state when the attendance is created. It means we don't know yet if the member has showed up to their shift, but they are expected to.
* DONE means that the attendance sheet was signed, the member as showed up.
* CANCELLED means that the attendance is, well, cancelled. The member is not expected to show up. This can mean for example that the shift got cancelled (for example if it lands on a holiday), or that a flying member de-registered.
* MISSED means that the member didn't show up and was not excused.
* MISSED_EXCUSED means that the member is excused: they are not expected to show up but still get the attendance point. Typically, it means that they were sick on the day of the shift.
* LOOKING_FOR_STAND_IN means that the member is looking for someone to replace them. They cannot unregister (for example because this is their ABCD shift) but can't show up, so they are looking for someone to replace them.
A few constant lists are defined to make groups of attendance types more clear, like `STATES_WHERE_THE_MEMBER_IS_EXPECTED_TO_SHOW_UP`.



# The registration/attendance process
## Shift
### Registration
1. The member visits the shift calendar: `tapir.shifts.views.calendars.ShiftCalendarView`
2. They pick a shift and land on the shift's detail page: `tapir.shifts.views.views.ShiftDetailView`
3. They pick a slot and click the register button to land on the registration page: `tapir.shifts.views.attendance.RegisterUserToShiftSlotView`.
4. If they confirm the registration, the first actual action is performed: a `tapir.shifts.models.ShiftAttendance` is created. An attendance is in one of the possible [states](https://github.com/SuperCoopBerlin/tapir/blob/76cf5c79385c40f88d4d7788e5380a3dc07a0f02/tapir/shifts/models.py#L752). On creation, the state is "pending": we don't know yet if the member will attend the shift. 

### Attendance
From there, several things can happen. The most common one is that the member actually shows up to their shift, in which case they sign the attendance sheet (printed with `tapir.shifts.views.views.ShiftDayPrintableView`). Then the member office goes through the attendance sheet and updates the state of the attendance through the shift detail page. That page has several buttons that link to the `tapir.shifts.views.attendance.UpdateShiftAttendanceStateView`, which directly updates the state. After that the buttons don't show up anymore, instead there is a link to `UpdateShiftAttendanceStateWithFormView`, which has the same base but goes through a form to select the new state from a dropdown instead. 

## ABCD shifts
Members can't register themselves to ABCD shifts, instead they must ask the member office to do it. The process is similar non-abcd shift: go the the ABCD-shift calendar, pick a shift register the user. The difference is in what happens when the registration is confirmed: in `tapir.shifts.views.attendance.RegisterUserToShiftSlotTemplateView`, a `ShiftAttendanceTemplate` is created, but also one `ShiftAttendance` is created for every future instance of that ABCD shift.


# WIP Notes

* Go from a member registering to an ABCD shift or flying shift to the member office updating the attendance (user to views links)
* Explain target structure (small models & views, bigger services) and that it's not applied well everywhere
* Why tests:
  * Tests are documentation, each test case makes a feature explicit
  * Tests make updating foreign code muuuuch safer
* Writing tests:
  * Unit vs Integration
  * Goal: only one test should break
  * Test function name format: test_tested_case_result
  * Factories
  * Mocks
  * Time-independance
  * Testing requests vs testing service methods
  * Tests run automatically on GitHub (we have an OpenSource plan with unlimitted minutes)
  * Commands to run all tests or only an app or only a file
  * Call service methods vs do client calls vs use selenium