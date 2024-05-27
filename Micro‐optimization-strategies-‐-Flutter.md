# First pool of strategies

The optimisation strategies described below are based on the performance of the various functionalities of each screen. A comparison is made between the performance before the optimisations and after the modifications have been made. Also, regarding the data collected on GPU rendering, and according to Flutter's official notation, a frame is considered irregular if it takes more than ~16 ms to complete (for 60 FPS devices).

## Log in screen 
The following image corresponds to the performance analysis that is obtained when the application paints the screen for the first time 

## Main menu screen 
The following image corresponds to the performance analysis that is obtained when the application paints the screen for the first time 


## Locations screen 
## Profile screen 
## Notifications screen 
### 1. Elimination of the print in _find Recommended Location:

**Explanation:**
The firstLocationModel check is done before calling setState to avoid unnecessary calls.

**Before:**
```flutter
print("Recommended list: ${_viewModel.recommendedList}");
```

**After:**
```flutter
El print fue eliminado para limpiar el código
```

### 2. Simplified conditional on _find Recommended Location:

**Explanation:**
The firstLocationModel check is done before calling setState to avoid unnecessary calls.

**Before:**
```flutter
setState(() {
  if (firstLocationModel != null){
    _recommendedLocationName = firstLocationModel.name;
  } 
});
```

**After:**
```kotlin
if (firstLocationModel != null) {
  setState(() {
    _recommendedLocationName = firstLocationModel.name;
  });
}
```

### 3. Error handling in _launchURL and specified return type:

**Explanation:**
The return type was changed to Future<void> to indicate that the function is asynchronous and can have an await call.

**Before:**
```flutter
void _launchURL() async {
  if (_recommendedLocationName != null) {
    final url = Uri.https('campusinfo.uniandes.edu.co', "/es/recursos/edificios/bloqueml/");
    if (await canLaunchUrl(url)) {
      await launchUrl(url);
    } else {
      throw 'Could not launch $url';
    }
  }
}
```

**After:**
```flutter
Future<void> _launchURL() async {
  if (_recommendedLocationName != null) {
    final url = Uri.https('campusinfo.uniandes.edu.co', "/es/recursos/edificios/bloqueml/");
    if (await canLaunchUrl(url)) {
      await launchUrl(url);
    } else {
      throw 'Could not launch $url';
    }
  }
}
```
### 4. Simplification of GestureDetector in the build:

**Explanation:**
I simplified the onTap syntax and used EdgeInsets.symmetric instead of EdgeInsets.only.

**Before:**
```flutter
GestureDetector(
  onTap: _hasConnection ? () {
    _launchURL();
  } : null,
  child: Padding(
    padding: const EdgeInsets.only(left: 20, right: 20),
    child: _recommendedLocationName != null
      ? Column(
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            Text(
              'Hello! We recommend you to visit the building $_recommendedLocationName',
              style: const TextStyle(
                fontSize: 20,
                fontWeight: FontWeight.bold,
                overflow: TextOverflow.ellipsis
              ),
            ),
            const SizedBox(height: 5),
            const Text(
              'Clic here for more information',
              style: TextStyle(
                fontSize: 16,
                color: Colors.blue,
                overflow: TextOverflow.ellipsis
              ),
            ),
          ],
        )
      : const Text('There are no recomendations at this moment'), 
  ),
)
```

**After:**
```flutter
GestureDetector(
  onTap: _hasConnection ? _launchURL : null,
  child: Padding(
    padding: const EdgeInsets.symmetric(horizontal: 20),
    child: _recommendedLocationName != null
      ? Column(
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            Text(
              'Hello! We recommend you to visit the building $_recommendedLocationName',
              style: const TextStyle(
                fontSize: 20,
                fontWeight: FontWeight.bold,
                overflow: TextOverflow.ellipsis,
              ),
            ),
            const SizedBox(height: 5),
            const Text(
              'Click here for more information',
              style: TextStyle(
                fontSize: 16,
                color: Colors.blue,
                overflow: TextOverflow.ellipsis,
              ),
            ),
          ],
        )
      : const Text('There are no recommendations at this moment'),
  ),
)
```

