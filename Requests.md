# This page is for showing currently supported and unsupported requests
1. See [requests.py](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/develop/backend/waldur/logic/requests.py)@develop for latest requests and [requests.py](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/backend/waldur/logic/requests.py)@master for currently supported requests in CD.  
2. See [requests.yml](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/develop/backend/waldur/corpus/requests.yml)@develop ~~and [requests.yml](https://raw.githubusercontent.com/WaldurChatbot/Waldur-Chatbot/master/backend/waldur/logic/requests.yml)@master~~ for current training data.
## Informational requests
### List providers in organisation X  
NAME = 'get_services_by_organisation'  
use case = [UC-4](../wiki/Use-cases#uc-4)  
class name = GetServicesByOrganisationRequest  
parameters = 'organisation'  

### List providers in project X, organisation Y  
NAME = 'get_services_by_project_and_organisation'  
use case = [UC-11](../wiki/Use-cases#uc-11)  
class name = GetServicesByProjectAndOrganisationRequest  
parameters = {'project', 'organisation'}  

### List projects by organisations  
NAME = 'get_projects'  
use case = [UC-3](../wiki/Use-cases#uc-3)  
class name = GetProjectsRequest  
parameters = None  

### List all virtual machines
NAME = 'get_vms'  
use case = [UC-12](../wiki/Use-cases#uc-12)  
class name = GetVmsRequest  
parameters = hardcoded 'type': 'OpenStack.Instance'  

### List virtual machines in organisation X
NAME = 'get_vms_by_organisation'  
use case = [UC-5](../wiki/Use-cases#uc-5)  
class name = GetVmsByOrganisationRequest  
parameters = 'organisation', hardcoded 'type': 'OpenStack.Instance'  

### List virtual machines in project X, organisation Y
NAME = 'get_vms_by_project_and_organisation'  
use case = [UC-13](../wiki/Use-cases#uc-13)  
class name = GetVmsByProjectAndOrganisationRequest  
parameters = {'project', 'organisation'}, hardcoded 'type': 'OpenStack.Instance'  

### List organisations
NAME = 'get_organisations'  
use case = [UC-6](../wiki/Use-cases#uc-6)  
class name = GetOrganisationsRequest  
parameters = None  

### Show expenses of organisation with a chart
NAME = 'get_totalcosts'  
use case = [UC-7](../wiki/Use-cases#uc-7)  
class name = GetTotalCostGraphRequest  
parameters = 'organisation', hardcoded 'cycle': 'last 4 months', 'currency': 'eur'  

### List team members in organisation X
NAME = 'get_team_of_organisation'  
use case = [UC-8](../wiki/Use-cases#uc-8)  
class name = GetTeamOfOrganisationRequest  
parameters = 'organisation'  

### What happened in organisation X
NAME = 'get_audit_log_organisation'  
use case = [UC-9](../wiki/Use-cases#uc-9)  
class name = GetAuditLogByOrganisationRequest  
parameters = 'organisation'  

### What happened in project X, organisation Y
NAME = 'get_audit_log_by_project_and_organisation'  
use case = [UC-10](../wiki/Use-cases#uc-10)  
class name = GetAuditLogByProjectAndOrganisationRequest  
parameters = {'project', 'organisation'}  

### What happened in project X
NAME = 'get_audit_log_by_project'  
use case = [UC-20](../wiki/Use-cases#uc-20)  
class name = GetAuditLogByProjectRequest  
parameters = 'project'  

### Help
NAME = 'get_help'  
use case = [UC-14](../wiki/Use-cases#uc-14)  
class name = GetHelpRequest  
parameters = None  

### List private clouds
NAME = 'get_private_clouds'  
use case = [UC-15](../wiki/Use-cases#uc-15)  
class name = GetPrivateCloudsRequest  
parameters = hardcoded 'type': 'OpenStack.Tenant'  

### List private clouds in organisation X
NAME = 'get_private_clouds_by_organisation'  
use case = [UC-16](../wiki/Use-cases#uc-16)  
class name = GetPrivateCloudsByOrganisationRequest  
parameters = 'organisation', hardcoded 'type': 'OpenStack.Tenant'  

### List private clouds in project X, organisation Y
NAME = 'get_private_clouds_by_project_and_organisation'  
use case = [UC-17](../wiki/Use-cases#uc-17)  
class name = GetPrivateCloudsByProjectAndOrganisationRequest  
parameters = {'project', 'organisation'}, hardcoded 'type': 'OpenStack.Tenant'  

### Information about virtual machine
NAME = 'get_vm_info'  
use case = [UC-21](../wiki/Use-cases#uc-21)  
class name = GetVmInfoRequest  
parameters = 'virtual machine'  

## Actions

### Create a VPC from provider X in project Y, organisation Y 
NAME = 'create_vpc'  
use case = [UC-18](../wiki/Use-cases#uc-18)  
class name = ?  
parameters = ??? - Implement {'provider', 'project', 'organisation', 'ram', 'cores', 'space'} - if project name is unique, default 'organisation': None

### Create a virtual machine
NAME = 'create_vm'  
use case = [UC-19](../wiki/Use-cases#uc-19)  
class name = CreateVMRequest  
parameters = os and space and...??? - Implement {'ip_type', 'cloud_type', 'cloud_name', 'project', 'organisation', 'ram', 'cores', 'space'} - if project name is unique, default 'organisation': None  

