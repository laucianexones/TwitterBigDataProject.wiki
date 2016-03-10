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


