The shift app is a good representation of the state of Tapir's code: some of it is new, some of it dates back from the very beginning. Since we learned a lot since the creation of Tapir, the style is quite different between the old and the new parts. This page intends to define the style that we try to achieve and to show examples where it is well done and others where it's not.

# Thin models
Our `shifts/models.py` is over 1000 lines long. It would be nicer to have it smaller so that it's easier to get an overview of which what our models look like.

Model classes are already quite long with the minimum: field definitions, Meta classes, constants... Adding logic to them makes them too big, so we should put logic in dedicated service classes. Short helper functions are fine, for example `ShiftSlot.get_display_name()` is fine but `ShiftSlot.user_can_attend()` is too long and should be moved to a dedicated service:
```python
def get_display_name(self):
    display_name = self.shift.get_display_name()
    if self.name:
        display_name = "{} {}".format(self.name, display_name)    
    return display_name

def user_can_attend(self, user):
    return (
       # Slot must not be attended yet
       (
            not self.get_valid_attendance()
            or self.get_valid_attendance().state
            == ShiftAttendance.State.LOOKING_FOR_STAND_IN
        )
        and
        # User isn't already registered for this shift
        not self.shift.get_attendances()
        .filter(user=user)
        .with_valid_state()
        .exists()
        and
        # User must have all required capabilities
        set(self.required_capabilities).issubset(user.shift_user_data.capabilities)
        and self.shift.is_in_the_future()
        and not self.shift.cancelled
    )
```