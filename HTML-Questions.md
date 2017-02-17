#### HTML Interview questions

1. Html 5 API List
	* Geolocation
	* Drag/Drop
	* Local Storage - (Difference between session and local storage)
	* App Cache
	* Web Workers
	* SSE (Server Sent Events)

#### Geolocation
```javascript
function getLocation() {
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(showPosition);
    } else {
        console.log("Geolocation is not supported by this browser.");
    }
}
function showPosition(position) {
    console.log( position.coords.latitude, position.coords.longitude);
}
getLocation();
```

#### Watching Current Position in Geolocation
```javascript
function getLocation() {
    if (navigator.geolocation) {
	navigator.geolocation.watchPosition(showPosition);
    } else {
	 console.log("Geolocation is not supported by this browser.");
    }
}
function showPosition(position) {
	console.log( position.coords.latitude, position.coords.longitude);
}
getLocation();
```

#### New HTML5 Elements

#### Sudo Classes
| Selector | Example | Example Description |
| -------- | :-----: | :-----------------: |
| :active	|a:active	| Selects the active link|

#### Sudo Elements

1. ::after
2. ::before
3. ::first-letter
4. ::first-line
5. ::selection
