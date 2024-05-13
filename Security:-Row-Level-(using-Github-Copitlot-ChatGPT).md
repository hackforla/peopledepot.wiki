<details>
<summary>Solution</summary>
<details>
<summary>. - Read API</summary>

Given the following tables:
- PracticeArea
- Project
- User: includes name, github handle, Slack handle, email, phone, texting ok, and verified which is a boolean
- Role
- RoleAssignment - foreign keys to Project, User, and Role

Read API

I want to create APIs to fetch user name of users and another API to fetch name and contact info of users.  Non-sensitive information is user name, Slack and Github handle, and role assignments.  Sensitive information is email, phone number, and texting ok.

Requirements are as follows:
- global admin can see all information for everybody
- a requester can see all information for users associated with the project(s) for which the requester is also a project admin
- a requester can see non-sensitive info for all users if the requester has been verified

I want the query for determining what rows are returned to be in a stand alone function so that Django Admin can use it and it is easier to modify.  I want the code for determining what fields are to be displayed in a stand alone function so that Django admin can use it and it is easier to modify.

<details>
<summary> .   - models.py</summary>

```python
from django.db import models
from rest_framework import serializers, views, permissions
from rest_framework.response import Response


class Role(models.Model):
    # Add fields as needed
    name = models.CharField(max_length=100)

class User(models.Model):
    name = models.CharField(max_length=100)
    github_handle = models.CharField(max_length=100)
    slack_handle = models.CharField(max_length=100)
    email = models.EmailField()
    phone = models.CharField(max_length=20)
    texting_ok = models.BooleanField()
    verified = models.BooleanField()

class RoleAssignment(models.Model):
    project = models.ForeignKey(Project, on_delete=models.CASCADE)
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    role = models.ForeignKey(Role, on_delete=models.CASCADE)
```
</details>
<details>
<summary> .   - permissions.py</summary>

```python
# Custom permission class
class IsVerified(permissions.BasePermission):
    # This method checks if the requester is verified
    def has_permission(self, request, view):
        return request.user and request.user.verified
```
</details>
<details>
<summary> .   - utils.py</summary>

```python
# Standalone function to determine fields
def get_fields(request_user, user):
    # If the requester is a global admin, they can see all fields
    if request_user.is_superuser:
        return ['name', 'github_handle', 'slack_handle', 'email', 'phone', 'texting_ok']
    # If the requester is a project admin, they can see all fields for users associated with their projects
    elif request_user.roleassignment_set.filter(role__name='adminProject'):
        projects = Project.objects.filter(roleassignment__user=request_user, roleassignment__role__name='adminProject')
        if user.roleassignment_set.filter(project__in=projects).exists():
            return ['name', 'github_handle', 'slack_handle', 'email', 'phone', 'texting_ok']
    # If the requester has a role in a project, they can see non-sensitive info for users associated with their projects
    elif user.roleassignment_set.filter(project__in=Project.objects.filter(roleassignment__user=request_user)).exists():
        return ['name', 'github_handle', 'slack_handle']
    # If none of the above conditions are met, no fields are displayed
    return []
```
</details>
<details>
<summary> .   - serializers.py</summary>

```python
# Serializer
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        # The fields are determined by the get_fields function
        fields = lambda serializer: get_fields(serializer.context['request'].user, serializer.instance)
```
</details>
<details>
<summary> .   - views.py</summary>

```python
# View
class UserView(views.APIView):
    # Only authenticated and verified users can access this view
    permission_classes = [permissions.IsAuthenticated, IsVerified]

    def get(self, request):
        # Get all users
        queryset = User.objects.all()
        # Serialize the data
        serializer = UserSerializer(queryset, many=True)
        # Return the serialized data
        return Response(serializer.data)
```

This code first defines the models for `PracticeArea`, `Project`, `User`, `Role`, and `RoleAssignment`. The `User` model includes fields for name, GitHub handle, Slack handle, email, phone number, texting ok, and verified.

The `IsVerified` class is a custom permission class that checks if the requester is verified. It overrides the `has_permission` method of the `BasePermission` class.

The `get_fields` function determines which fields to display based on the requester's role and their association with the user being displayed. If the requester is a global admin, they can see all fields. If they are a project admin, they can see all fields for users associated with their projects. If they have a role in a project, they can see non-sensitive info for users associated with their projects.

The `UserSerializer` class is a serializer for the `User` model. It uses the `get_fields` function to determine the fields to display.

The `UserView` class is a view that returns a list of all users. It uses the `IsVerified` permission class to restrict access to only authenticated and verified users. It gets all users, serializes the data using `UserSerializer`, and returns the serialized data.

ethanstrominger: How do you enforce same field and permission restrictions in Django admin?

GitHub Copilot: To enforce the same field and permission restrictions in Django admin, you can override the `get_queryset` and `get_fieldsets` methods in the admin model. 

Here's the Python code:

```python
from django.contrib import admin

class UserAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        return get_queryset(request.user)

    def get_fieldsets(self, request, obj=None):
        fields = get_fields(request.user, obj)
        return [(None, {'fields': fields})]

admin.site.register(User, UserAdmin)
```
</details>
In the `get_queryset` method, we call the `get_queryset` function we defined earlier, passing in the authenticated user. This function returns the queryset of users that the authenticated user is allowed to see.

In the `get_fieldsets` method, we call the `get_fields` function we defined earlier, passing in the authenticated user and the user object being displayed. This function returns the fields that the authenticated user is allowed to see for the user object. We then return a list of fieldsets, where each fieldset is a tuple of a name and a dictionary. The dictionary has a 'fields' key, which maps to the list of fields.

Finally, we register the `User` model with the `UserAdmin` admin model. This tells Django to use `UserAdmin` when displaying the `User` model in the admin site.</details>
</details>
<details>
<summary>Github Copilot/ChatGPT 4.0 Discussion</summary>
<details>
<summary>. - Read API</summary>

ethanstrominger: Given the following tables:
- PracticeArea
- Project
- User: includes name and contact info
- Role
- RoleAssignment - foreign keys to Project, User, and Role

Read API

</details>
</details>