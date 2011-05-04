Tracks history of a submission

* ``submission``: the ``ForeignKey`` to the submission which is being modified
* ``person``: a ``ForeignKey`` to the person (usually the original author of the submission) making a change
* ``datetime``: when the change must submitted to the site
* ``IP_address``: the originating IP address
* ``user_agent``: browser user agent requesting the change
* ``message``: the required DVCS commit message entered by the ``person`` (255 character limit) 
* ``hash``: the commit hash from the DVCS (if it was a recommit of code or a package)
* ``referral_type``: a ``choice`` describing what is being changed. ``tag`` or ``subject`` or ``submission`` (cloning/forking)
* ``referral_item``: the actual item being changed. A string containing the primary key of the item; we then have to look up that item.

Code changes could be tracked via the DVCS used, but ``reference`` submissions (i.e. code links, publications and links to documentation) don't fall nicely into this mould. 

Note that the ``referral_type`` and ``referral_item`` should/could be a ``ForeignKey``. However, Django requires we specify the ``ForeignKey``, and we envision tracking the history of several 

Also, we use this model to track changes to the tagging.