# Objective
The analytics pipeline is a solution meant to encapsulate the analytics engine process in order to answer most business questions. 

# Proposed model
The proposed architecture for this software aims at solving, not only the present business questions, but also new ones that may arise. Moreover, the design considers quality attributes such as modularity, extensibility, securability and availability, to name a few. However, in the creation of the pipeline, we concluded that is was an overkill given the short number of business questions to be answered and the ease of use of some of the tools included in the designs. Thus, the implemented pipeline for this sprint is much simpler than what was planned. Nonetheless, the architectural proposal remains as a possible implementation given more demanding requirements.

## Context Model
![Context Model](https://github.com/ISIS3510-202410-Team33/Wiki/blob/main/Sprint2/AE-Context-Mod.jpeg)
In order to answer the proposed business questions, the Analytics Pipeline must use various data sources. These were chosen based on the VD Map's data sources. It is worth noting that Apple services were included, though these are out of scope for the project at hand. These interactions are considered solely as expansion suggestions. Regarding the interactions, the three main data source interactions come from the App Stores, the Mobile App(s) and the business' databases.

## Components model
![Components Model](https://github.com/ISIS3510-202410-Team33/Wiki/blob/main/Sprint2/AE-Component-Mod.jpeg)
This diagram expands on the context model, discarding the hypothetical Apple interactions in favour of visual simplicity. Regarding the components of the Analytics Engine, the first key choice was the use of Firebase Crashlytics, Firebase Analytics and a custom pipeline. This was made for the following reasons: first, the Firebase tools offer a full pipe solution, from data collection up to presentation; second, both Crashlytics and Analytics can handle questions of types 1, and 3 and 4, respectively, better than any custom solution given the time and experience we have with the alternative; third, in case business questions could not be solved by the former, a custom pipeline was created. Furthermore, the custom pipe suggests the use of certain software solutions (most belonging to Apache) as we consider them fit for the task.
### Design patterns
* **Chain of responsibility**: the idea of separating the analytic process into a 5-step pipeline where different components do different, ordered tasks aligns with this pattern.
* **ETL**: the pipeline is mean to process in batch, thus, archtecture pattern suits it.
* **Adapter**: in order to accept various data sources, these must be converted to a common format which is writable in the shared storage. Thus, the ingester and transformer serves as an adapter.

## Deployment model
![Deployment Model](https://github.com/ISIS3510-202410-Team33/Wiki/blob/main/Sprint2/AE-Deployment-Mod.jpeg)
Requiring specific hardwarse specifics to be understood, ths deploymnt diagram supposes the most complex scenario. Therefore, the ideal, Apache-based case is assumes in order to explain the pipeline, including its protocols, default ports and suitable OS installations.
### Design patterns
* **Clusters**: both for availability (of key subsystems) and performance (on file systems), this solution pattern adds robustness to the engine.

# Implemented model
Thanks to the fact that 5/6 business questions for this sprint could be answered by the all-in-one Firebase solutions, the custom pipeline implementation was reduced to a Django project with variou apps acting as components and using shared memory as shared storage. It's far from proposed, but complexity-wise it's good enough. 