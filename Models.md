*These are the Django models that will be used by the SciPy Central site*

**Person (user account)**

The user is only required to specify their ``username`` and ``email`` address. All other information is automatically captured or optional, with reasonable defaults. We will subclass Django's ``django.contrib.auth`` class for user authentication, which handles passwords in a properly salted and encrypted manner.

* ``username``: any username. We don't want to deal with first name/last name issues that are different across countries.
* ``email``: user's email address. ``unique`` in database
* ``validated``: email address, i.e. user's identity has been verified by a challenge/response email
* ``is_active``: Django field: set to False to disable user, rather then deleting all their info. This is to keep their previous contributions from disappearing. We can also completely delete user and all their contributions.
* ``affiliation``: company, university, personal, *etc*
* ``country``: where the user is based
* ``profile``: a one-line profile about yourself
* ``picture``: user uploaded image, or obtained via `http://en.gravatar.com/site/implement/images/python/ Gravatar`_
* ``URI``: a user-provided URL to their own site or affiliated company
* ``n_views``: number of times the user's profile has been viewed
* ``interests``: a list of tags/subject areas that describes the user's interests
* ``last_login``: datetime of last sign in
* ``date_joined``: datetime of account creation
* ``openid_uri``: user's optional OpenID URI
* ``is_superuser``: Django field: user has all permissions (default=``False``)
* ``is_staff``: Django field: user can access the backend admin site (default=``False``)
* ``ranking``: an integer ranking (ala StackOverflow)
* ``contactable_via_site``: user allows being contacted via website by other registered users (default=``True``)
* ``allow_user_to_email``: allow/disallow user to send emails via the site (default=``True``); used to stop abusive users

**Submission**

* ``title``: user-provided submission title
* ``slug``: auto-created slug field [*unique field*]
* ``submission_type``: see [[Submission types]] for more details
* ``author``: a ``ForeignKey`` to a ``Person`` instance
* ``license``: a choice field. See [[Licensing]] for more details.
* ``description``: a user-provided description of the submission
* ``screenshot``: user uploaded image
* ``n_downloads``: for code snippets and packages
* ``n_views``: number of full-page views of this submission
* ``n_revisions``: number of revisions to submission
* ``cloned_from``: a ``ForeignKey`` to a ``Submission`` instance, by default this is ``None``
* ``history``: keep track of the date-time, update message and user that made changes to the submission
