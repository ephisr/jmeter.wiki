# JSON Path Extractor two arrays converted to String Array and manipulated to output new Array:


jp@gc - JSON Path Extractor service_label
* jp@gc - JSON Path Extractor service_label
> $..episodeGroupLists[*].ui.text[*].value

* jp@gc - JSON Path Extractor service_ids
> $..episodeGroupLists[*].link.uri

### JSR223 Sampler valid services only (units)
``` groovy
// strip the path from the service_ids
service_ids_arr = vars.get("service_ids").replaceAll("\\\\/CAREBOOK\\\\/v3\\\\/organizations\\\\/2\\\\/episodes\\\\/services\\\\/","")
//log.info(service_ids_arr)

service_label_arr = vars.get("service_label")
//log.info(service_label_arr)
// convert theArray from JSON Path extractor above to String Array:
String[] service_ids_arr = service_ids_arr.replace("[","").replace("]","").replaceAll("\"","").split(",")
String[] service_label_arr = service_label_arr.replace("[","").replace("]","").replaceAll("\"","").split(",")
valid_units = ["CSU", "ICU", "MU", "SCU", "SUA"]
def newList = []

for ( int x = 0 ; x < service_label_arr.length ; x++ ) {

	log.info(service_label_arr[x])
	// create new array of service_ids only belonging to the valid_units above
	
	if (valid_units.contains(service_label_arr[x])) {newList << ("\"" + service_ids_arr[x] + "\"")}
	// if you need to filter out some units (service labels) then uncomment above

	
	// if you don't filter out the units use this below
	// newList << ("\"" + service_ids_arr[x] + "\"")
}

vars.put("service_ids1",newList.toString())

```