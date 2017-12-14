## Example of a multipart/form-data JMeter POST:

### HTTP Header Manager:
```
Accept	*/*
Content-Type	multipart/form-data; boundary=------------------------jm888
Expect	100-continue
User-Agent	jmeter/3.3
```
### HTTP Request:

* **uncheck the following:**
```
Redirect Automatically
Follow Redirects
User KeepAlive
Use multipart/form-data for POST
Browser-compatible headers
```
* Select **Body Data** tab
* sample of Body Data:

```
------------------------jm888
Content-Disposition: form-data; name="microsvc"
Content-Type: application/json

{
	"orgId": 1,
	"ResourceId": "0032ade8-cd59-45b6-8fff-299a63442474",
	"StatusId": "00d8ff46-c688-47cb-85a2-8edfaa1db9a2",
	"TypeId": "a972697e-735e-11e7-8cf7-a6006ad3dba0",
	"Id": "2a1773fe-dbb8-4510-b051-32b2ad823ea1"
}
------------------------jm888
Content-Disposition: form-data; name="payload"; filename="1349.xml"
Content-Type: application/xml

${__FileToString(C:\\jmeterData\\sourceData\\1349.xml,,)}
------------------------jm888--
```