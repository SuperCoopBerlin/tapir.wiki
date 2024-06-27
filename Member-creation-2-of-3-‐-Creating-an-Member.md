When an applicant signs their membership agreement, they are officially a member of the cooperative. Members, current past or future, are represented by the `ShareOwner` model. The `CreateShareOwnerFromDraftUserView` has a few interesting features.

# Never trust user input
The button to create a member from an applicant is in the [DraftUser detail template](https://github.com/SuperCoopBerlin/tapir/blob/7ff3fbc668a923a03b2cca57f24564f320a547ad/tapir/coop/templates/coop/draftuser_detail.html). This button is disabled if the member cannot be created yet, typically if the membership agreement has not been signed yet, so for normal, innocent users it is not possible to access `CreateShareOwnerFromDraftUserView` if the member cannot be created. However, it is still very important to check that the member can be created in the view: the button can be enabled with the browser dev tools, another user could have created a member at the same time from a different machine, a malicious user could try to manipulate our data...

Therefore, while it is useful to have our UI show which actions are possible and which are not for usability reasons, it is not sufficient to ensure data integrity and security. Always check that the actions can be performed, even if you are sure that the UI only allows valid cases.

# Messages
Messages are a nice way to confirm that an action has been performed or explain why it failed.
They look like [this](https://github.com/SuperCoopBerlin/tapir/assets/464065/e6787adc-04be-48da-8e15-7c75c3420387) and are sent by calling `django.contrib.messages.error("...")` or `info/warning/...("...")`

The base template is responsible for displaying those messages, see [bootstrap_messages](https://github.com/SuperCoopBerlin/tapir/blob/7ff3fbc668a923a03b2cca57f24564f320a547ad/tapir/core/templates/core/base.html#L104).

# Atomic transactions

# As much as possible, avoid deleting data.