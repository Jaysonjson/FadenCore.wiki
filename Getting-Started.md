After you have added the FadenCore implementation using the readme, you can use the FadenCores classes.

Make a new class and implement FadenCoreApi (https://github.com/Jaysonjson/FadenCore/blob/main/src/main/java/json/jayson/faden/core/FadenCoreApi.java) or implement this interface into your Main class

Add 
```json
"fadencore": [
   "com.example.YourEntryClass"
]
```
inside the entrypoints datum of your fabric.mod.json which makes it look like this in the end
```json
"entrypoints": {
	"main": [
           "com.example.YourMod"
	],
	"client": [
	   "com.example.YourModClient"
	],
	"fadencore": [
	   "com.example.YourEntryClass"
	]
},
```

