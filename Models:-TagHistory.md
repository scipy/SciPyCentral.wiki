Tracks history of the tag associated with a submission

* ``submission``: the ``ForeignKey`` to the submission which is being modified
* ``person``: a ``ForeignKey`` to the person (usually the original author of the submission) making a change
* ``datetime``: when the change must submitted to the site
* ``tag``: a ``ForeignKey`` reference to the [[Models: Tag]] 
* ``action``: a ``Boolean`` field where ``True`` implies the tag was added and ``False`` indicates its removal.
