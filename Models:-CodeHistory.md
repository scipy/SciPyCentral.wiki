Tracks history of a code submission

* ``submission``: the ``ForeignKey`` to the submission which is being modified
* ``person``: a ``ForeignKey`` to the person (usually the original author of the submission) making a change
* ``datetime``: when the change must submitted to the site
* ``message``: the required DVCS commit message entered by the ``person`` (255 character limit) 
* ``hash``: the commit hash from the DVCS (if it was a recommit of code or a package)

Code changes could be tracked via the DVCS used, but ``reference`` submissions (i.e. code links, publications and links to documentation) don't fall nicely into this mould. 
