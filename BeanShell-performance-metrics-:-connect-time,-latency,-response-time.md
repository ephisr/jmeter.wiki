### Latency is a difference between time when request was sent and time when response has started to be received.
### Response time (= Sample time = Load time = Elapsed time) is a difference between time when request was sent and time when response has been fully received.
### So Response time always >= latency.
### The larger file is, the larger difference between response time and latency will be.

```
import org.apache.jmeter.services.FileServer;
import java.net.URL;
import java.io.FileOutputStream;


requestUrl = ctx.getCurrentSampler().toString().replace("Query Data:","").replace("\n","");

if (requestUrl.contains("BeanShellSampler")) {
	log.info("Not printing results because this is a BeanShellSampler");
}

else {


tenant = vars.get("which-tenant");

comment = ctx.getCurrentSampler().getComment();
	
method = ctx.getCurrentSampler().getMethod();

connect = prev.getConnectTime();

latency = prev.getLatency();

endTime = prev.getEndTime();

responseTime = prev.getTime();

bytes = prev.getBytesAsLong();


URL url = new URL(requestUrl);

requestUrl = url.toString();


String resultsPath = (vars.get("baseDirectory"));


String code = prev.getResponseCode(); 
String message = prev.getResponseMessage();

OutputStream f = new FileOutputStream(resultsPath +  "results.txt",true);
PrintStream p = new PrintStream(f);
this.interpreter.setOut(p);

print("Tenant : " + tenant +"\n");
print(requestUrl );
print("Response code : "  + code );
print("Message : "  + message);
print("Connect time: " + connect);
print("Latency : " + latency);
print("Response time : " + responseTime);
print("Bytes : " + bytes + "\n");


p.close();
f.close();

}
```
