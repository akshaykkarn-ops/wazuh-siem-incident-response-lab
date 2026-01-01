## Wazuh SIEM Architecture

The Wazuh SIEM was deployed in an all-in-one configuration on an Ubuntu virtual machine.

### Core Components
- **Wazuh Manager:** Processes events and evaluates detection rules
- **Wazuh Indexer:** Stores and indexes security events
- **Wazuh Dashboard:** Visualizes alerts and security telemetry
- **Wazuh Agent:** Installed on Windows 11 for endpoint monitoring

### Log Flow
Windows 11 Endpoint  
→ Wazuh Agent  
→ Wazuh Manager  
→ Wazuh Indexer  
→ Wazuh Dashboard

This architecture enables centralized visibility and correlation of endpoint security events.
