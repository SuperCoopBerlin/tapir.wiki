# In this example
* Model classes
* Accessing the database
* Permissions
* Migrations

# External documentation
* The official Django tutorial on models: https://docs.djangoproject.com/en/3.2/intro/tutorial02/#creating-models
* The official Django documentation on authentication: https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-loginrequiredmixin-mixin, in particular [LoginRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-loginrequired-mixin) and [PermissionRequiredMixin](https://docs.djangoproject.com/en/3.2/topics/auth/default/#the-permissionrequiredmixin-mixin)

# Creating a member from the user's point of view
From the user's point of view, there are 3 steps to creating a member. 
1. First, we create an Applicant. Applicants are potential members, people that expressed an interess in joining but haven't done it yet. The corresponding model is `DraftUser`
2. After the applicant has signed the membership agreement, they become a Member. The corresponding model is `ShareOwner`. The `DraftUser` becomes obsolete.
3. If the member is active, they'll need a Tapir account to check their shift status and register to shifts. The corresponding model is `TapirUser`. The `ShareOwner` is still relevant as it contains the information about the membership, both objects will exist side by side.