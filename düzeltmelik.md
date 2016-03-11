# abuk subuk hatalar
* Unicode encode edememe hatası

`
[kerem@leylek TwitterBigDataProject]$ ./streamTimeline.py > data/stream.out_$DATE
Traceback (most recent call last):
  File "./streamTimeline.py", line 20, in <module>
    print 'text : %s' % text
UnicodeEncodeError: 'ascii' codec can't encode characters in position 25-27: ordinal not in range(128)
`

try - except UnicodeEncodeError

***
`
[kerem@leylek TwitterBigDataProject]$ ./searchHashTag.py
Traceback (most recent call last):
  File "./searchHashTag.py", line 7, in <module>
    tweets = getCredentials.api.GetSearch('#YarınAkşam20deKanalDde', count=100)
  File "/usr/lib/python2.7/site-packages/twitter/api.py", line 364, in GetSearch
    json = self._RequestUrl(url, 'GET', data=parameters)
  File "/usr/lib/python2.7/site-packages/twitter/api.py", line 3597, in _RequestUrl
    url = self._BuildUrl(url, extra_params=data)
  File "/usr/lib/python2.7/site-packages/twitter/api.py", line 3446, in _BuildUrl
    extra_query = self._EncodeParameters(extra_params)
  File "/usr/lib/python2.7/site-packages/twitter/api.py", line 3500, in _EncodeParameters
    return urllib.urlencode(dict([(k, self._Encode(v)) for k, v in parameters.items() if v is not None]))
  File "/usr/lib/python2.7/site-packages/twitter/api.py", line 3482, in _Encode
    return unicode(s).encode('utf-8')
UnicodeDecodeError: 'ascii' codec can't decode byte 0xc4 in position 4: ordinal not in range(128)
`

