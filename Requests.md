# This page is for showing currently supported and unsupported requests
1. See [requests.py](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/develop/backend/waldur/logic/requests.py)@develop for latest requests and [requests.py](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/backend/waldur/logic/requests.py)@master for currently supported requests in CD.  
2. See [requests.yml](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/develop/backend/waldur/corpus/requests.yml)@develop ~~and [requests.yml](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/backend/waldur/logic/requests.yml)@master~~ for current training data.
## Informational requests
### List providers in organisation X  
ID = 1  
NAME = 'get_services'  
class name = GetServicesRequest  
parameters = Implement 'organisation'  

### List providers in project X, organisation Y  
ID = ?  
NAME = 'get_services_project'  
class name = ?  
parameters = Implement {'project', 'organisation'} - if project name is unique, default 'organisation': None  

### List projects by organisations  
ID = 2  
NAME = 'get_projects'  
class name = GetProjectsRequest  
parameters = None  

### List all virtual machines
ID = 3  
NAME = 'get_vms'  
class name = GetVmsRequest  
parameters = ~Implement 'type'~ None, hardcoded 'type': 'OpenStack.Instance'  

### List virtual machines in organisation X
ID = ?  
NAME = 'get_vms_organisation'  
class name = ?  
parameters = Implement {~'type',~ 'organisation'}, hardcoded 'type': 'OpenStack.Instance'  

### List virtual machines in project X, organisation Y
ID = ?  
NAME = 'get_vms_project'  
class name = ?  
parameters = Implement {~'type',~ 'project', 'organisation'} - if project name is unique, default 'organisation': None, hardcoded 'type': 'OpenStack.Instance'  

### List organisations
ID = 4  
NAME = 'get_organisations'  
class name = GetOrganisationsRequest  
parameters = None  

### Show expenses of organisation with a chart
ID = 5  
NAME = 'get_totalcosts'  
class name = GetTotalCostGraphRequest  
parameters = Implement {'cycle': {'total', 'monthly', 'annually'}, 'organisation'} - default 'cycle': 'annually'  

### List team members in organisation X
ID = ?  
NAME = 'get_team'  
class name = ?  
parameters = Implement 'organisation'  

### What happened in organisation X
ID = ?  
NAME = 'get_audit_log_organisation'  
class name = ?  
parameters = Implement 'organisation'  

### What happened in project X, organisation Y
ID = ?  
NAME = 'get_audit_log_project'  
class name = ?  
parameters = Implement {'project', 'organisation'} - if project name is unique, default 'organisation': None  

### Help
ID = ?  
NAME = 'get_help'  
class name = ?  
parameters = None  

### List private clouds
ID = ?  
NAME = 'get_private_clouds'  
class name = ?  
parameters = ~Implement 'type'~ None, hardcoded 'type': 'OpenStack.Tenant'  

### List private clouds in organisation X
ID = ?  
NAME = 'get_private_clouds_organisation'  
class name = ?  
parameters = Implement {~'type',~ 'organisation'}, hardcoded 'type': 'OpenStack.Tenant'  

### List private clouds in project X, organisation Y
ID = ?  
NAME = 'get_private_clouds_project'  
class name = ?  
parameters = Implement {~'type',~ 'project', 'organisation'} - if project name is unique, default 'organisation': None, hardcoded 'type': 'OpenStack.Tenant'  

## Actions

### Create a VPC from provider X in project Y, organisation Y 
ID = ?  
NAME = 'create_vpc'  
class name = ?  
parameters = Implement {'provider', 'project', 'organisation', 'ram', 'cores', 'space'} - if project name is unique, default 'organisation': None

### Create a virtual machine
ID = ?  
NAME = 'create_vm'  
class name = ?  
parameters = Implement {'ip_type', 'cloud_type', 'cloud_name', 'project', 'organisation', 'ram', 'cores', 'space'} - if project name is unique, default 'organisation': None  

