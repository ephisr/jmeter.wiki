``` groovy

responseData=SampleResult.getResponseDataAsString().replace(" ","")
sampleLabel=SampleResult.getSampleLabel()
expectedResponse=vars.get("expectedResponse_pin_reset")


if (responseData.contains(expectedResponse)) {
log.info("Request : " + "\"" + sampleLabel + "\" ran SUCESSFULLY.")
	
}
else {
	vars.put("exit_code","1")
	SampleResult.setSuccessful(false)
	SampleResult.setResponseMessage("FAILED")
	//SampleResult.setResponseData("Test FAILED because the response was not success:true")
	SampleResult.setResponseCode("1000")
	log.info("Request : " + "\"" + sampleLabel + "\"")
	log.info(responseData)
	log.info("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!")
	log.error("Test FAILED because the response was not the expected " + expectedResponse + " for request : " + "\"" + sampleLabel + "\"")
	log.info("but was : " + "\"" + responseData + "\"")
	log.info("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!")
	IsSuccess=false
	SampleResult.setStopTestNow(false)
}


long expectedDuration = Long.parseLong(vars.get("duration"))
long actualDuration = prev.getTime()

if (actualDuration > expectedDuration) {
    vars.put("exit_code","1")
    prev.setSuccessful(false)
    log.info("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!")
    log.error(sampleLabel + " request took longer than " + expectedDuration + " miliseconds")
    log.info("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!")
}

```