<details><summary>Conversation with Github Copilot</summary>
<details>
<summary>. - Read API</summary>
ethanstrominger: Given the following tables:
- PracticeArea
- Project
- User: includes name and contact info
- Role
- RoleAssignment - foreign keys to Project, User, and Role

Read API

I want to create APIs to fetch user name of users and another API to fetch name and contact info of users.

Requirements are as follows:
- global admin can see user name, contact info, and all role assignments for everybody
- a requester who is a project admin can see user name, contact info, and all role assignments for all users associated with the project(s) for which the requester is also a project admin
- a requester can see user name, contact info, and all role assignments for all users associated with the project(s) for which the requester has an associated role

Specifically, the following APIs are needed:
- /users/basic: retrieves names of users and the role assignment records for each user if requester is an admin (is_admin is true) or if there exists a role assignment record for the requester where RoleAssignment.role.name can have any value
- /users/contact: retrieves names and contact and role assignments of users.  If the requester is an admin (is_admin is true) all records are retrieved.  Otherwise, records are restricted to a subset of users that have a role assignment for a project where the requester also has a role assignment with the same project where RoleAssignment.role.name = "ProjectAdmin"

Here is an example.  Fred is a global admin.  John has a role assignment for project A and role adminProject.  Mary and Lou have role assignments for project A and role viewer.  Linda has a role assignment for project B and role viewer.  
- users api
`  - Fred can see name and role assignments for everybody.
  - John should be able to see name and role assignments for everybody. 
  - Mary and Lou should be able to see name for everyone assigned to the same project (John, Mary, and Lou)
- users/contact api
  - Fred can see name, email, and role assignments for everybody
  - John can see name, email, and contact info for users on his project(s)
  - Mary and Lou can see no users since they are not project admin for any project 

The same rules should apply for Django admin.  Email should be hidden if logged in user does not have privilege to see contact info.

Can you show all the code and include useful comments in the code?  Make sure: 
- Code for the query restriction should be shared by Django admin and API so both have the same restrictions.
- Users who are not a global admin and do not have project admin to a project should not be able to see email
- Rows returned for users/contact is different than rows returned for users.  For users/contact, rows should only be returned if global admin or their is a role assignment where role.name = "ProjectAdmin".  For users, rows should only be returned if global or their is any role assignment, regardless of the value of role.name.
- The visible users returned should be different for the users api and the users/contact api. The /users/basic api should return all rows if global admin, else should return rows where the requester has a role assignment for a project that matches the role assignment for the user with the same project. The /users/contact should return all rows if global admin, else should return roles where there is a role assignment for a project that matches the role assignment for the user with the same project and the requester's RoleAssignment.role.name = "ProjectAdmin".




GitHub Copilot: To implement the required APIs in Django, we will use Django Rest Framework (DRF). We will create two API views, one for each endpoint (`/users/basic` and `/users/contact`). Each view will override the `get_queryset` method to apply the necessary filtering based on the requester's role and project assignments.

Here is a simplified version of the code:

```python
from rest_framework import viewsets
from django.db.models import Q
from .models import User, RoleAssignment
from .serializers import BasicUserSerializer, ContactUserSerializer

class BasicUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = BasicUserSerializer

    def get_queryset(self):
        user = self.request.user
        if user.is_admin:
            return User.objects.all()
        else:
            user_projects = RoleAssignment.objects.filter(user=user).values_list('project', flat=True)
            return User.objects.filter(roleassignment__project__in=user_projects)

class ContactUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = ContactUserSerializer

    def get_queryset(self):
        user = self.request.user
        if user.is_admin:
            return User.objects.all()
        else:
            user_projects = RoleAssignment.objects.filter(user=user, role__name='ProjectAdmin').values_list('project', flat=True)
            return User.objects.filter(roleassignment__project__in=user_projects)
```

In the `BasicUserViewSet`, we return all users if the requester is a global admin. If not, we filter the users based on the projects for which the requester has a role assignment.

In the `ContactUserViewSet`, we return all users if the requester is a global admin. If not, we filter the users based on the projects for which the requester has a 'ProjectAdmin' role assignment.

The serializers `BasicUserSerializer` and `ContactUserSerializer` would be defined based on the fields you want to return in the response. For example, `BasicUserSerializer` might only include the user's name and role assignments, while `ContactUserSerializer` would also include the contact info.

This code assumes that you have a `User` model with an `is_admin` field, a `RoleAssignment` model with `user`, `role`, and `project` fields, and a `Role` model with a `name` field. Adjust the code as necessary to match your actual models and fields.

For the Django admin, you can override the `get_queryset` method in a similar way in your `ModelAdmin` classes to apply the same restrictions. You can also use the `list_display` attribute to control which fields are displayed in the list view, and the `get_list_display` method to dynamically hide the email field for users who don't have the necessary permissions.

ethanstrominger: Can you show all the code, include useful comments, and explain the code?

GitHub Copilot: Sure, let's break down the code and explain it in detail.

```python
# Import necessary modules
from rest_framework import viewsets
from django.db.models import Q
from .models import User, RoleAssignment
from .serializers import BasicUserSerializer, ContactUserSerializer

# Define the view for the /users/basic endpoint
class BasicUserViewSet(viewsets.ReadOnlyModelViewSet):
    # Use the BasicUserSerializer to control the fields that are returned in the response
    serializer_class = BasicUserSerializer

    # Override the get_queryset method to apply the necessary filtering
    def get_queryset(self):
        # Get the user who made the request
        user = self.request.user

        # If the user is a global admin, return all users
        if user.is_admin:
            return User.objects.all()
        else:
            # If the user is not a global admin, return only the users who are assigned to the same projects as the requester
            user_projects = RoleAssignment.objects.filter(user=user).values_list('project', flat=True)
            return User.objects.filter(roleassignment__project__in=user_projects)

# Define the view for the /users/contact endpoint
class ContactUserViewSet(viewsets.ReadOnlyModelViewSet):
    # Use the ContactUserSerializer to control the fields that are returned in the response
    serializer_class = ContactUserSerializer

    # Override the get_queryset method to apply the necessary filtering
    def get_queryset(self):
        # Get the user who made the request
        user = self.request.user

        # If the user is a global admin, return all users
        if user.is_admin:
            return User.objects.all()
        else:
            # If the user is not a global admin, return only the users who are assigned to the same projects as the requester and where the requester is a ProjectAdmin
            user_projects = RoleAssignment.objects.filter(user=user, role__name='ProjectAdmin').values_list('project', flat=True)
            return User.objects.filter(roleassignment__project__in=user_projects)
```

In the `BasicUserViewSet`, we return all users if the requester is a global admin. If not, we filter the users based on the projects for which the requester has a role assignment. This is done by first getting the list of projects for which the requester has a role assignment (`user_projects`), and then filtering the `User` queryset to include only users who have a role assignment for one of these projects.

In the `ContactUserViewSet`, we return all users if the requester is a global admin. If not, we filter the users based on the projects for which the requester has a 'ProjectAdmin' role assignment. This is done by first getting the list of projects for which the requester has a 'ProjectAdmin' role assignment (`user_projects`), and then filtering the `User` queryset to include only users who have a role assignment for one of these projects.

The serializers `BasicUserSerializer` and `ContactUserSerializer` would be defined based on the fields you want to return in the response. For example, `BasicUserSerializer` might only include the user's name and role assignments, while `ContactUserSerializer` would also include the contact info.

This code assumes that you have a `User` model with an `is_admin` field, a `RoleAssignment` model with `user`, `role`, and `project` fields, and a `Role` model with a `name` field. Adjust the code as necessary to match your actual models and fields.

ethanstrominger: Can you show all the supporting code as well for the model and the URLs?

GitHub Copilot: Sure, here's a simplified version of the models and URLs you might have, along with the views we discussed earlier.

```python
# models.py
from django.db import models

class PracticeArea(models.Model):
    name = models.CharField(max_length=200)

class Project(models.Model):
    name = models.CharField(max_length=200)
    practice_area = models.ForeignKey(PracticeArea, on_delete=models.CASCADE)

class User(models.Model):
    name = models.CharField(max_length=200)
    contact_info = models.CharField(max_length=200)
    is_admin = models.BooleanField(default=False)

class Role(models.Model):
    name = models.CharField(max_length=200)

class RoleAssignment(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    project = models.ForeignKey(Project, on_delete=models.CASCADE)
    role = models.ForeignKey(Role, on_delete=models.CASCADE)


# serializers.py
from rest_framework import serializers
from .models import User, RoleAssignment

class RoleAssignmentSerializer(serializers.ModelSerializer):
    class Meta:
        model = RoleAssignment
        fields = ['user', 'project', 'role']

class BasicUserSerializer(serializers.ModelSerializer):
    roleassignment_set = RoleAssignmentSerializer(many=True)

    class Meta:
        model = User
        fields = ['name', 'roleassignment_set']

class ContactUserSerializer(serializers.ModelSerializer):
    roleassignment_set = RoleAssignmentSerializer(many=True)

    class Meta:
        model = User
        fields = ['name', 'contact_info', 'roleassignment_set']


# views.py
from rest_framework import viewsets
from .models import User, RoleAssignment
from .serializers import BasicUserSerializer, ContactUserSerializer

class BasicUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = BasicUserSerializer

    def get_queryset(self):
        user = self.request.user
        if user.is_admin:
            return User.objects.all()
        else:
            user_projects = RoleAssignment.objects.filter(user=user).values_list('project', flat=True)
            return User.objects.filter(roleassignment__project__in=user_projects)

class ContactUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = ContactUserSerializer

    def get_queryset(self):
        user = self.request.user
        if user.is_admin:


ethanstrominger: And urls.py?

GitHub Copilot: Sure, here's how you might define the URLs for these views in your `urls.py` file:

```python
# urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import BasicUserViewSet, ContactUserViewSet

# Create a router and register our viewsets with it.
router = DefaultRouter()
router.register(r'users/basic', BasicUserViewSet, basename='basicuser')
router.register(r'users/contact', ContactUserViewSet, basename='contactuser')

# The API URLs are now determined automatically by the router.
urlpatterns = [
    path('', include(router.urls)),
]
```

In this code, we're using Django Rest Framework's `DefaultRouter` to automatically generate the URLs for our views. We register our `BasicUserViewSet` and `ContactUserViewSet` with the router, and then include the router's URLs in our `urlpatterns`.

This will create the following routes:

- `/users/basic/`: List view for basic user data. Supports `GET` requests.
- `/users/basic/{id}/`: Detail view for a single user's basic data. Supports `GET` requests.
- `/users/contact/`: List view for user contact data. Supports `GET` requests.
- `/users/contact/{id}/`: Detail view for a single user's contact data. Supports `GET` requests.

Replace `{id}` with the ID of a user to get the data for that user.

ethanstrominger: Can you repeat all code and explanation below and enable same restrictions in Django admin?  Two screens, one that shows user contact and one that shows basic info.  Code should be shared where possible.

GitHub Copilot: Sure, let's start with the models. We have five models: `PracticeArea`, `Project`, `User`, `Role`, and `RoleAssignment`.

```python
# models.py
from django.db import models

class PracticeArea(models.Model):
    name = models.CharField(max_length=200)

class Project(models.Model):
    name = models.CharField(max_length=200)
    practice_area = models.ForeignKey(PracticeArea, on_delete=models.CASCADE)

class User(models.Model):
    name = models.CharField(max_length=200)
    contact_info = models.CharField(max_length=200)
    is_admin = models.BooleanField(default=False)

class Role(models.Model):
    name = models.CharField(max_length=200)

class RoleAssignment(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    project = models.ForeignKey(Project, on_delete=models.CASCADE)
    role = models.ForeignKey(Role, on_delete=models.CASCADE)
```

Next, we have two serializers: `BasicUserSerializer` and `ContactUserSerializer`. The `BasicUserSerializer` includes the user's name and role assignments, while the `ContactUserSerializer` also includes the user's contact info.

```python
# serializers.py
from rest_framework import serializers
from .models import User, RoleAssignment

class RoleAssignmentSerializer(serializers.ModelSerializer):
    class Meta:
        model = RoleAssignment
        fields = ['user', 'project', 'role']

class BasicUserSerializer(serializers.ModelSerializer):
    roleassignment_set = RoleAssignmentSerializer(many=True)

    class Meta:
        model = User
        fields = ['name', 'roleassignment_set']

class ContactUserSerializer(serializers.ModelSerializer):
    roleassignment_set = RoleAssignmentSerializer(many=True)

    class Meta:
        model = User
        fields = ['name', 'contact_info', 'roleassignment_set']
```

Then, we have two views: `BasicUserViewSet` and `ContactUserViewSet`. Each view filters the users based on the requester's role and project assignments.

```python
# views.py
from rest_framework import viewsets
from .models import User, RoleAssignment
from .serializers import BasicUserSerializer, ContactUserSerializer

class BasicUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = BasicUserSerializer

    def get_queryset(self):
        user = self.request.user
        if user.is_admin:
            return User.objects.all()
        else:
            user_projects = RoleAssignment.objects.filter(user=user).values_list('project', flat=True)
            return User.objects.filter(roleassignment__project__in=user_projects)

class ContactUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = ContactUserSerializer

    def get_queryset(self):
        user = self.request.user
        if user.is_admin:
            return User.objects.all()
        else:
            user_projects = RoleAssignment.objects.filter(user=user, role__name='ProjectAdmin').values_list('project', flat=True)
            return User.objects.filter(roleassignment__project__in=user_projects)
```

Finally, we define the URLs for these views in our `urls.py` file.

```python
# urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import BasicUserViewSet, ContactUserViewSet

router = DefaultRouter()
router.register(r'users/basic', BasicUserViewSet, basename='basicuser')
router.register(r'users/contact', ContactUserViewSet, basename='contactuser')

urlpatterns = [
    path('', include(router.urls)),
]
```

For the Django admin, you can override the `get_queryset` method in a similar way in your `ModelAdmin` classes to apply the same restrictions. You can also use the `list_display` attribute to control which fields are displayed in the list view, and the `get_list_display` method to dynamically hide the email field for users who don't have the necessary permissions.

```python
# admin.py
from django.contrib import admin
from .models import User, RoleAssignment

class UserAdmin(admin.ModelAdmin):
    list_display = ('name', 'contact_info', 'is_admin')

    def get_queryset(self, request):
        qs = super().get_queryset(request)
        if request.user.is_admin:
            return qs
        else:
            user_projects = RoleAssignment.objects.filter(user=request.user).values_list('project', flat=True)
            return qs.filter(roleassignment__project__in=user_projects)

    def get_list_display(self, request):
        if request.user.is_admin:
            return ('name', 'contact_info', 'is_admin')
        else:
            return ('name', 'is_admin')

admin.site.register(User, UserAdmin)
```

In this `UserAdmin` class, we override the `get_queryset` method to apply the same restrictions as in the `BasicUserViewSet` and `ContactUserViewSet`. We also override the `get_list_display` method to hide the `contact_info` field for users who are not global admins.

ethanstrominger: Code for filtering should be shared between API and Django admin.

GitHub Copilot: Sure, to share the filtering logic between the API and Django admin, you can create a utility function that takes a user and returns a filtered queryset of users based on the user's role and project assignments. You can then use this function in both your API views and your Django admin.

Here's how you might do it:

```python
# utils.py
from .models import User, RoleAssignment

def get_filtered_users(user):
    if user.is_admin:
        return User.objects.all()
    else:
        user_projects = RoleAssignment.objects.filter(user=user).values_list('project', flat=True)
        return User.objects.filter(roleassignment__project__in=user_projects)

# views.py
from rest_framework import viewsets
from .serializers import BasicUserSerializer, ContactUserSerializer
from .utils import get_filtered_users

class BasicUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = BasicUserSerializer

    def get_queryset(self):
        return get_filtered_users(self.request.user)

class ContactUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = ContactUserSerializer

    def get_queryset(self):
        return get_filtered_users(self.request.user)

# admin.py
from django.contrib import admin
from .models import User
from .utils import get_filtered_users

class UserAdmin(admin.ModelAdmin):
    list_display = ('name', 'contact_info', 'is_admin')

    def get_queryset(self, request):
        return get_filtered_users(request.user)

    def get_list_display(self, request):
        if request.user.is_admin:
            return ('name', 'contact_info', 'is_admin')
        else:
            return ('name', 'is_admin')

admin.site.register(User, UserAdmin)
```

In this code, the `get_filtered_users` function in `utils.py` encapsulates the logic for filtering the users based on the requester's role and project assignments. This function is then used in the `get_queryset` methods of both the `BasicUserViewSet` and `ContactUserViewSet` classes in `views.py`, and the `UserAdmin` class in `admin.py`.

ethanstrominger: get_list_display should return contact info if logged in user has a role assignment record for a project where the RoleAssignment.role.name = "ProjectAdmin" and the applicable project matches a role assignment for the displayed user.

GitHub Copilot: Sure, you can override the `get_list_display` method in your `UserAdmin` class to dynamically include the `contact_info` field based on the logged-in user's role assignments. Here's how you might do it:

```python
# admin.py
from django.contrib import admin
from .models import User, RoleAssignment
from .utils import get_filtered_users

class UserAdmin(admin.ModelAdmin):
    list_display = ('name', 'contact_info', 'is_admin')

    def get_queryset(self, request):
        return get_filtered_users(request.user)

    def get_list_display(self, request):
        if request.user.is_admin:
            return ('name', 'contact_info', 'is_admin')
        else:
            user_projects = RoleAssignment.objects.filter(user=request.user, role__name='ProjectAdmin').values_list('project', flat=True)
            if user_projects:
                return ('name', 'contact_info', 'is_admin')
            else:
                return ('name', 'is_admin')

admin.site.register(User, UserAdmin)
```

In this code, the `get_list_display` method first checks if the logged-in user is a global admin. If they are, it includes the `contact_info` field in the list display. If they're not a global admin, it checks if they have a role assignment with the role name "ProjectAdmin". If they do, it includes the `contact_info` field in the list display. Otherwise, it excludes the `contact_info` field.

ethanstrominger: The detail for django admin should show contact info only if either user is admin or logged in user has a role assignment record for a project where the RoleAssignment.role.name = "ProjectAdmin" and the applicable project matches a role assignment for the displayed user.

GitHub Copilot: To implement this, you can override the `get_fieldsets` method in your `UserAdmin` class to dynamically include the `contact_info` field based on the logged-in user's role assignments. Here's how you might do it:

```python
# admin.py
from django.contrib import admin
from .models import User, RoleAssignment
from .utils import get_filtered_users

class UserAdmin(admin.ModelAdmin):
    list_display = ('name', 'contact_info', 'is_admin')

    def get_queryset(self, request):
        return get_filtered_users(request.user)

    def get_list_display(self, request):
        if request.user.is_admin:
            return ('name', 'contact_info', 'is_admin')
        else:
            user_projects = RoleAssignment.objects.filter(user=request.user, role__name='ProjectAdmin').values_list('project', flat=True)
            if user_projects:
                return ('name', 'contact_info', 'is_admin')
            else:
                return ('name', 'is_admin')

    def get_fieldsets(self, request, obj=None):
        if request.user.is_admin:
            return [(None, {'fields': ['name', 'contact_info', 'is_admin']})]
        else:
            user_projects = RoleAssignment.objects.filter(user=request.user, role__name='ProjectAdmin').values_list('project', flat=True)
            if obj.roleassignment_set.filter(project__in=user_projects).exists():
                return [(None, {'fields': ['name', 'contact_info', 'is_admin']})]
            else:
                return [(None, {'fields': ['name', 'is_admin']})]

admin.site.register(User, UserAdmin)
```

In this code, the `get_fieldsets` method first checks if the logged-in user is a global admin. If they are, it includes the `contact_info` field in the fieldsets. If they're not a global admin, it checks if they have a role assignment with the role name "ProjectAdmin" for a project that the user being displayed is also assigned to. If they do, it includes the `contact_info` field in the fieldsets. Otherwise, it excludes the `contact_info` field.

ethanstrominger: Can you show all the code you specified above below, with useful comments and an explanation?

GitHub Copilot: Sure, here's the complete code with comments and explanations:

1. **models.py**: This file defines the data models for your application.

```python
# models.py
from django.db import models

# Define the PracticeArea model
class PracticeArea(models.Model):
    name = models.CharField(max_length=200)

# Define the Project model, which has a foreign key to PracticeArea
class Project(models.Model):
    name = models.CharField(max_length=200)
    practice_area = models.ForeignKey(PracticeArea, on_delete=models.CASCADE)

# Define the User model, which includes basic user information and a flag for admin users
class User(models.Model):
    name = models.CharField(max_length=200)
    contact_info = models.CharField(max_length=200)
    is_admin = models.BooleanField(default=False)

# Define the Role model
class Role(models.Model):
    name = models.CharField(max_length=200)

# Define the RoleAssignment model, which links users, projects, and roles
class RoleAssignment(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    project = models.ForeignKey(Project, on_delete=models.CASCADE)
    role = models.ForeignKey(Role, on_delete=models.CASCADE)
```

2. **utils.py**: This file contains a utility function for filtering users based on the requester's role and project assignments.

```python
# utils.py
from .models import User, RoleAssignment

# This function takes a user and returns a filtered queryset of users based on the user's role and project assignments
def get_filtered_users(user):
    if user.is_admin:
        return User.objects.all()
    else:
        user_projects = RoleAssignment.objects.filter(user=user).values_list('project', flat=True)
        return User.objects.filter(roleassignment__project__in=user_projects)
```

3. **serializers.py**: This file defines the serializers for your data models.

```python
# serializers.py
from rest_framework import serializers
from .models import User, RoleAssignment

# Define a serializer for the RoleAssignment model
class RoleAssignmentSerializer(serializers.ModelSerializer):
    class Meta:
        model = RoleAssignment
        fields = ['user', 'project', 'role']

# Define a serializer for the User model that includes basic user information and role assignments
class BasicUserSerializer(serializers.ModelSerializer):
    roleassignment_set = RoleAssignmentSerializer(many=True)

    class Meta:
        model = User
        fields = ['name', 'roleassignment_set']

# Define a serializer for the User model that includes basic user information, contact info, and role assignments
class ContactUserSerializer(serializers.ModelSerializer):
    roleassignment_set = RoleAssignmentSerializer(many=True)

    class Meta:
        model = User
        fields = ['name', 'contact_info', 'roleassignment_set']
```

4. **views.py**: This file defines the views for your API.

```python
# views.py
from rest_framework import viewsets
from .serializers import BasicUserSerializer, ContactUserSerializer
from .utils import get_filtered_users

# Define a viewset for basic user data
class BasicUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = BasicUserSerializer

    def get_queryset(self):
        return get_filtered_users(self.request.user)

# Define a viewset for user contact data
class ContactUserViewSet(viewsets.ReadOnlyModelViewSet):
    serializer_class = ContactUserSerializer

    def get_queryset(self):
        return get_filtered_users(self.request.user)
```

5. **urls.py**: This file defines the URLs for your API.

```python
# urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import BasicUserViewSet, ContactUserViewSet

# Create a router and register the viewsets with it
router = DefaultRouter()
router.register(r'users/basic', BasicUserViewSet, basename='basicuser')
router.register(r'users/contact', ContactUserViewSet, basename='contactuser')

# Include the router's URLs in the urlpatterns
urlpatterns = [
    path('', include(router.urls)),
]
```

6. **admin.py**: This file defines the admin interface for your application.

```python
# admin.py
from django.contrib import admin
from .models import User, RoleAssignment
from .utils import get_filtered_users

# Define an admin interface for the User model
class UserAdmin(admin.ModelAdmin):
    list_display = ('name', 'contact_info', 'is_admin')

    def get_queryset(self, request):
        return get_filtered_users(request.user)

    def get_list_display(self, request):
        if request.user.is_admin:
            return ('name', 'contact_info', 'is_admin')
        else:
            user_projects = RoleAssignment.objects.filter(user=request.user, role__name='ProjectAdmin').values_list('project', flat=True)
            if user_projects:
                return ('name', 'contact_info', 'is_admin')
            else:
                return ('name', 'is_admin')

    def get_fieldsets(self, request, obj=None):
        if request.user.is_admin:
            return [(None, {'fields

</details>
</details>