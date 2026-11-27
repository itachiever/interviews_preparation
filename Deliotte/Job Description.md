
# JOB DESCRIPTION – DevSecOps & Application Security Engineer

| Sr. No | Position Name | Position ID |
|---|---|---|
| 1 | DevSecOps & Application Security Engineer<br>3-5 years of experience | |

## Position Summary

The DevSecOps & Application Security Engineer will provide a central, hands-on security engineering and assurance capability across Quadwave’s engineering portfolio, operating across multiple project teams rather than being embedded within a single delivery team.

The role will be responsible for establishing and enabling appropriate DevSecOps and application-security controls with project teams, transitioning routine execution and remediation ownership to the respective engineering teams, and continuously monitoring, assessing and advising on application, API, dependency, container, cloud, Infrastructure-as-Code (IaC) and production security.

The individual will act as a central technical security specialist, providing independent challenge, vulnerability assessment, security assurance and escalation across Quadwave’s engineering portfolio.

## Responsibilities

### Roles & Responsibilities

### 1. DevSecOps & Application Security Enablement

- Work with Solution Architects, Developers, DevOps Engineers and project teams to establish appropriate security controls for new and existing applications.
- Define and enable appropriate security checks across the SDLC, including:
  - Static Application Security Testing (SAST)
  - Dynamic Application Security Testing (DAST)
  - Software Composition Analysis (SCA)
  - Secrets scanning
  - Container/image scanning
  - Infrastructure-as-Code security scanning
- Support the initial integration and configuration of security tools within CI/CD pipelines.
- Establish appropriate automated security gates, vulnerability thresholds and reporting mechanisms.
- Enable project engineering teams to take ownership of routine execution, maintenance and remediation once controls are established.
- Periodically validate that established security controls continue to operate effectively.

### 2. Continuous Security Monitoring & Assurance

- Maintain continuous visibility of the security posture of applications and supporting infrastructure across Quadwave’s engineering portfolio.
- Monitor security findings relating to:
  - Application source code
  - Open-source and third-party dependencies
  - APIs
  - Secrets and credentials
  - Containers and images
  - Infrastructure as Code
  - Cloud configurations
  - Production environments
- Monitor newly disclosed vulnerabilities and CVEs that may affect applications already running in production.
- Identify security-control failures, bypasses, overdue remediation and unresolved Critical/High vulnerabilities.
- Maintain project-level and portfolio-level visibility of vulnerabilities and remediation status.
- Provide independent security assurance and highlight material security risks to engineering and delivery leadership.

### 3. Vulnerability Management & Technical Security Advisory

- Review and technically validate significant findings generated through SAST, DAST, SCA, container, cloud and IaC security tools.
- Analyse CVEs, CVSS severity, exploitability, attack surface and actual application/business exposure.
- Differentiate genuine vulnerabilities from false positives and appropriately prioritise remediation.
- Provide practical remediation guidance to engineering teams.
- Track Critical and High-risk vulnerabilities through their remediation lifecycle.
- Independently validate significant fixes and reopen findings where remediation is insufficient.
- Escalate overdue or material security risks through the agreed Quadwave governance process.
- Review and challenge security exceptions and risk-acceptance requests where required.
- Act as the central technical security escalation point for engineering teams.

### 4. Hands-on Application & API Security Assessment

- Perform risk-based, hands-on security assessments of web applications, APIs and supporting services.
- Conduct SAST, DAST, SCA and vulnerability assessments using automated and manual techniques.
- Perform hands-on application/API penetration testing where appropriate.
- Assess authentication, authorization, access control and role/privilege implementations.
- Identify vulnerabilities including:
  - Injection attacks
  - Cross-Site Scripting (XSS)
  - Broken authentication
  - Broken access control
  - IDOR/BOLA
  - Sensitive-data exposure
  - Security misconfiguration
  - API vulnerabilities
  - Business-logic weaknesses
- Perform secure-code analysis/review where deeper investigation is required.
- Apply OWASP Top 10, OWASP API Security and relevant secure-development principles during assessments.
- Undertake deeper independent assessments for higher-risk applications, significant releases, architecture changes or sensitive customer environments.

### 5. Hands-on Cloud Security Assessment

- Perform hands-on security assessments of cloud environments supporting Quadwave applications.
- Assess security configuration across relevant Microsoft Azure services, including:
  - Microsoft Entra ID
  - Azure RBAC
  - Managed Identities
  - Service Principals
  - Azure Key Vault
  - Azure Storage
  - Virtual Networks and subnets
  - Network Security Groups
  - Azure SQL
  - Azure App Service
  - Azure Kubernetes Service
  - Azure Container Registry
  - Private Endpoints
  - Microsoft Defender for Cloud
  - Azure Policy
- Identify insecure public exposure, excessive privileges, weak identity configurations, network vulnerabilities, insecure storage, inadequate encryption and other cloud-security risks.
- Provide specific remediation guidance and independently verify significant cloud-security fixes.
- Work with project teams to ensure cloud-security controls remain effective after deployment.

### 6. Infrastructure-as-Code Security

- Perform hands-on security assessments of infrastructure definitions including:
  - Terraform
  - Bicep
  - ARM templates
  - Kubernetes manifests
  - Helm configurations
  - Dockerfiles
- Implement and/or support automated IaC security scanning within CI/CD pipelines.
- Identify insecure infrastructure configurations before deployment, including:
  - Public exposure
  - Excessive IAM/RBAC permissions
  - Weak network rules
  - Missing encryption controls
  - Insecure storage configuration
  - Unrestricted ingress/egress
  - Insecure secrets configuration
  - Over-privileged workloads
  - Missing security logging or diagnostics
- Use tools such as Checkov, Trivy, tfsec, Snyk IaC or equivalent.
- Work with DevOps/engineering teams on remediation and verify significant fixes.

### 7. Container & Kubernetes Security

- Assess the security of Docker/container-based applications and Kubernetes/AKS environments.
- Review:
  - Base-image vulnerabilities
  - OS/package vulnerabilities
  - Application dependencies
  - Image hardening
  - Embedded secrets
  - Registry configuration
  - Kubernetes RBAC
  - Service accounts
  - Privileged containers
  - Workload identities
  - Kubernetes secrets
  - Network exposure
  - Pod/workload security
  - Runtime security
- Implement or support container-security scanning using tools such as Trivy, Snyk, Prisma Cloud, Microsoft Defender for Containers or equivalent.
- Advise engineering teams on container and Kubernetes security remediation.

### 8. Secrets, Identity & Credential Security

- Establish and monitor controls for detecting hard-coded or inadvertently exposed:
  - API keys
  - Database credentials
  - Azure client secrets
  - Personal Access Tokens
  - GitHub tokens
  - Certificates
  - Private keys
  - Connection strings
- Enable secrets scanning using appropriate tools such as Gitleaks, GitHub Secret Scanning, TruffleHog or equivalent.
- Review the use of Azure Key Vault, Managed Identity, Workload Identity, Microsoft Entra ID and RBAC.
- Promote least-privilege and passwordless/secretless authentication approaches where technically appropriate.
- Advise teams on credential revocation, rotation, investigation and remediation following exposure.

### 9. CI/CD Security

- Assess CI/CD pipelines from a security perspective across platforms such as Azure DevOps, GitHub Actions, GitLab CI/CD and Jenkins.
- Review:
  - Branch protection
  - Pull-request controls
  - Pipeline identities
  - Service connections
  - Credentials and secrets
  - Pipeline permissions
  - Security-scanning integration
  - Artifact integrity
  - Security gates
  - Production deployment controls
  - Separation of duties
- Work hands-on with DevOps teams during the initial integration of security controls and tooling.
- Identify opportunities to automate security controls and reduce reliance on manual security checks.
- Monitor established controls and identify potential security-control bypasses.

### 10. Production Security & Continuous Monitoring

- Ensure security assessment continues throughout the application lifecycle and does not end at production deployment.
- Continuously assess production application and infrastructure security posture using appropriate security and observability capabilities.
- Monitor sources including:
  - Microsoft Defender for Cloud
  - Microsoft Defender for Containers
  - Azure security recommendations
  - Dependency and CVE notifications
  - Container registry security findings
  - Cloud-configuration findings
  - Application-security findings
  - Relevant Azure Monitor and Log Analytics security telemetry
  - Relevant Microsoft Sentinel security information where available
- Assess newly identified vulnerabilities against deployed applications and determine affected systems, versions, exposure and remediation priority.
- Coordinate with respective project engineering teams to ensure production vulnerabilities are remediated appropriately.
- Independently verify closure of significant production-security vulnerabilities.
- Periodically reassess applications and infrastructure where the threat landscape, application architecture or production configuration changes.

### 11. Threat Modelling & Security Architecture Advisory

- Participate in security reviews for new applications, significant architecture changes and higher-risk solutions.
- Review:
  - Application architecture
  - Data flows
  - Trust boundaries
  - Authentication and authorization models
  - External interfaces
  - Network exposure
  - Sensitive-data handling
  - Inter-service communication
  - Privileged operations
- Identify potential attack paths and security weaknesses during design and architecture stages.
- Provide practical security recommendations to Solution Architects, Developers and DevOps Engineers.
- Challenge designs where security risks have not been sufficiently addressed.

### 12. Security Standards & Secure Engineering Practices

Maintain strong working knowledge of and apply appropriate practices from:

- OWASP Top 10
- OWASP API Security Top 10
- OWASP ASVS
- Secure SDLC
- CVE/CVSS
- Secure coding principles
- Cloud-security best practices
- Container/Kubernetes security practices
- CIS security principles/benchmarks where applicable

The role will support the implementation of Quadwave’s defined security standards and controls rather than being solely responsible for establishing organisation-wide security governance or compliance frameworks.

### 13. AI/LLM Application Security – Desirable

Given Quadwave’s increasing use of AI-enabled applications, experience in AI/LLM security would be advantageous, including:

- Prompt injection
- Indirect prompt injection
- Sensitive-data leakage
- AI API security
- Model/API credential security
- Insecure output handling
- Agent/tool permissions
- RAG/data-access security
- Authorization around AI-enabled applications
- Security logging and monitoring of AI interactions
- OWASP security risks relating to LLM applications

## Ownership Model

### DevSecOps & Application Security Engineer

**SET UP → ENABLE → MONITOR → ASSESS → ADVISE → CHALLENGE → ASSURE → ESCALATE**

### Project Engineering Teams

**EXECUTE → OPERATE → REMEDIATE → MAINTAIN → OWN**

## Primary Skills

- Strong hands-on experience in Application Security and DevSecOps.
- Demonstrable experience with SAST, DAST and SCA.
- Hands-on web application and API security testing experience.
- Experience with tools such as Burp Suite, OWASP ZAP, SonarQube, Semgrep, Snyk, Checkmarx, Veracode, CodeQL or equivalent.
- Strong understanding of OWASP Top 10 and API security vulnerabilities.
- Practical vulnerability-management experience including CVE/CVSS analysis, prioritisation, remediation and retesting.
- Hands-on cloud-security experience, preferably Microsoft Azure.
- Hands-on Infrastructure-as-Code security experience using Terraform/Bicep and associated security-scanning tools.
- Docker and container-security experience.
- Working knowledge of Kubernetes/AKS security.
- CI/CD security experience across Azure DevOps, GitHub Actions, GitLab CI/CD, Jenkins or equivalent.
- Secrets and credential-security knowledge.
- Ability to implement security automation and security gates within CI/CD pipelines.
- Ability to independently assess vulnerabilities and distinguish genuine risk from scanner-generated noise.
- Strong Linux and scripting capability, preferably Python, PowerShell and/or Bash.
- Ability to work across multiple project teams simultaneously.
- Strong communication skills with the ability to explain security issues and remediation clearly to developers, DevOps engineers, architects and delivery stakeholders.

## Secondary Skills

- Microsoft Defender for Cloud / Defender for Containers.
- Prisma Cloud.
- Azure security and identity expertise.
- Security experience with AKS and Azure Container Registry.
- Threat-modelling experience.
- Secure-code review experience.
- Security experience with AI/LLM-enabled applications.
- Experience supporting external VAPT/security assessments and validating resulting findings.

## Qualifications

- Strong hands-on experience in Application Security and DevSecOps with 3+ years of experience.

## Other Details

| Parameter | Details |
|---|---|
| Location | Bangalore |
| Work Mode | Work from Office |
| Working Hours | 10AM to 7PM |

---

**Quadwave Consulting Private Limited**
