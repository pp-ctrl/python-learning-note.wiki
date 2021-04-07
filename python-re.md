import re
msg = '<html><h1>abc</h1></html>'
result = re.match(r'<([0-9a-zA-Z]+)><([0-9a-zA-Z]+)>(.+)</\2></\1>$',msg)
#result = re.match(r'<(0-9a-zA-Z]+)><(0-9a-zA-Z]+)>(.+)</(0-9a-zA-Z]+></\1>$',msg)
print(result.group(1),result.group(2),result.group(3))