Person (user account)
----------------------

All fields are optional, except those marked as ``required``.

* ``username`` [``required``]: any username. We don't want to deal with first name/last name issues that are different across countries.
* ``email`` [``required``]: user's email address. ``unique`` in database
* ``validated`` [``required``]: email address, i.e. user's identity has been verified by a challenge/response email
* ``affiliation``: company, university, personal, *etc*
* ``country``: where the user is based
* ``picture``: user uploaded image, or obtained via http://en.gravatar.com/site/implement/images/python/
* ``n_views``: number of times the user's profile has been viewed
* ``interests``: a list of tags/subject areas that describes the user's interests
