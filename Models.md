Person (user account)
----------------------

The user is only required to specify their ``username`` and ``email`` address. All other information is automatically captured or optional. We will subclass Django's ``django.contrib.auth`` class for user authentication, which handles passwords in a properly salted and encrypted manner.

* ``username``: any username. We don't want to deal with first name/last name issues that are different across countries.
* ``email``: user's email address. ``unique`` in database
* ``validated``: email address, i.e. user's identity has been verified by a challenge/response email
* ``is_active``: Django field: set to False to disable user, rather then deleting all their info. This is to keep their previous contributions from disappearing. We can also completely delete user and all their contributions.
* ``affiliation``: company, university, personal, *etc*
* ``country``: where the user is based
* ``picture``: user uploaded image, or obtained via http://en.gravatar.com/site/implement/images/python/
* ``n_views``: number of times the user's profile has been viewed
* ``interests``: a list of tags/subject areas that describes the user's interests
* ``last_login ``: datetime of last sign in
* ``date_joined ``: datetime of account creation
* ``openid_uri``: user's optional OpenID URI
* ``is_superuser``: Django field: user has all permissions
* ``is_staff``: user can access the backend admin site