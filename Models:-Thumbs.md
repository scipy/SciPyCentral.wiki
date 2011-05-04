Tracks thumbs up or down history of a submission. 

* ``submission``: the ``ForeignKey`` to the submission which is being modified
* ``person``: a ``ForeignKey`` to the person (usually the original author of the submission) making a change (if logged in)
* ``datetime``: when the change must submitted to the site
* ``IP_address``: the originating IP address; only tracked for unauthenticated users (to prevent abuse)
* ``user_agent``: browser user agent requesting the change; only tracked for unauthenticated users (to prevent abuse)
* ``action``: a ``Boolean`` field where ``True`` implies "thumbs up" and ``False`` is a thumbs down

We prevent abuse from anonymous users by only allowing 3 votes per 24 hour period. Further votes will just silently fail.