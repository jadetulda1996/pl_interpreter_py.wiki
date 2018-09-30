Error:
<code>
Internal Server Error: /interpreter/
Traceback (most recent call last):
  File "C:\Python\lib\site-packages\django\core\handlers\exception.py", line 34, in inner
    response = get_response(request)
  File "C:\Python\lib\site-packages\django\core\handlers\base.py", line 126, in _get_response
    response = self.process_exception_by_middleware(e, request)
  File "C:\Python\lib\site-packages\django\core\handlers\base.py", line 124, in _get_response
    response = wrapped_callback(request, *callback_args, **callback_kwargs)
  File "C:\Users\Tuldz\Desktop\Django Projects\Interpreter\pl_interpreter_py\WebApp\views.py", line 12, in interpreter
    tokens = api.cfpl_tokenize(message)
  File "C:\Users\Tuldz\Desktop\Django Projects\Interpreter\pl_interpreter_py\WebApp\api.py", line 2, in cfpl_tokenize
    from nltk.tokenize import word_tokenize
ModuleNotFoundError: No module named 'nltk'
</code>

Additional info:

<code>
def cfpl_tokenize(msg):
	from nltk.tokenize import word_tokenize      --->>> 'nltk.tokenize' from where will be imported ?
	tokens = word_tokenize(msg)
	return tokens
</code>
<br><br><br>
<p>
Resolution:
   Download '<code>nltk</code>' package from: <a href="https://www.nltk.org/install.html">here</a>
</p>