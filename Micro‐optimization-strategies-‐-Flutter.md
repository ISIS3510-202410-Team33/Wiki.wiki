# Pool of strategies

The optimisation strategies described below are based on the performance of the various functionalities of each screen. A comparison is made between the performance before the optimisations and after the modifications have been made. Also, regarding the data collected on GPU rendering, and according to Flutter's official notation, a frame is considered irregular if it takes more than ~16 ms to complete (for 60 FPS devices).

## Log in screen 
The following image corresponds to the performance analysis that is obtained when the application paints the screen for the first time:

![first_time_performance](https://github.com/ISIS3510-202410-Team33/Wiki/assets/78177466/ee9457cf-50c4-4949-81ca-c71af5dc8476)

As It can be seen, when the application first loads the screen there are performance issues during widget rendering, more specifically during shader compilation in the build of Login View. Therefore the following changes were made to the code: 

### 1. Optimization with const and efficient use of MediaQuery: 

const was used to define immutable widgets, improving performance. In addition, instead of repeatedly calling MediaQuery.of(context), its result was stored in a variable to avoid redundant calculations.


- **Code before**

``` dart 

  Widget build(BuildContext context) {

    SystemChrome.setPreferredOrientations([
      DeviceOrientation.portraitUp,
      DeviceOrientation.portraitDown,
    ]);
    return Container(
        decoration: const BoxDecoration(


```

- **Code After**

``` dart 

  Widget build(BuildContext context) {

    final double phoneHeight = MediaQuery.of(context).size.height;
    final double phoneWidth = MediaQuery.of(context).size.width;

    SystemChrome.setPreferredOrientations([
      DeviceOrientation.portraitUp,
      DeviceOrientation.portraitDown,
    ]);
    return Container(
        decoration: const BoxDecoration(

// ...All calls to MediaQuery have been redefined.

```
By performing the performance tests again, a significant improvement has been observed that keeps response times below the established threshold. However, it is important to note that further work is needed to further reduce this gap.

![last_time_performance](https://github.com/ISIS3510-202410-Team33/Wiki/assets/78177466/7380d4b3-ad4d-407a-ab1c-b1291dd12a0c)

## Main menu screen 

The following image corresponds to the performance analysis that is obtained when the application paints the screen for the first time 



## Notifications screen 
### 1. Elimination of the print in _find Recommended Location:

**Explanation:**
The firstLocationModel check is done before calling setState to avoid unnecessary calls.

**Before:**
```dart
print("Recommended list: ${_viewModel.recommendedList}");
```

**After:**
```dart
El print fue eliminado para limpiar el código
```

### 2. Simplified conditional on _find Recommended Location:

**Explanation:**
The firstLocationModel check is done before calling setState to avoid unnecessary calls.

**Before:**
```dart
setState(() {
  if (firstLocationModel != null){
    _recommendedLocationName = firstLocationModel.name;
  } 
});
```

**After:**
```dart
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
```dart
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
```dart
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
```dart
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
```dart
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

