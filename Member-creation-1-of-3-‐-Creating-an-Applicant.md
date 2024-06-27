# The model
First we need to define what a `DraftUser` is. For that, we need to write it's [model class](https://github.com/SuperCoopBerlin/tapir/wiki/Member-creation-process#model-classes). If you look at `tapir.coop.models.DraftUser`, you'll see the field definitions as _class variables_. If you later access a DraftUser instance, it'll have _instance variables_ with the same name. 
```python
DraftUser.last_name # The field definition
a_draft_user = DraftUser.objects.get(id=1234)
a_draft_user.last_name # The last name of this draft user
```
When we create a new model or update it, the database is not updated automatically, we need to run [migrations](https://github.com/SuperCoopBerlin/tapir/wiki/Member-creation-process#migrations) first. 

Now that we defined our model, we want to let the member office create `DraftUser`s. For that, we define a view: `tapir.coop.views.draftuser.DraftUserCreateView`. It has several new elements, let's focus on `CreateView` and `DraftUserForm` first.

# The view
`CreateView` is one of the [generic views](https://docs.djangoproject.com/en/3.2/ref/class-based-views/#built-in-class-based-views-api) offered by Django. A standard GET request to that view will show the form, a POST request will create the corresponding model.
In the `CreateView` view we define the relevant model and the form class to use. 

# The form
In the form class (`tapir.coop.forms.DraftUserForm` in our example), for the fields listed under `Meta.fields`, Django will pick the appropriate type of input field automatically. If we need to add fields that are not in the model, we can define extra fields as class variables. To force Django to use a specific input field for a model field, we can use `Meta.widgets`

## Form templates
Many of our forms look the same with a card containing the form fields and a save button, so we have a `TapirFormMixin` that uses a generic template. We only need to define the page title and card title in `DraftUserForm.get_context_data()`.

The interesting part of our template is `{% bootstrap_form form %}`: this will generate our HTML fields automatically, with the name, help text, validation... coming from our form class and our model. This saves a lot of time compared to writing all the fields manually and ensures that template and form are synchronized. For complex cases you may need to write the HTML yourself, but try to use the generic `bootstrap form` as much as possible.

# Permissions
It's important to be careful about who can see or modify data.
Our `DraftUserCreateView` inherints from `PermissionRequiredMixin`, which allows use to set the `permission_required` class variable. 
[More on permissions](https://github.com/SuperCoopBerlin/tapir/wiki/Member-creation-process#permissions)

# Other interesting views on `DraftUser`
`DraftUserUpdateView` and `DraftUserDeleteView` are other examples of generic views on `DraftUser`. 
`DraftUserListView` is more complex but is our shortest example for ListViews