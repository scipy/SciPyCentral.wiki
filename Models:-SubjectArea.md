Syntax: ``field``: description. *Help text shown on website*

## SubjectArea

Subject areas are the highest level of categorization, while [[Models: Tag]] instances (tags) are at a lower level. Subject areas get higher weight in search results. Subject areas are assigned by the submitter and can be updated by the community.

* ``area``: subject area (preferably in Title Case, a couple of words)
* ``description``: a longer description of the area (not sure if we will use this, but it could be useful)
* ``picture``: we can should use icons next to the subject area label
* ``tags``: a ``ManyToMany`` field, pointing to the various [[Models: Tag]] instances