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

##### Service Method Names #####
1. Each service method will always be created inside a region of a feature