Environment: Windows
Action: Creating revision for a package!

```
Traceback:
File "C:\Python27\lib\site-packages\django\core\handlers\base.py" in get_response
  111.                         response = callback(request, *callback_args, **callback_kwargs)
File "D:\Code\projects\SciPyCentral\scipy_central\submission\views.py" in new_or_edit_submission
  594.                                                     commit=commit)
File "D:\Code\projects\SciPyCentral\scipy_central\submission\views.py" in create_or_edit_submission_revision
  336.                     os.rename(src, dst)

Exception Type: WindowsError at /item/new/
Exception Value: [Error 5] Access is denied
```
