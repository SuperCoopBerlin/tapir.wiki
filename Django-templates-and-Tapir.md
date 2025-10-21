Most of Tapir's frontend is done using standard Django templates. You can refer to the official documentation to learn how to work with them.

Here are a few more specific points:

## Bootstrap
We use [Bootstrap](https://getbootstrap.com/docs/5.2/utilities/text/#font-size) for our menus, tables, buttons... You can check the currently used version by looking in `tapir/core/static/core/bootstrap`.

We also use [django-bootstrap5](https://github.com/zostera/django-bootstrap5) for fancier forms and tables, so for example our forms are rendered with `{% bootstrap_form form %}`

## Buttons
A button typically looks like this:
```jinja2
<button type="submit" class="{% tapir_button_action %}">
    <span class="material-icons">person_add</span>
    {% translate 'Register' %}
</button>
```
We have a few tags to help standardize buttons: 
 - `tapir_button_link`: for buttons that lead to another page but don't do anything. Example: the shift log button on the member profile (`tapir/shifts/templates/shifts/user_shifts_overview_tag.html:88`) takes the user the their shift account log, but doesn't apply any changes
 - `tapir_button_link_to_action`: for buttons that don't do any permanent change but that lead to such a button. Those typically open a page with a form. Example: the password change button on the member profile (`tapir/accounts/templates/accounts/user_detail.html:149`) doesn't change the password yet, but takes the user one step closer to changing it
 - `tapir_button_action`: for buttons that apply permanent changes. Typically save buttons on forms, but also any button that sends an email.

## Icons
We use [material symbols](https://fonts.google.com/icons). The font files are under `tapir/core/static/core/material-icons`. Use the link to search for available icons.

If you try to use an icon from the library but it doesn't get rendered, first check that you applied the appropriate CSS class to your element (`material-icons`). If that doesn't help, the icon you are trying to use may be from a newer version of the font, you'll need to update the font files.

## Translations
Don't forget to mark your template strings for translation with the `translate` and `blocktranslate` tags. It's OK if you don't update the translation file (`django.po`) right away, but the strings should already be marked.

When using `blocktranslate`, don't put any logic inside the block and avoid using context variables directly inside the block, it makes the translation strings invalid. Use `with` instead, for example:
```jinja2
{% blocktranslate with slot_display_name=tapir_user.shift_attendance_templates.first.slot_template.get_display_name %}
    Your regular ABCD-shift is: {{ slot_display_name }}. You will receive a reminder email in advance of your first shift.
{% endblocktranslate %}
```

Run `scripts/update_translation_files.sh` to update the `.po` translation files.

## Formatting
Use `djlint` to format your template files automatically. Using our standard Docker setup, run:
```bash
docker compose exec web poetry run djlint --reformat PATH_TO_FILE
```

If you installed the pre-commit hooks (see [this page](https://github.com/SuperCoopBerlin/tapir/wiki/Setting-up-you-development-environment#enable-pre-commit-checks)), git will block commits that contain template files that are not formatted. 