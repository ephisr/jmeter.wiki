``` groovy
// get two arrays
VerticalID = vars.get("VerticalID")
vertical_id = vars.get("vertical_id")

// groovy array conversion
def testArray = vertical_id.split() as String[]
def addVertical = VerticalID.split() as String[]

// append one array to the other
testArray += addVertical

vars.put("randArray",Arrays.toString(testArray))

println (" testing ")
println testArray

```