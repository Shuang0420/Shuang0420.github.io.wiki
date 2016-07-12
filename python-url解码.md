'''
import urllib
rawurl = "%E6%B2%B3%E6%BA%90"
url = urllib.unquote(rawurl)
print url


>>> import urllib
>>> urllib.quote("河源")
'%E6%B2%B3%E6%BA%90
'''