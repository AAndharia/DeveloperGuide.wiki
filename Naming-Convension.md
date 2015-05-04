This documents describes how to define names of various variables, database tables, entities, class names, method names, etc. etc.

##### Tables Names #####
1. Table name is always singular - Example - User, Task, Project etc.

##### Table to Entity Name #####
1. Each database table will require to be accessed sometimes in code. We refer it as entity at that time. Table name and entity name always remain same.

##### Repository Name #####
1. Each repository will be pointing to one and only one entity. 
2. Variable name for repository will be \<EntityName\>Repo - Example UserRepo, ProjectRepo

##### Module Name #####
1. Each project is first divided into multiple modules.  Example - Project Management, Permissions, Task Management
1. We give each module a shorthand name to be used in code. Example - ProjectMgmt, Permissions, TaskMgmt
1. Everywhere where we have to refer module name we'll refer shorthand name - \<ModuleName\>

##### Service Name #####
1. One service is created for one module. Any code related to that module will go in this service file only.
2. Class & File name for the service will be \<ModuleName\> & \<ModuleName\>.cs respectively. Example - ProjectMgmt & ProjectMgmt.cs

##### Feature Name #####
1. Each module will have many features. Example - Task List, Task Detail, Task Activity etc.
2. We define and give each feature a shorthand name -/<Feature>/ - Example TaskList, TaskDetail, TaskActivity

##### Region In Service For Features #####
1. Inside service we create one region for each feature

##### View Model Names #####
1. Viewmodel is abstract of Single or Multiple entity
2. Each view model has its own purpose and it is named accordingly - UserInfo, UserAddress, UserProfile, TaskDetail, TaskListItem
3. We create one file with the name of module and put all view models used in that module inside that file. 

##### Service Method Names #####
1. Each service method will always be created inside a region of a feature
1. Method that selects only one object
 1. Get Single Record from Single Entity Without Any Filter - Get\<Entity\> - Example - GetUser
 1. Get Single Record from Single Entity With Filter By Single Parameter - Get\<Entity\>By\<Parameter Field Name\> - Example - GetUserByEmail
 1. Get Single Record from Single Entity With Filter By Multiple Parameters - Get\<Entity\>\<By\>\<Logical Name Of Para, VM Of Para\> + Optional \<For,To\>\<Logical Purpose\> - Example - GetUserByCredentials, GetUserByGroupInfoForLogin
 1. Get Single Record from Mixed Entities Without Any Filter - Get\<VM\>\<For,To\>\<Logical Name, Purpose\> - Example - GetUserInfo
 1. Get Single Record from Mixed Entities With Filter By Single Parameter - Get\<VM\>By\<Parameter Field Name\> - Example - GetUserInfoById
 1. Get Single Record from Mixed Entities With Filter By Multiple Parameters - Get\<VM\>\<By\>\<Local Name Of Para, VM Of Para\> + Optional \<For,To\>\<Logical Purpose\>- Example - GetUserInfoByCredentials, GetUserInfoByGroupInfoForLogin
1. Method that selects multiple objects or say list
 1. Get List Of Records from Single Entity Without Any Filter - List\<Entity\>s - Example - ListUsers
 1. Get List Of Records from Single Entity With Filter By Single Parameter - List\<Entity\>sBy\<Parameter Field Name\> - Example - ListUsersByName
 1. Get List Of Records from Single Entity With Filter By Multiple Parameters - List\<Entity\>s\<By\>\<Logical Name Of Para, VM Of Para\> + Optional \<For,To\>\<Logical Purpose\> - Example - ListUsersByNameForSearchEmployee
 1. Get List Of Records from Mixed Entities Without Any Filter - List\<VM\>\<For,To\>\<Logical Name, Purpose\> - Example - ListUserInfo
 1. Get List Of Records from Mixed Entities With Filter By Single Parameter  - List\<VM\>By\<Parameter Field Name\> - Example - ListUserInfoByName
 1. Get List Of Records from Mixed Entities With Filter By Multiple Parameters  - List\<VM\>By\<Parameter Field Name\> - Example - ListUsersByNameForSearchEmployee
1. Add records
 1. Add Single Record In Single Table - Add\<Entity\> - Example - AddUser
 1. Add Multiple Records In Single Table - Add\<Entity\>s - Example - AddUsers
1. Update records
 1. Update Fields In Some Table or Multiple Tables - Modify<Logical Name Of Group of fields to be modified>\<By\>\<Logical Name Of Para, VM Of Para\> + Optional \<For,To\>\<Logical Purpose\> 
1. Other - Logicalname clearly indicating purpose of the method

##### Controller Name #####
1. We will create one controller per module
2. Controller file name and class name will be same - \<ModuleName\>Controller.cs
3. We'll have regions based on features in the module
4. Route prefix for the controller will be some more meaningful name. Example - ProjectMgmtController - projects. This will be decided by project leader.

##### Action Method Names #####
1. Action method names will be similar to its equivalent service method name
2. Action method routes will be meaningful for URL - ProjectMgmtController -> AddProject - /projects/add/