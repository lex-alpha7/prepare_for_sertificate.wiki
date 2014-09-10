## Клиентская часть
```java
function newXMLHttpRequest() {
	var xmlreq = false;
	if (window.XMLHttpRequest) {
		xmlreq = new XMLHttpRequest();
	} else if (window.ActiveXObject) {
		try {
			xmlreq = new ActiveXObject("Msxml2.XMLHTTP");
		} catch (e1) {
			try {
				xmlreq = new ActiveXObject("Microsoft.XMLHTTP");
			} catch (e2) {}
		}
	}
	return xmlreq;
}

function addNote(itemCode) {
	var req = newXMLHttpRequest();
	var handlerFunction = getReadyStateHandler(req);
	req.onreadystatechange = handlerFunction;
	req.open("POST", "AddNote", true);
	req.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
	req.send("action=add&item="+itemCode);
}

function getReadyStateHandler(xmlHttpRequest) {  
	return function() {  
		if (xmlHttpRequest.readyState == 4) {  
			if (xmlHttpRequest.status == 200) {  
				alert("Http " + xmlHttpRequest.responseText);
			} else {  
				alert("Http error " + xmlHttpRequest.status + ":" + xmlHttpRequest.statusText);  
			}  
		}  
	};  
}  
```
## Серверная часть
```java
/**
 * @see HttpServlet#doPost(HttpServletRequest request, HttpServletResponse response)
 */
protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	note.setAuthor("Tester");
	note.setNote("It is a test");
	note.setDateTime("25.08.2013");
	ByteArrayOutputStream baos = new ByteArrayOutputStream();
	XMLEncoder xmlEncoder = new XMLEncoder(baos);
	xmlEncoder.writeObject(note);
	xmlEncoder.close();
	String xml = baos.toString();
	response.getWriter().write(xml);
}
```