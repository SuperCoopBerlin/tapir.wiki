# In this example
* Model classes
* Accessing the database
* Permissions
* Migrations

# External documentation
* The official Django tutorial on models: https://docs.djangoproject.com/en/3.2/intro/tutorial02/#creating-models
* The official Django documentation on authentication: https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-loginrequiredmixin-mixin, in particular [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-loginrequired-mixin) and [PermissionRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-permissionrequiredmixin-mixin)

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

# Model classes
Django model classes basically represent database tables. Django automatically generates the tables to fit our models, does the conversion from database to python objects, and handles selection, filtering, updating... on the python side. So we never have to write SQL code directly!
The classes are defined in `tapir/[YOUR_APP]/models.py`.

# Migrations
blaaa
