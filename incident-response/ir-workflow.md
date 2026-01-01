## Incident Response Workflow

The incident response process followed the NIST SP 800-61 lifecycle.

### 1. Preparation
- Wazuh SIEM deployed
- Windows endpoint monitored
- Baseline activity understood

### 2. Identification
- Authentication anomalies detected via SIEM alerts

### 3. Containment
- Activity monitored for escalation or lateral movement

### 4. Eradication
- Not required (no compromise identified)

### 5. Recovery
- System stability maintained

### 6. Lessons Learned
- Authentication failures require contextual analysis
- Monitoring before blocking reduces false positives
