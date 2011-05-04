Tracks history of a submission

* ``submission``: the ``ForeignKey`` to the submission which is being modified
* ``person``: a ``ForeignKey`` to the person (usually the original author of the submission) making a change
* ``datetime``: when the change must submitted to the site
* ``message``: a commit message entered by the ``person`` (255 character limit)
* ``hash``: the commit hash

We could track all of this via the DVCS used, but code link and publication submissions don't fall nicely into this mould. Also, database lookups of the history can be cached, whereas lookups to the server could be time-consuming.