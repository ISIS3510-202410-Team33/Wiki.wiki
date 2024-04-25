### 1. User preferences storaged in RAM cache

- When we fetch the user preferences of the user from a network request, we first check if they already exist in RAM. When we fetch them we save the preferences in local storage files but also in RAM cache. This allows us to quickly recover the user's preferences when we need them in other activities of the application, since these are in volatile memory, which is RAM. Note that it is important to make this use of RAM in order to keep the application responsive and optimized for a good user experience. Finally, it is important to remember that by user preferences we refer to the information in our external storage where we store the user's most visited sites, the best rated ones, among other things.

- Implemented by: 

    - Kotlin: _Juan Esteban Coronel_ in _UserPreferencesViewModel.kt_