### 1. Internet Connectivity Polling Thread

- This strategy uses a Java thread that implements a polling strategy to check internet connectivity periodically. It uses a while loop to continuously check for internet connection status, updating UI components accordingly. It employs a sleep duration between each check to avoid excessive resource consumption

- Implemented by: 

    - Kotlin : _Daniel Felipe Vargas_

- Images: 

![WhatsApp Image 2024-04-23 at 3 10 27 PM](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/6c146d2a-47b1-4a07-af1f-c2fc57bbadff)
![WhatsApp Image 2024-04-23 at 3 11 49 PM](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/42fd56d0-a8ed-4997-a289-fb270285623a)

### 2. Campus Location retrieval Coroutines

- This strategy implements a coroutine-based ViewModel that utilizes Kotlin coroutines with viewModelScope to execute asynchronous tasks for fetching and updating JSON data (containing the campus relevant locations). It employs Dispatchers.IO for network and disk I/O operations, ensuring they don't block the main thread. The async function is used to perform concurrent tasks asynchronously, returning results as pairs of JSON data and associated messages with the result of the operation.

- Implemented by: 

    - Kotlin : _Daniel Felipe Vargas_

- Images: 

![WhatsApp Image 2024-04-23 at 3 25 44 PM](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/fff9f86c-90ef-4474-8efc-b872fb2adf40)
