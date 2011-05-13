Tracks thumbs up or down history of a submission. 

* ``submission``: a ``ForeignKey`` to the [[Models: Submission]] that's being modified
* ``person``: a ``ForeignKey`` to the [[Models: Person]] making the vote change (if logged in, else it is None)
* ``comment``: a ``ForeignKey`` to the [[Models: Comment]] being voted on
* ``datetime``: when the vote occurred submitted to the site
* ``IP_address``: the originating IP address; only tracked for unauthenticated users to prevent abuse
* ``user_agent``: browser user agent requesting the change; only tracked for unauthenticated users to prevent abuse
* ``vote``: a ``Boolean`` field where ``True`` implies "thumbs up" and ``False`` is a thumbs down

We prevent abuse from anonymous users by only allowing ``n`` votes per 24 hour period from each IP number and user agent. Further votes will just silently fail. Registered users may vote ``nn`` times per 24 hour period. If we include a reputation system later, then perhaps the number of thumbs up/down is a function of your reputation.