# In this example
* Model classes
* Accessing the database
* Permissions
* Migrations

# External documentation
* Tutorial on models: https://docs.djangoproject.com/en/3.2/intro/tutorial02/#creating-models
* Documentation on authentication: https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-loginrequiredmixin-mixin, in particular [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-loginrequired-mixin) and [PermissionRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-permissionrequiredmixin-mixin)
* Documentation on migrations: https://docs.djangoproject.com/en/3.2/topics/migrations/

# The process from a user's point of view
From the user's point of view, there are 3 steps to creating a member. 
1. First, we create an Applicant. Applicants are potential members, people that expressed an interess in joining but haven't done it yet. The corresponding model is `DraftUser`
2. After the applicant has signed the membership agreement, they become a Member. The corresponding model is `ShareOwner`. The `DraftUser` becomes obsolete.
3. If the member is active, they'll need a Tapir account to check their shift status and register to shifts. The corresponding model is `TapirUser`. The `ShareOwner` is still relevant as it contains the information about the membership, both objects will exist side by side.


# The process from the code's point of view
From our point of view, the process is a bit more complex. Let's go through it step by step and explain things as we encounter them.

## Creating a DraftUser
### The model
First we need to define what a `DraftUser` is. For that, we need to write it's [model class](https://github.com/SuperCoopBerlin/tapir/wiki/Member-creation-process#model-classes). If you look at `tapir.coop.models.DraftUser`, you'll see the field definitions as _class variables_. If you later access a DraftUser instance, it'll have _instance variables_ with the same name. 
```python
DraftUser.last_name # The field definition
a_draft_user = DraftUser.objects.get(id=1234)
a_draft_user.last_name # The last name of this draft user
```
When we create a new model or update it, the database is not updated automatically, we need to run [migrations](https://github.com/SuperCoopBerlin/tapir/wiki/Member-creation-process#migrations) first. 

### The form
Now that we defined our model, we want to let the member office create `DraftUser`s. For that, we define a view: `tapir.coop.views.draftuser.DraftUserCreateView`. It has several new elements, let's focus on `CreateView` and `DraftUserForm` first.

#### CreateView
`CreateView` is one of the [generic views](https://docs.djangoproject.com/en/3.2/ref/class-based-views/#built-in-class-based-views-api) offered by Django. A standard GET request to that view will show the form, a POST request will create the corresponding model.
In the `CreateView` view we define the relevant model and the form class to use. 

In the class form (`tapir.coop.forms.DraftUserForm` in our example), for the fields listed under `Meta.fields`, Django will pick the appropriate type of input field automatically. If we need to add fields that are not in the model, we can define extra fields as class variables. To force Django to use a specific input field for a model field, we can use `Meta.widgets`

#### Form templates
Many of our forms look the same with a card containing the form fields and a save button, so we have a TapirFormMixin that uses a generic template. We only need to define the page title and card title in `DraftUserForm.get_context_data()`.

The interesting part of our template is `{% bootstrap_form form %}`: this will generate our HTML fields automatically, with the name, help text, validation... coming from our form class and our model. This saves a lot of time compared to writing all the fields manually and ensures that template and form are synchronized. For complex cases you may need to write the HTML yourself, but try to use the generic `bootstrap form` as much as possible.

### Permissions
It's important to be careful about who can see or modify data.
Our `DraftUserCreateView` inherints from `PermissionRequiredMixin`, which allows use to set the `permission_required` class variable. 
More on permissions

### Other interesting views on `DraftUser`
`DraftUserUpdateView` and `DraftUserDeleteView` are other examples of generic views on `DraftUser`. 
`DraftUserListView` is more complex but is our shortest example for ListViews

## Creating a ShareOwner


# Model classes
Django model classes basically represent database tables. Django automatically generates the tables to fit our models, does the conversion from database to python objects, and handles selection, filtering, updating... on the python side. So we never have to write SQL code directly!

Model classes are defined in `tapir/[YOUR_APP]/models.py`.

See [Making queries](https://docs.djangoproject.com/en/3.2/topics/db/queries/) to learn how to communicate with the database.

# Migrations
Migrations are script that Django can generate automatically that update the database so that it's tables fit our models. 
In our docker setup we generate migrations with 
```sh
docker compose exec web poetry run python manage.py makemigrations
```
and then run them with
```sh
docker compose exec web poetry run python manage.py migrate
```
When we deploy to the test or the production server, the deployment script applies migrations automatically.

## The LDAP-migration bug
There is a bug in the library we use to connect to LDAP that creates invalid migrations in the accounts app when we run `makemigrations`. Those migrations must be deleted before running `migrate` and should not be commited.

If you only all your changes are outside the accounts app, you can delete the generated file (it's under `tapir/accounts/migrations/[...].py`).

If you also did changes inside the migration app, the same file will have the invalid migrations and your migrations. You'll have to edit it to remove the undesired changes.

# Permissions
The `PERMISSIONS` map in `tapir/settings.py` defines which group of users has which permission. 
Which user belongs to which group is done with LDAP (doc on that not done yet).

Permissions are usually defined with the `PermissionRequiredMixin`. We can then either:
* Define a `permission_required` class variable on our view (either a single permission or a list)
* Define a `get_permission_required` that returns which permissions are required. This is typically used for pages where the required permission depends on who is accessing the page: the member's page doesn't need any permission if accessed by the member themselves, but does need a permission when accessing another member's page. See `tapir.accounts.views.TapirUserDetailView.get_permission_required`

## LoginRequiredMixin
By requiring permissions, we also technically require the user to be logged in. However, if we only use `PermissionRequiredMixin`, a logged-out user trying to access a private page will get an error page. By using `LoginRequiredMixin` before `PermissionRequiredMixin`, we redirect them to the login page instead.