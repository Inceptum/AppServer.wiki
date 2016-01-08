### Cluster
* Raft based cluster (configuration, instances management)
* Gossip based instance state (started/stopped) sharing

### Configuration
* Store as git repository (depends on raft clustering)
* Live configs (some way to be notified on configuration change for hosted application components would be definitely useful)

### Management UI
* Extract manageent ui to hosted application
* Manage all nodes (depends on raft clustering)
* Refactor SPA. Usability is weak... some better layout ( https://almsaeedstudio.com/  other options: http://dizyne.net/free-bootstrap-admin-templates/ http://devoops.me/themes/devoops2/ http://stackoverflow.com/questions/20301864/open-source-admin-theme-for-twitter-bootstrap),  may be migrate to other js frameworks)
* Authentication (Both for UI and API)
* Instance peroformance monitoring (cpu, memory, I/O)

### Packaging 
* Support [Packet](https://fsprojects.github.io/Paket/) as application/dependencies source
