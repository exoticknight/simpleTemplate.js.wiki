在 advanced 版本中，filter 是一个非常有用的功能。
```javascript
data = {
  str: 'string',
  mutilline: 'first\nsecond',
  hr: '<hr>',
  num: 4,
  bool: true,
  arr: [1, 2, 3],
  obj: { name: 'object' }
}
```
|Filter|例子|输出|
|----------|-----------|-----------|
|==|{=data.str \| == "string"}|true|
|!=|{=data.str \| != "string"}|false|
|>|{=data.num \| > 5}|false|
|<|{=data.num \| < 5}|true|
|>=|{=data.num \| >= 5}|false|
|<=|{=data.num \| >= 5}|true|
|not|{=data.bool \| not}|false|
|where|{=data.obj \| where "name"}|object|
|length|{=data.arr \| length}<br>{=data.str \| length}|3<br>6|
|first|{=data.arr \| first}<br>{=data.str \| first}|1<br>s|
|last|{=data.arr \| last}<br>{=data.str \| last}|3<br>g|
|slice|{=data.arr \| slice 1}<br>{=data.str \| slice 2 -1}|[2,3]<br>rin|
|prepend|{=data.str \| prepend "new "}|new string|
|append|{=data.str \| append "s"}|strings|
|push|{=data.arr \| push 4}|[1,2,3,4]|
|join|{=data.arr \| join "/"}|1/2/3|
|plus|{=data.num \| plus 1}|5|
|minus|{=data.num \| minus 1}|3|
|times|{=data.num \| times 2}|8|
|divided_by|{=data.num \| divided_by 2}|2|
|modulo|{=data.num \| modulo 3}|1|
|replace|{=data.str \| replace "s" "S"}|String|
|time|{=data \| time}<br>{=data \| time "yyyy-MM-dd hh:mm:ss""}|Sat Jan 17 2015 16:00:04 GMT+0800 (China Standard Time)<br>2015-01-17 16:00:04|
|newline_to_br|{=data.mutilline \| newline_to_br}|first&lt;br&gt;second|
|html_escape|{=data.hr \| html_escape}|\&lt;hr\&gt;|