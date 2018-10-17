#### [Returning a JSON Response from a Servlet](https://www.baeldung.com/servlet-json-response)

json - converstion servlet has to create json object and send it with header.

```java
response.setContentType("application/json");
response.setCharacterEncoding("UTF-8");

PrintWriter out = response.getWriter();

Employee employee = new Employee(1, "Karan", "IT", 5000);
String employeeJsonString = this.gson.toJson(employee);
out.print(employeeJsonString);
out.flush();

// Spring uses Servlet concept @RequestMapping(value = "/path", method = RequestMethod.POST )
// SB : {"no":"1","name":"yash","domain":"github"}
JSONObject jObj = new JSONObject(sb.toString());
out.print(jObj);
```
spring responsed back direclty json from pojo class
```java
@GetMapping(value="/person/{id}/", 
			params="format=json",
			produces=MediaType.APPLICATION_JSON_VALUE)
public ResponseEntity<Person> getPerson(@PathVariable Integer id){
	Person person = personMapRepository.findPerson(id);
	return ResponseEntity.ok(person);
}
```

----