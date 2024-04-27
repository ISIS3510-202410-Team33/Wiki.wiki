### 1. User preferences stored in RAM cache

- When we fetch the "user preferences" of the user from a network request, we first check if they already exist in RAM. When we fetch them we save the preferences in local storage files but also in RAM cache. This allows us to quickly recover the user's preferences when we need them in other activities of the application, since these are in volatile memory, which is RAM. Note that it is important to make this use of RAM in order to keep the application responsive and optimized for a good user experience. Finally, it is important to remember that by "user preferences" we refer to the information from the user in our external storage, where we store the user's most visited sites, the best rated campus locations, among other things.

- Implemented by: 

    - Kotlin: _Juan Esteban Coronel_ in _UserPreferencesViewModel.kt_


### 2. User data

- An attempt was made to cache the user profile data in order to prevent constant backend requests each time the user went into the "Profile" menu. Nonetheless, due to issues with the remote requests, this caching strategy is unavailable, although parts of the SharedPreferences used for this purpose are functional.

- Implemented by:
    - Kotlin: _Álvaro Bacca_ in _ProfileModel.kt_