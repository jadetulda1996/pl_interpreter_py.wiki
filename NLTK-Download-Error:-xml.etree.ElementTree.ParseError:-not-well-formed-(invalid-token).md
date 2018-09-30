Error:

Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Python\lib\site-packages\nltk\downloader.py", line 670, in download
    for msg in self.incr_download(info_or_id, download_dir, force):
  File "C:\Python\lib\site-packages\nltk\downloader.py", line 540, in incr_download
    try: info = self._info_or_id(info_or_id)
  File "C:\Python\lib\site-packages\nltk\downloader.py", line 514, in _info_or_id
    return self.info(info_or_id)
  File "C:\Python\lib\site-packages\nltk\downloader.py", line 883, in info
    self._update_index()
  File "C:\Python\lib\site-packages\nltk\downloader.py", line 831, in _update_index
    ElementTree.parse(urlopen(self._url)).getroot())
  File "C:\Python\lib\xml\etree\ElementTree.py", line 1197, in parse
    tree.parse(source, parser)
  File "C:\Python\lib\xml\etree\ElementTree.py", line 598, in parse
    self._root = parser._parse_whole(source)
xml.etree.ElementTree.ParseError: not well-formed (invalid token): line 1, column 0

Triggered: This one occurred when using "nltk.download('punkt')" in python

Resolution:
   Manually downloaded the package(punkt) from <a href="https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/tokenizers/punkt.zip">here</a> and extracted the data to "C:/nltk_data/tokenizer/".
  Note: folders from the said location is manually created because I can't download the package using python script.