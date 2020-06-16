# Minimum Viable Product - First Release

The following describes what we define as an MVP (Minimum Viable Product) for our first release which is due in December 2020. 

The main purposes of defining this are that it will help us:
* Ensure that we deliver a working service by the set deadline
* Minimize distractions that may move critical tasks to later dates
* Deliver our service early, so that it can be exercised by our test users, and we may discover possible usability issues. Early beta-testing feedback may alter further tasks and goals.
* Decide on a critical path, meaning a set of tasks that will lead to our MVP. Anything not on our critical path can still be a target that we want to achieve, but can be considered an enhancement to the MVP, rather than a task that is required for us to deliver the basic working service.

By defining an MVP for our service, we need to make sure we separate what we "want" and what we "need" it do be able to do. 

Our plan for the final service ideally will be much more than what we define as minimal, but the path to get there will start with working on building the minimal, and then iteratively adding functionality and features, both user-facing and service supporting ones. 

We define our MVP as a working service, that is reliable, usable, properly engineered and documented, and easy to redeploy. 

## MVP Definition:
Our MVP is a operational, reasonably scalable and stable Spark cluster with a Zeppelin User interface connected to it, that allows users to utilize our cluster resources to access and query GAIA data using notebooks. 

### User Interface Features:
 
The following describes the type of actions a user will be able to take when using our service:
* Register
* Log in using OAUTH or service-specific credentials
* Spawn a "base/minimal" Spark + Zeppelin service. (This will be done using a custom Service portal)
* Book a Spark + Zeppelin service of a specific shape+size for a timeframe (using a calendar like interface)
* Select from existing set of example notebooks, that demonstrate how to access and explore Gaia data using PySpark 
* Run Python / PySpark / Spark notebooks that access Gaia data and visualize results 
* Download query data (csv, ..)


**Non-Functional Features**
* All standard features that you get with a Zeppelin install (latest version) will be available:
* Our service will provide a set of Python libraries that are to be determined (i.e. pandas, hdbscan, matplotlib)
* Base image will be available to all users without booking. Available != Guaranteed.
* If there are no resources available, notification will be shown to user to let them know that "You are currently Queue position: 15", or alternatively simply a friendly message saying that there are no available resources.
* Reserved services are guaranteed for the given timeframe. (With exceptions of service failure, which should happen gracefully)



Here we expand on some of the non-functional requirements for our MVP such as storage, performance and scalability:

### Persistent Storage:
User Notebooks will be stored permanently (unless deleted) in a persistent data store to be determined. Intermediate data that is produced when running individual cells in Zeppelin will be temporarily stored for a given amount of time. When cleared, the service will clear and reset the notebook status so that we avoid any issues with missing intermediate Spark/Zeppelin data. 

### Scalability:
It will be able to support concurrent Spark jobs from multiple users by a resource booking system, or queue, or potentially a combination of the two, i.e. allow any user to run a query on a minimal resource allocation (i.e. small cluster), but also allow registered users to book resources for a given timeframe. If the service fails it should fail gracefully, for example in the case of no available resources, this information should be displayed to the user in a friendly manner.

### Performance
The performance of our service will depend on each particular Spark job, but we will define a set of example notebooks as benchmark tests, with maximum runtime values for each, and will expect the production service to run all queries below this max value, regardless of the number of concurrent users.


### Data:
We will be storing and providing access to GAIA EDR3 and GAIA DR2. Access to this data will be reasonably fast, dependent on the types of queries and the selection criteria.


### 

...tbc