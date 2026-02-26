<HTML>
<head>
<title>Simple Calculator</title>
</head>
<body>
  <center>
<form name="cal" >
<table border=2 bgcolor="#0F062E" >
<tr>
<td colspan="4" > <input type="text" name="display"><br></td>
</tr>
<tr align="center">
<td colspan="2"><input type="button" value="AC" onclick="cal.display.value=''"></td>
<td><input type="button" value="%" onclick="cal.display.value+='%'"></td>
<td><input type="button" value="/" onclick="cal.display.value+='/'"></td>
</tr>
<tr align="center">
<td> <input type="button" value="7" onclick="cal.display.value+='7'"> </td>
<td> <input type="button" value="8" onclick="cal.display.value+='8'"></td>
<td><input type="button" value="9" onclick="cal.display.value+='9'"></td>
<td><input type="button" value="*" onclick="cal.display.value+='*'"></td>
</tr>
<tr align="center" height="100%">
<td><input type="button" value="4" onclick="cal.display.value+='4'"></td>
  <td><input type="button" value="5" onclick="cal.display.value+='5'"></td>
<td> <input type="button" value="6" onclick="cal.display.value+='6'"></td>
<td><input type="button" value="-" onclick="cal.display.value+='-'"></td>
</tr>
<tr align="center">
<td> <input type="button" value="1" onclick="cal.display.value+='1'"></td>
<td><input type="button" value="2" onclick="cal.display.value+='2'"></td>
<td> <input type="button" value="3" onclick="cal.display.value+='3'"></td>
<td><input type="button" value="+" onclick="cal.display.value+='+'"></td>
</tr>
<tr align="center">
<td><input type="button" value="0" onclick="cal.display.value+='0'"></td>
<td><input type="button" value="." onclick="cal.display.value+='.'"></td>
<td> <input type="button" value="C" onclick="cal.display.value = cal.display.value.slice(0,-1)"></td>
<td><input type="button" value="=" onclick="cal.display.value=eval(cal.display.value)"></td>
</tr>
</center>
</body>
</html>
