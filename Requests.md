# This page is for showing currently supported requests
1. See [requests.py](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/develop/backend/waldur/logic/requests.py)@develop for latest requests ~~and [requests.py](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/backend/waldur/logic/requests.py)@master for currently supported requests in CD~~.  
2. See [requests.yml](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/develop/backend/waldur/corpus/requests.yml)@develop ~~and [requests.yml](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/backend/waldur/logic/requests.yml)@master~~ for current training data.
## Requests
### Get services  
ID = 1  
NAME = 'get_services'  
class name = GetServicesRequest  
parameters = Implement 'entity': {'project', 'organisation', 'all'}  

### Get projects  
ID = 2  
NAME = 'get_projects'  
class name = GetProjectsRequest  
parameters = Implement 'entity': {'organisation', 'all'}   

### Get virtual machines
ID = 3  
NAME = 'get_vms'  
class name = GetVmsRequest  
parameters = Implement 'entity': {'project', 'organisation', 'all'}  

### Get organisations
ID = 4  
NAME = 'get_organisations'  
class name = GetOrganisationsRequest  
parameters = None  

### Get total cost graph
ID = 5  
NAME = 'get_totalcosts'  
class name = GetTotalCostGraphRequest  
parameters = Implement {'cycle': {'total', 'monthly', 'annually'}, 'entity': {'project', 'organisation', 'all'}}  

### Get team members
ID = ?  
NAME = 'get_team'  
class name = ?  
parameters = Implement 'group': {'organisation', 'team'}   

### Get audit log
ID = ?  
NAME = 'get_audit_log'  
class name = ?  
parameters = Implement 'entity': {'project', 'organisation'}  

### Create a virtual machine
ID = ?  
NAME = 'create_vm'  
class name = ?  
parameters = Implement {'public_ip', 'cloud_name', ~~'cloud_type',~~ 'ram', 'cores', 'space'}  

