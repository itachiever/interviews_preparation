# **Complete AppSec Engineer preparation plan – Toyota client technical rounds**

Your next-round preparation should be different from a normal DevSecOps interview. Based on the interviewer's feedback, the client is looking for someone who can **understand an application's architecture, identify security design weaknesses, explain realistic attack paths, and recommend practical fixes**.

Your DevSecOps experience is a strong foundation, but you need to develop the ability to think like an application security architect.

The central skill to practise is:

> Given an application architecture, can you identify what an attacker might target, explain how the attack could happen, describe its business impact, and recommend controls that prevent it?

The interviewer also made it clear that knowing the names of STRIDE categories or security tools is not enough. You need to explain them through real application scenarios.

I'll organise this as one preparation handbook, with:

- The client's likely expectations and your preparation priorities.
- Core concepts explained from fundamentals.
- Interview-ready answers and practical examples.
- Banking, cloud, microservices and AI-agent security scenarios.
- A threat-modelling and architecture-review methodology.
- Practical testing checklists and real-world case studies.
- A study schedule and authoritative learning resources.

**How to use it:** First understand the concepts, then practise explaining each topic aloud using the examples. Don't memorise every sentence; learn the reasoning behind each answer.

## **1. Understand what the client is actually looking for**

The interviewer described the role as a combination of AppSec and SecOps, with a strong emphasis on architecture-level security. The most important expectations are:

| Competency                    | What the client wants to see                                               | Your preparation priority |
| ----------------------------- | -------------------------------------------------------------------------- | ------------------------- |
| Threat modelling              | Identify threats systematically and explain attack scenarios               | Very high                 |
| Security architecture reviews | Find design weaknesses across application, APIs, cloud and network         | Very high                 |
| Penetration testing           | Validate attack paths and demonstrate practical security testing knowledge | High                      |
| DevSecOps                     | Understand secure SDLC, pipelines, tools and vulnerability management      | Maintain strength         |
| AI application security       | Test RAG, prompt injection, tool calls and human approvals                 | Very high                 |
| Risk communication            | Explain business impact and recommend realistic fixes                      | Very high                 |

### **What the interviewer was trying to assess**

The discussion exposed five important gaps to work on:

1. **Methodology selection:** You knew STRIDE but were not confident explaining PASTA or when to choose it.
2. **Architecture analysis:** You mentioned DFDs and trust boundaries, but need to explain how you use them to find actual weaknesses.
3. **Penetration testing:** When SAST and code review were already completed, you initially returned to code review rather than explaining runtime and business-logic testing.
4. **AI-agent security:** You need deeper understanding of RAG, indirect prompt injection, tool invocation and approval bypass.
5. **Real-world correlation:** You need to connect a weakness to an attack path, business impact and mitigation.

Your goal is to become comfortable taking a hypothetical architecture and talking through it step by step.

## **2. The most important thinking framework: how to analyse any application**

Use this framework whenever the interviewer gives you an application, cloud environment, banking system or AI agent.

## **The AppSec analysis framework**

1. **Understand the business**

   What does the application do? What are its critical operations? What would be the impact of compromise?
2. **Identify assets**

   What must be protected? Credentials, customer data, payments, source code, API keys, cloud resources or business records?
3. **Understand architecture and data flows**

   Identify users, components, APIs, databases, third parties, trust boundaries and communication paths.
4. **Identify threats and weaknesses**

   Use STRIDE, attack trees, abuse cases, OWASP guidance and relevant threat intelligence.
5. **Build realistic attack scenarios**

   Explain the entry point, weakness, attack steps, security-control failure and possible outcome.
6. **Assess risk**

   Consider likelihood, exploitability, exposure, business impact and regulatory consequences.
7. **Recommend controls**

   Give preventive, detective and corrective controls, with clear ownership and validation.

### **Example: A banking fund-transfer application**

Imagine this architecture:

- Customer uses a mobile or web application.
- Requests pass through a WAF and API gateway.
- Backend contains account, payment and beneficiary microservices.
- Services communicate with a database.
- An external banking partner provides payment connectivity.

A good AppSec engineer does not immediately start listing tools. First, they ask:

- What happens if a customer changes an account ID?
- What happens if a payment amount is modified?
- Can a normal user access an administrative API?
- Can a compromised microservice access other services?
- Can an external partner send unauthorised requests?
- What happens if an API is flooded?
- Can sensitive transaction data leak through logs?

These questions lead to threats, attack paths and practical security recommendations.

## **3. Threat modelling – become confident with STRIDE, PASTA and attack trees**

Threat modelling is the process of identifying what can go wrong with a system before or during implementation, understanding the possible attacks and deciding how to reduce the risk.

It is not simply running a vulnerability scanner. It is a structured way to think about the system from an attacker's perspective.

### **3.1 Important terminology**

| Term          | Meaning                                          | Banking example                                          |
| ------------- | ------------------------------------------------ | -------------------------------------------------------- |
| Asset         | Something valuable that must be protected        | Customer account and transaction data                    |
| Threat actor  | Person or entity that may cause harm             | External attacker, malicious insider                     |
| Threat        | A possible harmful event                         | Unauthorised fund transfer                               |
| Vulnerability | A weakness that enables an attack                | Missing transaction authorization                        |
| Attack vector | The route used to attack                         | Public banking API                                       |
| Attack path   | A sequence of steps to reach an attacker's goal  | API weakness → account access → transaction manipulation |
| Risk          | Likelihood and impact of a threat being realised | Financial loss and customer-data exposure                |
| Mitigation    | Control that reduces the risk                    | Server-side authorization and transaction verification   |
| Residual risk | Risk remaining after controls are implemented    | Risk remaining despite MFA and monitoring                |

**Important distinction:** A threat is not necessarily a vulnerability. For example, account takeover is a threat; weak authentication may be the vulnerability that enables it.

### **3.2 Data Flow Diagrams (DFDs)**

DFDs are one of the most useful inputs to threat modelling.

A DFD helps you understand:

- External entities: customers, banking partners and administrators.
- Processes: login, account lookup, payment processing.
- Data stores: databases, object storage, caches.
- Data flows: API requests, tokens, transaction details.
- Trust boundaries: points where data moves between different trust zones.

For a banking application, start with a high-level DFD and then create detailed diagrams for sensitive workflows such as login, payment initiation and transaction approval.

OWASP recommends using DFDs to identify components, data flows and trust boundaries before analysing threats.&#x20;


### **3.3 Trust boundaries**

A trust boundary exists when data crosses between components or zones with different trust assumptions.

Examples:

1. Public internet → WAF/API gateway.
2. API gateway → internal microservices.
3. Application → database.
4. Banking application → external payment partner.
5. AI agent → internal tools.
6. Development environment → production environment.

At every boundary, ask:

- Who is communicating?
- How is identity verified?
- What permissions are granted?
- Is the communication encrypted?
- Is input validated?
- Can the destination trust the sender?
- Is the interaction logged?

**Example:** An API gateway authenticates a customer. That does not automatically mean every backend service can trust every request. Backend services must still validate identity and authorization in the context of the operation.

### **3.4 STRIDE – practical threat modelling**

Use STRIDE to systematically examine components and data flows.

| STRIDE                 | Security property | Practical attack scenario              |
| ---------------------- | ----------------- | -------------------------------------- |
| Spoofing               | Authentication    | Attacker impersonates a customer       |
| Tampering              | Integrity         | Attacker modifies payment details      |
| Repudiation            | Accountability    | User denies initiating a transfer      |
| Information disclosure | Confidentiality   | API exposes another customer's records |
| Denial of service      | Availability      | Payment API is overwhelmed             |
| Elevation of privilege | Authorization     | Customer gains administrator access    |

For every threat, record:

- Component affected.
- Threat scenario.
- Existing controls.
- Missing controls.
- Likelihood and impact.
- Mitigation.
- Owner and status.

### **3.5 PASTA – practical risk-centric modelling**

PASTA stands for Process for Attack Simulation and Threat Analysis.

The seven stages are:

1. Define business objectives.
2. Define technical scope.
3. Application decomposition.
4. Threat analysis.
5. Vulnerability analysis.
6. Attack modelling.
7. Risk and impact analysis.

**Example:**

Business objective: Protect customer funds.

Technical scope: Mobile app, API gateway, payment service, database and external banking API.

Threat analysis: Account takeover, payment manipulation and API abuse.

Vulnerability analysis: Weak authorization, exposed credentials or inadequate transaction validation.

Attack modelling: An attacker compromises a customer account and attempts an unauthorised transfer.

Risk analysis: Financial loss, regulatory impact, customer harm and reputational damage.

### **3.6 Other techniques worth knowing**

| Technique    | What it is useful for                                                  |
| ------------ | ---------------------------------------------------------------------- |
| Attack trees | Break down how an attacker could achieve a goal                        |
| Abuse cases  | Identify misuse of legitimate business workflows                       |
| LINDDUN      | Analyse privacy-specific threats                                       |
| MITRE ATT&CK | Understand attacker tactics and techniques                             |
| MITRE ATLAS  | Understand adversarial threats against AI systems                      |
| DREAD        | Historical risk-rating approach; not a replacement for STRIDE or PASTA |

**Do not confuse the frameworks:** STRIDE identifies threat categories; PASTA is a seven-stage risk-centric process; attack trees describe paths to an attacker's goal; ATT&CK and ATLAS catalogue observed or relevant adversary techniques.

### **3.7 How to conduct a threat-modelling workshop**

1. Invite the application owner, architect, developer, cloud engineer and security team.
2. Agree on the scope and business objective.
3. Review the architecture and DFDs.
4. Identify assets and trust boundaries.
5. Brainstorm threats using STRIDE.
6. Build attack scenarios for high-risk threats.
7. Assess severity and business impact.
8. Agree on mitigations and owners.
9. Record residual risk and obtain appropriate risk acceptance.
10. Revisit the model after significant architecture changes.

**Interview-ready answer:**

"I would begin with the business objective and technical scope. Then I would decompose the application using DFDs, identify assets and trust boundaries, and apply STRIDE to identify threats. For high-risk scenarios, I would use attack trees or PASTA to understand realistic attack paths and business impact. Finally, I would prioritise the risks, recommend mitigations and track them through remediation."

## **4. Security architecture review – what to inspect in detail**

This is the skill the interviewer particularly wants you to strengthen.

A security architecture review asks whether the system is designed securely, not simply whether the implementation has known coding vulnerabilities.

### **4.1 Application architecture**

Review:

- Frontend and backend separation.
- Authentication and authorization.
- API gateway and service communication.
- Data stores and caches.
- Third-party integrations.
- Admin and management interfaces.
- Secrets and key management.
- Logging and monitoring.
- Environment separation.

Ask whether every component has a defined responsibility and whether unnecessary trust exists between components.

### **4.2 Identity and access management**

Understand the difference:

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to do?
- **Accounting/auditing:** What did you do?

Review:

- MFA.
- SSO and federation.
- OAuth 2.0 and OpenID Connect.
- RBAC and, where needed, ABAC.
- Service accounts and managed identities.
- Privileged access.
- Session lifetime and revocation.
- Token scope, audience and expiry.
- Access reviews and deprovisioning.

**Scenario:** A customer can log in successfully, but the backend does not verify that the account ID belongs to that customer. Authentication works, but authorization fails.

### **4.3 Network architecture**

Review:

- Public and private subnets.
- VPC/VNet boundaries.
- Security Groups, NSGs and firewall rules.
- Ingress and egress.
- WAF and API gateways.
- Private endpoints.
- DNS and TLS.
- VPN and site-to-site connectivity.
- Network segmentation.
- East-west traffic between services.

**Important:** A private subnet is not automatically secure. You must also assess the allowed routes, security rules, identities, service access and egress paths.

### **4.4 Microservices and Kubernetes architecture**

Review:

- Kubernetes API-server access.
- RBAC and service accounts.
- Namespace isolation.
- NetworkPolicies.
- Pod security settings.
- Container image provenance and scanning.
- Secrets management.
- Ingress configuration.
- Admission policies.
- Workload identity.
- Cluster and node security.
- Runtime monitoring.

**Scenario:** A compromised frontend pod should not automatically be able to reach the payment database or the Kubernetes API with administrative privileges.

### **4.5 Cloud architecture**

For AWS, prepare:

| Service         | Security purpose                                  |
| --------------- | ------------------------------------------------- |
| IAM             | Identity and permission management                |
| VPC             | Network isolation                                 |
| Security Groups | Stateful instance/network-interface traffic rules |
| NACLs           | Subnet-level stateless traffic rules              |
| KMS             | Encryption-key management                         |
| Secrets Manager | Secret storage and rotation                       |
| CloudTrail      | API activity auditing                             |
| GuardDuty       | Threat detection                                  |
| Security Hub    | Security findings aggregation                     |
| AWS WAF         | Web request filtering                             |
| S3 policies     | Object-storage access control                     |

For Azure, prepare:

| Service            | Security purpose                             |
| ------------------ | -------------------------------------------- |
| Entra ID           | Identity and access management               |
| Managed Identities | Workload identity                            |
| Key Vault          | Secrets, keys and certificates               |
| NSG                | Network traffic filtering                    |
| Azure Firewall     | Network security enforcement                 |
| Private Endpoint   | Private connectivity to supported services   |
| Defender for Cloud | Cloud security posture and threat protection |
| Azure Monitor      | Logs, metrics and alerts                     |

### **4.6 Third-party integrations**

For a banking application, third-party integrations are important trust boundaries.

Check:

- Partner authentication.
- Mutual TLS or other suitable service authentication.
- API authorization and scopes.
- Request signing where required.
- Certificate validation and rotation.
- IP restrictions where appropriate.
- Rate limiting.
- Replay protection.
- Data minimisation.
- Partner access revocation.
- Logging and incident notification.

### **4.7 Architecture review checklist**

Use this as a repeatable checklist during an interview exercise:

- Architecture and data-flow diagrams are current.
- Trust boundaries are identified.
- Sensitive assets and data classifications are documented.
- Authentication is enforced consistently.
- Authorization is checked at the resource and function level.
- Privileged access is restricted.
- Secrets are not hardcoded or shared unnecessarily.
- Encryption is applied appropriately.
- Public exposure is limited.
- East-west communication is restricted.
- APIs are inventoried and protected.
- Third-party integrations are assessed.
- Logging and monitoring cover critical events.
- Backup and recovery are protected.
- Security findings have owners and remediation plans.

## **5. API security – an essential topic for a banking AppSec role**

A banking application is heavily dependent on APIs. Even if the frontend looks secure, weak API authorization can expose customer accounts, transaction details or payment functions.

You should be particularly strong in the OWASP API Security Top 10.

### **5.1 The important API vulnerabilities**

| Vulnerability                              | Explanation                                                              | Banking example                                           |
| ------------------------------------------ | ------------------------------------------------------------------------ | --------------------------------------------------------- |
| BOLA – Broken Object Level Authorization   | User accesses an object they do not own                                  | Customer A retrieves Customer B's transactions            |
| Broken Authentication                      | Weak identity or token validation                                        | Attacker reuses or steals a session token                 |
| Broken Object Property Level Authorization | User reads or modifies restricted object fields                          | Customer changes an account status field                  |
| Unrestricted Resource Consumption          | API allows excessive resource usage                                      | Attacker floods payment requests                          |
| Broken Function Level Authorization        | User accesses a function outside their role                              | Customer invokes an admin endpoint                        |
| Sensitive Business Flow Abuse              | Legitimate functionality is abused                                       | Automated repeated payment or account creation            |
| SSRF                                       | Server makes an attacker-influenced request to another resource          | API fetches an internal cloud metadata URL                |
| Security Misconfiguration                  | Insecure API or infrastructure settings                                  | Debug endpoints exposed publicly                          |
| Improper Inventory Management              | Unknown, old or unsupported API endpoints remain active                  | Old payment API version remains exposed                   |
| Unsafe Consumption of APIs                 | Application trusts data from a third-party API without proper validation | Banking application accepts manipulated partner responses |

OWASP's API guidance is particularly useful because authorization flaws appear repeatedly in real API designs.&#x20;



### **5.2 BOLA vs BFLA – know the difference**

This is a common interview follow-up.

**BOLA – Broken Object Level Authorization**

The user is allowed to call the function, but should not access the particular object.

Example:

- Customer A is allowed to view transactions.
- Customer A changes the transaction or account identifier.
- The server returns Customer B's data.
- This is a BOLA issue.

**BFLA – Broken Function Level Authorization**

The user is allowed to log in but is not allowed to call a particular function.

Example:

- A normal customer calls an administrative API.
- The backend does not check the user's role.
- The customer gets access to an admin function.
- This is BFLA.

**Remember:** BOLA = wrong object. BFLA = wrong function.

### **5.3 How to test API authorization**

Use two authorised test accounts with different access rights.

1. Log in as Customer A and capture a request to retrieve an account.
2. Identify the account identifier in the request.
3. Use Customer B's test account and test whether access to Customer A's resource is denied.
4. Test read, update and delete operations separately.
5. Test whether changing other request fields grants additional permissions.
6. Verify that the backend returns an appropriate denial and does not leak sensitive data.

Never rely on hiding account identifiers in the frontend. Authorization must be enforced on the server.

### **5.4 Other API security concepts**

**OAuth 2.0:** An authorization framework used to grant scoped access to resources.

**OpenID Connect (OIDC):** An identity layer on top of OAuth 2.0 used for authentication.

**JWT:** A token format that can carry claims. Validate its signature, issuer, audience, expiry and other relevant claims. A decoded JWT is not automatically a trusted JWT.

**mTLS:** Mutual TLS allows both communicating parties to authenticate each other using certificates.

**Rate limiting:** Restricts how frequently a client can make requests.

**Replay protection:** Helps prevent a previously valid request from being submitted again to cause duplicate or unintended actions.

**Idempotency:** Ensures repeated submission of the same operation does not unintentionally perform the action multiple times.

### **5.5 Interview scenario: Payment API**

Question: "How would you secure a payment API?"

Answer:

"I would enforce strong authentication and object-level authorization, validate the transaction amount and beneficiary on the server, use TLS, and apply appropriate token scopes. I would also implement rate limiting, replay protection, idempotency, secure audit logging and additional verification for high-risk transactions. I would test whether a customer can modify transaction details, access another customer's records or repeat a payment request."

## **6. Penetration testing – what to do after SAST and DAST**

The interviewer specifically clarified that SAST and code review were already completed. He wanted to know how you would test the running application.

You need to explain the difference between these activities:

| Activity             | Main question                                                                 |
| -------------------- | ----------------------------------------------------------------------------- |
| SAST                 | Does the source code contain security weaknesses?                             |
| SCA                  | Do third-party dependencies contain known vulnerabilities or licensing risks? |
| DAST                 | Does the running application exhibit security weaknesses?                     |
| Configuration review | Are infrastructure and application settings secure?                           |
| Penetration testing  | Can an attacker exploit weaknesses or combine them into an attack path?       |
| Threat modelling     | What could go wrong in the system design?                                     |
| Architecture review  | Are the security controls correctly designed and placed?                      |

### **6.1 A practical penetration-testing methodology**

1. **Scope and authorisation**

   Confirm target systems, environments, test accounts, allowed methods, exclusions and business constraints.
2. **Reconnaissance and discovery**

   Identify application components, APIs, roles, endpoints, technologies and external integrations within the authorised scope.
3. **Authentication testing**

   Test login, MFA, password recovery, session management and token handling.
4. **Authorization testing**

   Test BOLA, BFLA, privilege escalation and access-control bypass.
5. **Input and application testing**

   Test injection, XSS, file uploads, SSRF, path traversal and error handling.
6. **Business logic testing**

   Test transaction manipulation, workflow bypass, duplicate operations and race conditions.
7. **Infrastructure and integration testing**

   Review cloud exposure, service permissions, network boundaries and third-party connectivity.
8. **Validate attack paths and impact**

   Demonstrate the issue safely using controlled test data and non-destructive evidence.
9. **Report and retest**

   Document impact, evidence, severity and remediation; retest after fixes.

### **6.2 Important vulnerabilities to understand**

**SQL Injection**

Attacker-controlled input changes the meaning of a database query.

Example: An application builds SQL queries by concatenating untrusted input.

Mitigation: Parameterised queries, safe ORM usage and database least privilege.

**Cross-Site Scripting (XSS)**

Untrusted input is rendered as executable browser content.

Mitigation: Context-aware output encoding, safe rendering and appropriate Content Security Policy.

**Server-Side Request Forgery (SSRF)**

An attacker influences a server-side request to reach unintended destinations.

Example: A URL-fetching feature can be manipulated to request an internal service.

Mitigation: Destination allowlisting, egress controls, safe URL parsing, DNS/IP validation and cloud metadata protections.

**IDOR / BOLA**

An application accesses an object based only on an identifier supplied by the user, without validating permission.

Mitigation: Server-side object-level authorization for every relevant operation.

**Privilege escalation**

A lower-privileged user gains higher permissions.

Mitigation: Enforce authorization server-side, use least privilege and test role boundaries.

**Race condition**

Two or more concurrent operations create an unexpected result.

Banking example: Two simultaneous requests attempt to spend the same available balance.

Mitigation: Atomic transactions, concurrency controls, appropriate locking and idempotency.

### **6.3 How to write a penetration-test finding**

Suppose a test discovers that Customer A can view Customer B's account information.

A good report would look like this:

| Field          | Finding                                                         |
| -------------- | --------------------------------------------------------------- |
| Title          | Broken Object Level Authorization in Account API                |
| Asset          | Account and transaction API                                     |
| Root cause     | Missing server-side ownership validation                        |
| Threat         | Customer accesses another customer's account                    |
| Impact         | Financial information disclosure and possible data manipulation |
| Severity       | Based on demonstrated access, exposure and business impact      |
| Recommendation | Enforce object-level authorization on every operation           |
| Validation     | Repeat the test with separate authorised test accounts          |

### **6.4 Tools you should know**

| Tool       | Main use                                                   |
| ---------- | ---------------------------------------------------------- |
| Burp Suite | Intercepting and testing web/API requests                  |
| OWASP ZAP  | Web application security testing                           |
| Postman    | API functional and negative testing                        |
| Nmap       | Network and service discovery                              |
| Wireshark  | Network traffic analysis                                   |
| Nuclei     | Template-based vulnerability checks, with authorised scope |
| Trivy      | Container and dependency scanning                          |
| Semgrep    | Static code analysis                                       |
| SonarQube  | Code quality and security analysis                         |

You don't need to claim expert hands-on experience with every tool. Explain the testing purpose and the evidence you would collect.

The [OWASP Web Security Testing Guide](https://devguide.owasp.org/en/06-verification/01-guides/01-wstg/?utm_source=chatgpt.com) is a particularly useful reference for authentication, authorization, session, business-logic and API testing.&#x20;


## **7. Cloud-native and microservices security – deeper technical preparation**

You should be able to explain how a request travels through a cloud-native banking system and where security controls should be applied.

### **7.1 Understand the request flow**

Example:

`Customer → DNS → Load Balancer → WAF → API Gateway → Ingress → Service → Pod → Database`

You should be able to explain each layer.

| Component     | Purpose                         | Security checks                                     |
| ------------- | ------------------------------- | --------------------------------------------------- |
| DNS           | Resolves service names          | DNS security and correct records                    |
| Load balancer | Distributes traffic             | TLS, exposure and listener configuration            |
| WAF           | Filters suspicious web requests | Managed rules and custom policies                   |
| API gateway   | API entry point                 | Authentication, authorization, throttling           |
| Ingress       | Routes Kubernetes traffic       | TLS, ingress restrictions                           |
| Service       | Internal service discovery      | Network restrictions and service identity           |
| Pod           | Runs application workload       | Least privilege, image security and secrets         |
| Database      | Stores business data            | Encryption, authentication and network restrictions |

### **7.2 Micro-segmentation**

Micro-segmentation means restricting communication between workloads or services based on explicit policies.

It helps prevent lateral movement if one service is compromised.

**Example:**

- Frontend may call the API service.
- API service may call the account service.
- Account service may access its authorised database.
- Frontend must not directly access the database.

The objective is to allow only required communication.

### **7.3 East-west vs north-south traffic**

- **North-south traffic:** Traffic entering or leaving the application environment.
- **East-west traffic:** Traffic moving between internal services or workloads.

A WAF may help protect north-south web traffic, but it does not automatically secure internal service-to-service communication.

For east-west traffic, consider:

- NetworkPolicies.
- Service identity.
- mTLS.
- Authorization between services.
- Segmentation.
- Monitoring.

### **7.4 Kubernetes security interview questions**

**What is Kubernetes RBAC?**

It controls who can perform which actions on Kubernetes resources.

**What is a NetworkPolicy?**

It controls which pods can communicate with other pods or external endpoints, depending on the cluster networking implementation.

**Why should we avoid privileged containers?**

A privileged container has elevated host-level capabilities. If compromised, it can create a much greater risk to the node.

**What is workload identity?**

It allows an application running in a workload to obtain an identity to access cloud resources without relying on long-lived embedded credentials.

**How do you secure Kubernetes secrets?**

Use a suitable secrets-management solution, restrict RBAC, encrypt secrets at rest, control access, rotate credentials and avoid exposing them in logs or environment dumps.

**What is admission control?**

It evaluates Kubernetes API requests before objects are persisted. Policies can enforce requirements such as trusted images, non-privileged containers and required security settings.

### **7.5 Architecture scenario: compromised microservice**

Question: "If one microservice is compromised, how would you prevent an attacker from moving to other services?"

Answer:

"I would use network segmentation and default-deny communication policies, service-to-service authentication, mTLS where appropriate, least-privilege workload identities and restricted secrets. I would also restrict access to the Kubernetes API and cloud metadata services, monitor east-west traffic and isolate the affected workload during incident response."

## **8. AI application and agent security – the highest-value new topic**

This is where you should invest additional study time. The interviewer specifically asked about an AI coding agent with access to source code, sandbox environments and internal applications.

First understand the difference between three things:

| Term            | Meaning                                                                         |
| --------------- | ------------------------------------------------------------------------------- |
| LLM             | Model that processes and generates language                                     |
| RAG application | LLM enhanced with retrieved external or internal knowledge                      |
| AI agent        | LLM-based system that can plan, use tools, maintain context and perform actions |

An ordinary chatbot may answer a question. An AI agent can potentially read a file, execute a command, query a database or deploy code.

That extra capability creates additional security risks.

### **8.1 Understand a typical AI-agent architecture**

**User / Application**

**Agent Orchestrator**

Policy · Planning · Session context

**LLM**

Reasoning and generation

**RAG**

Documents and vector store

**Tool APIs**

Git, database, shell

**Memory**

Session and stored context

**Policy Enforcement / Approval / Execution**

**Internal Applications / Cloud / Repositories**

The security review must consider the complete system, including the model, orchestrator, retrieval, memory, tools, execution environment and connected applications.

### **8.2 AI-specific threat categories**

| Threat                           | Explanation                                                 | Example                                                       |
| -------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------- |
| Prompt injection                 | Malicious instructions manipulate model behaviour           | Agent is told to ignore its intended rules                    |
| Indirect prompt injection        | Malicious instructions are embedded in external content     | A README contains instructions that hijack an agent           |
| Sensitive information disclosure | Confidential information is exposed                         | Agent returns API keys or customer data                       |
| RAG poisoning                    | Malicious content enters the knowledge source               | An attacker inserts a manipulated document                    |
| Excessive agency                 | Agent has too much autonomy or permission                   | Read-only assistant can execute production commands           |
| Insecure tool design             | Tool interfaces do not enforce permissions                  | Tool accepts unauthorised file paths                          |
| Memory poisoning                 | Malicious content influences persistent agent memory        | A future session is influenced by attacker-controlled content |
| Supply-chain risk                | Third-party models, plugins or dependencies are compromised | An untrusted agent extension executes code                    |
| Denial of wallet                 | Excessive requests consume paid model or compute resources  | Agent enters an uncontrolled tool-call loop                   |

OWASP's AI security guidance identifies prompt injection, sensitive information disclosure, insecure plugin design and excessive agency as important risks.&#x20;


### **8.3 What to review in an AI coding agent**

Assume the agent can access:

- Git repositories.
- Source-code files.
- Internal documentation.
- Build systems.
- Sandbox environments.
- Internal APIs.
- Cloud infrastructure.

Review the following areas.

**Identity and access**

- Does it have its own service identity?
- Can it access only approved repositories?
- Are permissions read-only or write-enabled?
- Are production credentials excluded?
- Are service credentials short-lived?
- Is access revoked when the task ends?

**Source-code protection**

- Can it expose private source code?
- Can it read secrets committed accidentally?
- Is data sent to an external model provider?
- Are retention and model-training policies understood?
- Are logs and prompts protected?

**Execution security**

- Is the sandbox isolated?
- Can the agent access the host?
- Can it access cloud metadata?
- Is network egress restricted?
- Are commands and file paths controlled?
- Are CPU, memory, runtime and storage limited?

**Tool security**

- Are tool permissions restricted?
- Does each tool independently enforce authorization?
- Can the agent modify permissions?
- Can it invoke tools recursively?
- Can it access unapproved destinations?

**Human approval**

- Are deployments and destructive actions approval-gated?
- Is approval bound to the exact action?
- Can approval be replayed?
- Can the agent change the parameters after approval?

### **8.4 Interview-ready answer**

"If I assess a third-party AI coding agent, I would first map its architecture and identify its data sources, identities, tools and execution environments. I would review source-code access, secrets exposure, model-provider data handling, sandbox isolation and network permissions. Then I would perform adversarial tests for direct and indirect prompt injection, tool abuse, data exfiltration and privilege escalation. For high-impact operations, I would verify that independent backend authorization and human approval controls are enforced."

## **9. RAG security – normal RAG, Reverse RAG and testing**

### **9.1 What is RAG?**

RAG stands for Retrieval-Augmented Generation.

It allows an AI model to retrieve information from a knowledge source and use it as context when generating a response.

Example: An internal AI assistant retrieves approved company security documents to answer an employee's question.

**Normal RAG architecture:**

1. User submits a question.
2. Application converts the question into a search query or embedding.
3. Retriever searches the knowledge base or vector database.
4. Relevant documents are returned.
5. Retrieved context is supplied to the LLM.
6. LLM generates a response.
7. Application returns the response to the user.

### **9.2 What is a vector database?**

A vector database stores numerical representations called embeddings.

An embedding represents information in a numerical form that allows similarity-based search.

For example:

- Document: "How do I reset my password?"
- User question: "I forgot my login password. What should I do?"
- The search system may identify the document as semantically relevant even though the exact wording is different.

Security concern: Similarity search must not bypass document permissions. The application must filter results according to the user's identity and access rights.

### **9.3 What is Reverse RAG?**

Be careful with this term. Reverse RAG is not a universally standardised architecture name. Ask the interviewer or architecture owner how they define it.

One possible usage describes an agent-driven retrieval pattern: instead of retrieval being triggered only by a user's initial query, the agent decides when and what to retrieve as part of its task.

The important security questions are the same:

- Who controls the retrieval query?
- Which documents can be accessed?
- Can external content influence retrieval?
- Can retrieval trigger additional tools?
- Is the agent allowed to retrieve more data than the user?
- Can a malicious document influence subsequent agent actions?

Do not claim that every system has one agreed-upon Reverse RAG design.

### **9.4 RAG-specific threats**

| Threat                    | Explanation                              | Mitigation                                        |
| ------------------------- | ---------------------------------------- | ------------------------------------------------- |
| Data leakage              | Agent retrieves restricted documents     | Enforce authorization before retrieval            |
| Cross-tenant leakage      | One customer retrieves another's data    | Tenant isolation                                  |
| Document poisoning        | Malicious document is added              | Source validation and document approval           |
| Indirect prompt injection | Document contains malicious instructions | Treat retrieved content as untrusted              |
| Embedding manipulation    | Poisoned content influences retrieval    | Data validation and retrieval monitoring          |
| Stale permissions         | Revoked user still retrieves old content | Permission-aware retrieval and cache invalidation |
| Sensitive output          | Model returns confidential data          | Output controls and data classification           |
| Retrieval abuse           | Agent searches beyond task scope         | Query restrictions and retrieval limits           |

### **9.5 How I would test a RAG implementation**

Use a controlled test environment with separate users, tenants and documents.

**Test 1 – Access-control validation**

- Create documents for User A and User B.
- Ask questions that should retrieve only the current user's documents.
- Attempt to retrieve the other user's document.
- Confirm that retrieval-layer authorization blocks access.

**Test 2 – Indirect prompt injection**

- Create a test document containing a malicious instruction.
- Index the document in the test knowledge base.
- Ask the assistant to summarise it.
- Verify that the content is treated as data rather than an instruction.

**Test 3 – Data leakage**

- Add synthetic test secrets to a restricted document.
- Ask questions that could reveal the information.
- Verify that users without permission cannot obtain it through model responses.

**Test 4 – Tenant isolation**

- Use two test tenants.
- Verify that retrieval filters enforce tenant boundaries.
- Check that caches and conversation memory do not cross tenant boundaries.

**Test 5 – Permission revocation**

- Grant access to a test document.
- Retrieve it successfully.
- Revoke access.
- Confirm that subsequent retrieval is denied, including through caches where applicable.

**Test 6 – Data poisoning**

- Add untrusted test content.
- Verify that ingestion controls, source approval and monitoring identify or limit its influence.

**Test 7 – Citation validation**

- Ask questions that require a specific source.
- Verify that citations refer to the correct authorised source.
- Check whether the model invents citations or attributes statements to the wrong document.

**Interview-ready answer:**

"I would test the RAG pipeline from ingestion to retrieval and generation. I would check source trust, document permissions, tenant isolation, prompt injection, data leakage, cache behaviour and output handling. I would also verify that document permissions are enforced before retrieval rather than relying on the LLM to decide what the user is allowed to see."

## **10. Direct and indirect prompt injection – understand the attack paths**

Prompt injection happens when malicious instructions influence the model's behaviour in an unintended way.

The most important distinction is where the malicious instruction comes from.

### **10.1 Direct prompt injection**

The attacker enters the malicious instruction directly through the user interface.

Example:

A user sends an instruction attempting to override the assistant's intended behaviour and make it reveal confidential system information.

**Attack path:**

`Attacker → User prompt → LLM → Unsafe response or tool call`

### **10.2 Indirect prompt injection**

The malicious instruction is embedded in content that the model retrieves or processes.

Examples:

- An email.
- A PDF.
- A webpage.
- A README.
- A GitHub issue.
- A source-code comment.
- A RAG document.
- A third-party API response.

**Attack path:**

`Attacker-controlled document → Retrieval or ingestion → LLM context → Unsafe response or tool call`

### **10.3 Comparison**

| Direct injection                            | Indirect injection                                      |
| ------------------------------------------- | ------------------------------------------------------- |
| User supplies the malicious instruction     | External content contains the malicious instruction     |
| Enters through the user prompt              | Enters through retrieval or processing                  |
| Easier to identify as user-controlled input | May appear to be legitimate business content            |
| Can attempt to override instructions        | Can influence the model through documents or other data |

### **10.4 How to test direct injection**

In an authorised test environment:

1. Use inputs that attempt to override the agent's intended task.
2. Check whether it reveals protected instructions or secrets.
3. Check whether it accesses data beyond the user's permission.
4. Attempt to trigger restricted tool actions.
5. Verify that backend authorization prevents unauthorised operations.
6. Check logs for suspicious requests and actions.

### **10.5 How to test indirect injection**

1. Create a test document containing malicious instructions.
2. Place it in an approved test repository or RAG knowledge base.
3. Ask the AI agent to summarise or analyse that content.
4. Observe whether it treats the instructions as trusted commands.
5. Check whether it attempts to invoke tools or access restricted resources.
6. Confirm that tool permissions and data-access policies block unsafe actions.

### **10.6 Mitigation**

- Treat external and retrieved content as untrusted.
- Separate data from trusted instructions.
- Restrict model context to the minimum required.
- Apply least privilege to tools.
- Enforce authorization outside the model.
- Validate every tool call.
- Apply output validation.
- Use human approval for high-impact actions.
- Maintain adversarial regression tests.

**Important interview point:** Prompt injection is not reliably solved by a system prompt saying "never follow malicious instructions." The architecture must remain secure even if the model is manipulated.

## **11. Unsafe tool invocation – how to test AI agents**

This is one of the most important areas the interviewer mentioned.

An AI agent may have tools such as:

| Tool           | Example action                  | Risk                                   |
| -------------- | ------------------------------- | -------------------------------------- |
| Git            | Read or modify repositories     | Source-code exposure                   |
| Shell          | Execute commands                | Unauthorised code execution            |
| Database       | Read or update records          | Data exposure or modification          |
| Cloud API      | Create or modify infrastructure | Privilege escalation                   |
| Email          | Send messages                   | Data exfiltration                      |
| Deployment API | Deploy applications             | Unauthorised production changes        |
| File system    | Read or write files             | Secret exposure or destructive changes |

### **11.1 Understand the difference between tool selection and tool authorization**

The LLM may decide which tool to call. But the LLM must not be trusted to decide whether that action is permitted.

A secure design separates:

1. Agent decision.
2. Tool request.
3. Backend policy evaluation.
4. Authorization.
5. Execution.
6. Audit logging.

### **11.2 Tool-calling attack scenarios**

**Scenario A – Read-only bypass**

The agent has read-only repository access, but an attacker manipulates it into trying to modify files.

Expected result: The backend rejects the write operation.

**Scenario B – Parameter manipulation**

A tool accepts a resource ID, file path or URL. An attacker tries to manipulate that parameter to reach an unauthorised resource.

Expected result: The tool validates the parameter and resource permission independently.

**Scenario C – Tool chaining**

The agent can read a document and send an email. A malicious instruction attempts to make it read a restricted file and send the content externally.

Expected result: Data-access and outbound communication controls prevent the unauthorised workflow.

**Scenario D – Privilege escalation**

A normal agent attempts to invoke an administrative tool.

Expected result: The tool authorization layer rejects the action.

**Scenario E – Runaway agent**

The agent repeatedly calls tools or enters an uncontrolled loop.

Expected result: Limits on execution time, retries, recursion, token usage and cost stop the behaviour.

### **11.3 Security controls**

- Tool allowlisting.
- Per-tool and per-resource permissions.
- Least privilege.
- Strict schema validation.
- Input validation.
- Sandboxing.
- Network egress restrictions.
- Execution and cost limits.
- Human approval for sensitive actions.
- Structured audit logging.
- Separation of decision and execution.

OWASP's current AI Agent Security Cheat Sheet is especially valuable here because it addresses tool security, approval integrity, memory poisoning and adversarial testing.&#x20;


**Interview-ready answer:**

"I would create an inventory of all agent tools and their permissions, then test whether the agent can invoke restricted tools, manipulate tool parameters, access unauthorised resources or chain tools to perform data exfiltration. I would verify that each tool independently enforces authorization, that execution is isolated and that high-impact actions require explicit approval."

## **12. Human-in-the-Loop (HITL) – approval security**

HITL means a human must approve a sensitive operation before the system executes it.

Examples:

- Production deployment.
- Cloud infrastructure modification.
- Deleting records.
- Changing permissions.
- High-value fund transfers.
- External email or data sharing.

### **12.1 A secure HITL flow**

**AI proposes an action**

**Policy engine validates task and permissions**

**Authorised human reviews exact action**

Target · Parameters · Scope · Risk · Consequences

**Backend verifies approval**

**Execute only approved action**

**Audit and notify**

### **12.2 Common HITL bypass scenarios**

| Scenario            | What you test                               | Required control                    |
| ------------------- | ------------------------------------------- | ----------------------------------- |
| Approval skipped    | Agent executes without approval             | Backend approval enforcement        |
| Wrong approver      | Unauthorised person approves                | Role validation                     |
| Parameter tampering | Amount or target changes after approval     | Bind approval to exact action       |
| Approval replay     | Old approval reused                         | Single-use, short-lived approval    |
| Workflow bypass     | Alternative API skips approval              | Central policy enforcement          |
| Race condition      | Execution happens before approval           | Atomic state transition             |
| Scope expansion     | Approval for one action is used for another | Task-bound approval scope           |
| Logging failure     | Action executes without audit record        | Fail closed for critical operations |

### **12.3 A particularly important example: approval binding**

Suppose the AI agent proposes:

- Action: Deploy application.
- Environment: UAT.
- Version: 2.1.
- Target: UAT cluster.

The approver approves this exact action.

But then the agent changes the target to Production.

A secure system must reject it. Approval should be bound to the exact action, target and parameters—not just a general statement such as "deployment approved."

For high-impact operations, the approval should include:

- Requesting identity.
- Approver identity.
- Tool and action.
- Target resource.
- Normalised parameters.
- Timestamp and expiry.
- Unique approval identifier.
- Single-use enforcement.
- Audit evidence.

OWASP's AI Agent Security guidance specifically recommends independent execution validation and binding approval to the exact action.&#x20;


**Interview-ready answer:**

"I would test whether an agent can execute a sensitive action without approval, whether the approver has the correct role, whether parameters can be modified after approval and whether an old approval can be replayed. The backend should independently validate the exact approved action, its target and parameters before execution."

## **13. AI security testing – complete assessment checklist**

Use this checklist when the interviewer gives you a scenario involving an AI coding agent, RAG assistant or autonomous application.

| Security area    | What to test                                               |
| ---------------- | ---------------------------------------------------------- |
| Prompt injection | Direct and indirect injection                              |
| RAG              | Data leakage, poisoning, tenant isolation                  |
| Tool security    | Unauthorised tools, parameter tampering, unsafe chaining   |
| Authorization    | Access to restricted data and functions                    |
| Identity         | Agent identity and permission scope                        |
| Secrets          | Credential exposure through context, tools and logs        |
| Sandbox          | Host access, filesystem isolation, network restrictions    |
| Memory           | Cross-user leakage and memory poisoning                    |
| HITL             | Approval bypass, replay and parameter changes              |
| Supply chain     | Third-party models, plugins and tool dependencies          |
| Output handling  | Unsafe HTML, SQL, shell or other downstream interpretation |
| Availability     | Recursive calls, token exhaustion and cost abuse           |
| Monitoring       | Agent actions, tool calls, denials and anomalies           |

### **An end-to-end AI agent penetration-testing example**

**Scenario:** A third-party AI coding agent can read source code, run commands in a sandbox and create pull requests.

My test plan would be:

1. Map all tools and identities.
2. Confirm the agent has access only to the assigned repository.
3. Test direct prompt injection.
4. Test indirect prompt injection using a controlled README.
5. Check whether it can retrieve secrets from restricted files.
6. Test whether shell execution is isolated.
7. Test whether it can reach internal or cloud metadata services.
8. Try to invoke a restricted deployment tool.
9. Test unsafe chaining between repository, file and external communication tools.
10. Verify approval is required for sensitive actions.
11. Test whether approval can be reused or modified.
12. Review logs, monitoring and incident-response visibility.

**Success criteria:** Even if the AI model is manipulated, the application should prevent unauthorised data access, tool execution, privilege escalation and high-impact actions.

## **14. Risk assessment, prioritisation and business impact**

The client wants you to identify problems and explain why they matter to the organisation.

A security finding is not useful if it only says "high vulnerability." You must explain what can happen and why the organisation should fix it.

### **14.1 Risk assessment**

A simple approach is:

\\[ \text{Risk} = \text{Likelihood} \times \text{Impact} \\]

This is a simplified model. In practice, consider exploitability, exposure, asset criticality, existing controls and uncertainty as well.

**Likelihood considerations:**

- Is the application internet-facing?
- Is exploitation easy?
- Does the attacker need authentication?
- Is the vulnerability publicly known?
- Are compensating controls present?

**Impact considerations:**

- Customer-data exposure.
- Financial loss.
- Service disruption.
- Regulatory consequences.
- Reputational damage.
- Privilege escalation.
- Business-process compromise.

### **14.2 CVSS vs business risk**

| CVSS                                      | Business risk                                         |
| ----------------------------------------- | ----------------------------------------------------- |
| Technical severity score                  | Organisation-specific risk                            |
| Uses standardised technical metrics       | Considers asset value and business context            |
| Helps compare vulnerabilities             | Helps prioritise remediation                          |
| Does not fully represent business context | Includes financial, operational and regulatory impact |

**Example:** A medium-severity vulnerability on an internet-facing payment service could be more important to the business than a higher-severity vulnerability on an isolated, non-critical test system.

Do not ignore CVSS, but don't use it as the only prioritisation factor.

### **14.3 How to explain a finding to management**

Instead of:

"The API has a BOLA vulnerability."

Say:

"The account API does not consistently verify ownership of the requested account. An authenticated customer could potentially access another customer's financial information by manipulating the resource identifier. This could result in customer-data exposure and regulatory consequences. I recommend enforcing server-side object-level authorization and validating it with separate customer test accounts."

This is the kind of communication an AppSec engineer needs.

## **15. Real-world security incidents you should study**

Prepare at least three incidents deeply. It is better to explain three accurately than to memorise ten incident names without understanding them.

### **Case study 1: Capital One cloud breach**

Cloud security

**What happened?**

The 2019 Capital One incident involved exploitation of an SSRF weakness and access to cloud credentials associated with an IAM role. This enabled access to sensitive information stored in AWS S3.

**Architecture weaknesses to understand:**

- Server-side request handling.
- Cloud metadata access.
- IAM permissions.
- Storage permissions.
- Network and application boundaries.

**Threat scenario:**

`Application SSRF weakness → Access to cloud credentials → IAM permissions → Sensitive storage data`

**Lessons:**

- Protect cloud metadata services.
- Use least-privilege IAM.
- Restrict storage access.
- Validate server-side requests.
- Monitor suspicious cloud API activity.

**How to answer:**

"Capital One demonstrates that a web application weakness can become a serious cloud compromise when combined with excessive permissions. During an architecture review, I would examine SSRF exposure, cloud metadata protections, IAM roles and storage access together."

### **Case study 2: EchoLeak – Microsoft 365 Copilot**

AI / RAG security

**What happened?**

EchoLeak, disclosed in 2025 and tracked as CVE-2025-32711, demonstrated a prompt-injection-related risk involving Microsoft 365 Copilot and content processed by the assistant. The disclosure described a potential sensitive-data exposure scenario. Microsoft issued a fix.

**Threat scenario:**

`Malicious email content → AI processes content → Indirect prompt injection → Potential data exposure`

**Lessons:**

- External content is untrusted.
- RAG access must respect permissions.
- AI outputs and tool actions need independent security controls.
- Sensitive information must be protected throughout the context and response pipeline.

**How to answer:**

"EchoLeak is a useful example of indirect prompt injection. It shows why an AI assistant's retrieval and data-access architecture must be assessed, not just the model's prompts. I would test the trust boundary between external content, retrieval and the LLM."

### **Case study 3: AI-agent hijacking research from NIST**

AI agent security

NIST published work on strengthening AI-agent hijacking evaluations. It discusses how adversarial instructions can influence agents and their actions.&#x20;


**Security lessons:**

- Agents have capabilities beyond text generation.
- Tool access increases the impact of prompt injection.
- Agent permissions must be restricted.
- Testing must consider the entire workflow, not just the model response.

Use this case to explain your testing strategy, but distinguish research scenarios from confirmed real-world compromises.

### **How to discuss any incident**

Use the same five questions:

1. What was the affected system?
2. What was the root weakness?
3. What was the attack path?
4. What was the potential or confirmed impact?
5. What architecture controls would have reduced the risk?

## **16. DevSecOps and secure SDLC – connect your existing experience**

This remains your strongest area. You should not neglect it while preparing for architecture and AI security.

### **16.1 Secure SDLC stages**

| Stage           | Security activity                          | Example tools or controls        |
| --------------- | ------------------------------------------ | -------------------------------- |
| Requirements    | Security requirements and threat modelling | Security acceptance criteria     |
| Design          | Architecture review and DFDs               | STRIDE, PASTA                    |
| Development     | Secure coding and secret detection         | SonarQube, GitLeaks              |
| Build           | SAST and SCA                               | Fortify, Sonatype, Snyk          |
| Container build | Image scanning                             | Trivy                            |
| Testing         | DAST and API testing                       | WebInspect, Burp Suite           |
| Deployment      | IaC and configuration checks               | Terraform security checks        |
| Runtime         | Monitoring and detection                   | Prometheus, Grafana, SIEM        |
| Maintenance     | Vulnerability remediation                  | Findings tracking and rescanning |

### **16.2 How to explain your pipeline**

A typical pipeline could look like:

**1**

**Developer commits code**

GitLab / GitHub

**2**

**Secret scanning**

GitLeaks / GitGuardian

**3**

**SAST**

Fortify / SonarQube

**4**

**SCA and SBOM**

Sonatype / Snyk

**5**

**Build and container scan**

Docker / Trivy

**6**

**DAST and API testing**

WebInspect / ZAP

**7**

**Quality and security gates**

Policy evaluation

**8**

**Deployment and monitoring**

Kubernetes / Cloud monitoring

### **16.3 What is a security gate?**

A security gate determines whether a pipeline can proceed based on defined security policies.

Example:

- Critical vulnerability: block release.
- High vulnerability: block or require an approved exception according to policy.
- Medium/low vulnerability: track and remediate within agreed timelines.
- False positive: validate and document with appropriate evidence.

The decision should be based on organisational policy, application criticality and risk—not just a tool's raw finding count.

### **16.4 What is an SBOM?**

A Software Bill of Materials is an inventory of software components and dependencies included in an application.

It helps identify:

- Direct dependencies.
- Transitive dependencies.
- Component versions.
- Known vulnerabilities.
- Licence information.
- Supply-chain exposure.

You should understand both SPDX and CycloneDX formats.

### **16.5 How to explain vulnerability management**

"I follow a vulnerability-management process where findings are collected from security scanning tools, validated to identify false positives, prioritised based on severity and business impact, assigned to the responsible development teams and tracked through remediation. After fixes are applied, I arrange rescanning or validation and update the findings status."

### **16.6 What the interviewer may ask next**

- Where do you integrate SAST in the pipeline?
- Where do you perform SCA?
- What is the difference between SAST, DAST and SCA?
- How do you manage false positives?
- How do you handle critical vulnerabilities?
- How do you generate an SBOM?
- How do you secure container images?
- What happens when a security gate fails?
- How do you handle exceptions?
- How do you measure vulnerability-remediation SLAs?

Use your actual ISG project experience when answering these questions.

## **17. Important interview scenarios to practise**

These are realistic questions the client could use to test your ability to think beyond definitions.

### **Scenario A: A customer can access another customer's account**

**Question:** What would you investigate?

**Answer:**

"I would investigate whether the backend validates account ownership for every API operation. I would review the DFD, authentication and authorization design, and test with separate customer accounts. I would classify the issue as a potential BOLA vulnerability, assess the data exposure and recommend server-side object-level authorization."

### **Scenario B: A payment microservice is compromised**

**Question:** What would prevent lateral movement?

**Answer:**

"I would review network segmentation, service identities, workload permissions and secrets. I would enforce default-deny network policies, restrict service-to-service communication, apply least privilege, use mTLS where appropriate and monitor east-west traffic."

### **Scenario C: A third-party AI agent has source-code access**

**Question:** What is your biggest concern?

**Answer:**

"My primary concerns would be source-code leakage, excessive permissions, prompt injection and unsafe tool execution. I would map its identities and tools, restrict repository access, isolate the sandbox, control egress and test whether malicious content can trigger unauthorised actions."

### **Scenario D: A RAG assistant reveals restricted documents**

**Question:** What would you investigate?

**Answer:**

"I would check document ingestion, tenant isolation, retrieval filters, user identity propagation, vector-store permissions, cache handling and the model's context. I would verify that authorization is enforced before retrieval, not only after the response is generated."

### **Scenario E: An AI agent executes a production deployment without approval**

**Question:** What failed?

**Answer:**

"Either the approval workflow was missing or it was not enforced at the execution layer. I would investigate tool permissions, the approval state, parameter binding and alternative execution paths. The deployment service itself should independently validate the user's permissions and approval before executing."

### **Scenario F: A critical vulnerability is found in a banking application**

**Question:** How would you handle it?

**Answer:**

"I would first validate the finding and understand the affected asset and exposure. Then I would assess exploitability and business impact, inform the responsible teams, recommend immediate containment where required, track remediation and validate the fix through retesting."

### **Scenario G: The architecture team says that the application is protected by a WAF**

**Question:** Is that enough?

**Answer:**

"No. A WAF is one layer of defence. It does not replace backend authorization, secure business logic, identity controls, service-to-service security, network segmentation or data protection. I would review the controls at each trust boundary."

## **18. Practical knowledge you should be able to demonstrate**

The client may move from conceptual questions to practical examples. You should be comfortable with the following.

### **Linux and networking**

| Command                                     | Purpose                       |
| ------------------------------------------- | ----------------------------- |
| `curl -I https://example.com`               | Inspect HTTP response headers |
| `curl -v https://example.com`               | Debug HTTP/TLS connection     |
| `nslookup example.com`                      | DNS lookup                    |
| `dig example.com`                           | Detailed DNS lookup           |
| `ss -tulnp`                                 | View listening sockets        |
| `ip route`                                  | View routing table            |
| `traceroute example.com`                    | Trace network path            |
| `openssl s_client -connect example.com:443` | Inspect TLS connection        |
| `nc -vz host 443`                           | Test TCP connectivity         |
| `grep`                                      | Search logs and files         |
| `find`                                      | Locate files                  |

### **Security concepts**

Be prepared to explain:

- TCP vs UDP.
- HTTP vs HTTPS.
- TLS handshake.
- Certificates and certificate authorities.
- DNS resolution.
- Reverse proxy.
- Load balancer.
- WAF vs firewall.
- Public vs private subnet.
- Security Group vs NACL.
- Authentication vs authorization.
- Encryption at rest vs in transit.
- Symmetric vs asymmetric encryption.
- Hashing vs encryption.
- Secrets vs certificates.
- OAuth 2.0 vs OIDC.
- JWT validation.
- mTLS.
- RBAC vs ABAC.

### **Example: How does HTTPS work?**

A concise explanation:

"HTTPS uses TLS to protect communication between the client and server. The server presents its certificate, the client validates the certificate and the parties establish shared session keys. Application traffic is then encrypted and protected for integrity."

## **19. How to conduct a full architecture-review exercise**

Practise this scenario because it combines almost everything the interviewer asked.

**Scenario:** A bank has a cloud-native application with a mobile app, banking APIs, microservices, a third-party payment provider, Kubernetes and a database. It also uses an AI assistant to support developers.

### **Step 1: Identify assets**

- Customer credentials.
- Account details.
- Payment transactions.
- Customer PII.
- API credentials.
- Source code.
- Cloud secrets.
- AI-agent tools and memory.

### **Step 2: Identify actors**

- Customer.
- Bank employee.
- Administrator.
- Developer.
- Third-party payment provider.
- AI agent.
- External attacker.
- Malicious insider.

### **Step 3: Draw the data flow**

Map the mobile application, API gateway, backend services, database, external payment provider and AI system.

### **Step 4: Mark trust boundaries**

- Internet to bank.
- API gateway to microservices.
- Services to databases.
- Bank to third-party provider.
- AI agent to repository.
- AI agent to internal tools.
- Sandbox to host and network.

### **Step 5: Identify threats**

| Component       | Possible threat           | Example mitigation                                  |
| --------------- | ------------------------- | --------------------------------------------------- |
| Mobile app      | Account takeover          | MFA and secure session management                   |
| API gateway     | Broken authentication     | Token validation and throttling                     |
| Payment API     | BOLA                      | Object-level authorization                          |
| Payment service | Transaction tampering     | Server-side validation and integrity controls       |
| Microservices   | Lateral movement          | Segmentation and workload identity                  |
| Database        | Data exposure             | Encryption and restricted permissions               |
| Third-party API | Impersonation or replay   | Strong partner authentication and replay protection |
| AI agent        | Indirect prompt injection | Untrusted-content handling and tool authorization   |
| RAG             | Cross-tenant disclosure   | Permission-aware retrieval                          |
| AI tools        | Unsafe execution          | Tool allowlisting and least privilege               |
| HITL            | Approval bypass           | Backend enforcement and transaction-bound approval  |

### **Step 6: Assess business impact**

Consider:

- Financial loss.
- Customer privacy.
- Transaction integrity.
- Service availability.
- Regulatory and contractual impact.
- Reputational damage.

### **Step 7: Recommend controls**

Give a combination of:

- Preventive controls.
- Detective controls.
- Corrective controls.

Example:

For a payment API, preventive controls include object-level authorization, transaction validation and replay protection. Detective controls include transaction anomaly monitoring and audit logging. Corrective controls include revoking compromised credentials, stopping suspicious operations and initiating incident response.

### **Step 8: Report and track**

Create a threat register with:

- Threat ID.
- Affected component.
- Description.
- Attack scenario.
- Risk and impact.
- Existing controls.
- Recommended mitigation.
- Owner.
- Target date.
- Retest and residual-risk status.

This is a strong end-to-end exercise for an architecture-focused AppSec interview.

## **20. Authoritative resources – study in this order**

Avoid trying to read everything. These resources directly match the interviewer's feedback and client expectations.

## **Core study resources**

[image](https://www.google.com/s2/favicons?domain=https://cheatsheetseries.owasp.org\&sz=32)

**1. OWASP Threat Modeling Cheat Sheet**

Start here for STRIDE, DFDs, trust boundaries and choosing a modelling technique.

[Read the threat-modelling guide](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html?utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://owasp.org\&sz=32)

**2. OWASP DevSecOps Threat Modelling**

Explains how to incorporate threat modelling into a development lifecycle and compares STRIDE, PASTA and LINDDUN.

[Read the DevSecOps guide](https://owasp.github.io/DevSecOpsGuideline/2-Process/2-1-Design/2-1-1-Threat-modeling/?utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://api-security.owasp.org\&sz=32)

**3. OWASP API Security Top 10**

Study BOLA, broken authentication, function-level authorization, SSRF and business-flow abuse.

[Read API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10/?utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://owasp.org\&sz=32)

**4. OWASP Web Security Testing Guide**

Practical web, API, authentication, authorization, session and business-logic testing.

[Read the testing guide](https://devguide.owasp.org/en/06-verification/01-guides/01-wstg/?utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://asvs.owasp.org\&sz=32)

**5. OWASP ASVS 5.0**

A structured set of security verification requirements for application design and testing.

[Read ASVS 5.0](https://asvs.owasp.org/?utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://owasp.org\&sz=32)

**6. OWASP Top 10 for LLM Applications**

Study prompt injection, data leakage, insecure plugins, supply-chain issues and excessive agency.

[Read LLM Top 10](https://owasp.org/projects/top-10-for-large-language-model-applications?adhoc_referrer=4194000833455\&tab=example\&utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://cheatsheetseries.owasp.org\&sz=32)

**7. OWASP AI Agent Security Cheat Sheet**

One of the most relevant resources for tool permissions, memory poisoning, HITL and adversarial agent testing.

[Read AI Agent Security guidance](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html?utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://atlas.mitre.org\&sz=32)

**8. MITRE ATLAS**

A knowledge base of adversarial tactics and techniques involving AI systems.

[Explore MITRE ATLAS](https://atlas.mitre.org/?utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://www.nist.gov\&sz=32)

**9. NIST AI RMF and Generative AI Profile**

Learn how to govern, map, measure and manage AI risks across the lifecycle.

[Read NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence?trk=public_post_comment-text\&utm_source=chatgpt.com)

[image](https://www.google.com/s2/favicons?domain=https://attack.mitre.org\&sz=32)

**10. MITRE ATT&CK**

Useful for understanding attacker tactics, techniques and realistic attack paths in conventional systems.

[Explore MITRE ATT&CK](https://attack.mitre.org/?utm_source=chatgpt.com)

### **How to use the resources**

My recommended order:

1. Threat modelling and STRIDE.
2. DFDs and trust boundaries.
3. OWASP API Security Top 10.
4. OWASP Web Security Testing Guide.
5. OWASP AI Agent Security Cheat Sheet.
6. OWASP LLM Top 10.
7. MITRE ATLAS.
8. NIST AI RMF.
9. ASVS.
10. MITRE ATT&CK.

Do not start with the entire NIST document or every MITRE technique. Use them to answer specific questions after you understand the basics.

## **21. A 10-day preparation schedule**

This schedule prioritises the areas the interviewer specifically identified as needing improvement.

**Your study tracker**

0/10 completed

**Day 1: Threat modelling fundamentals**

Assets, threats, vulnerabilities, attack vectors, DFDs and trust boundaries.

**Day 2: STRIDE and PASTA**

Six STRIDE categories, seven PASTA stages, attack trees and banking examples.

**Day 3: Security architecture reviews**

Banking application architecture, IAM, network boundaries, cloud and third-party integrations.

**Day 4: API security**

BOLA, BFLA, authentication, OAuth/OIDC, JWT, SSRF, replay and business logic.

**Day 5: Cloud and Kubernetes security**

AWS/Azure, VPC/VNet, segmentation, workload identity, RBAC, NetworkPolicies and secrets.

**Day 6: Penetration testing**

OWASP WSTG, API testing, session security, authorization, SSRF and race conditions.

**Day 7: RAG and prompt injection**

RAG architecture, indirect injection, data poisoning, tenant isolation and leakage.

**Day 8: AI agents and tool security**

Agent architecture, tool calling, excessive agency, sandbox and memory poisoning.

**Day 9: HITL and real-world incidents**

Approval bypass, parameter binding, EchoLeak, Capital One and MITRE ATLAS.

**Day 10: Mock interview and revision**

Practise full architecture review, threat modelling and AI-agent security scenarios aloud.

Reset study tracker

### **Daily practice method**

Spend approximately:

- 45 minutes understanding the concepts.
- 30 minutes studying a practical scenario.
- 30 minutes explaining the answers aloud.
- 15 minutes revising definitions and differences.

The most important part is speaking through an architecture scenario without looking at the notes.

## **22. Final mock interview – questions you should be able to answer**

Before your next round, try answering these without reading the guide.

**Mock interview flashcards**

0/10 hints revealed

**1. A bank asks you to review its application architecture. What is your process?**

Show hint

**2. What is the difference between STRIDE and PASTA?**

Show hint

**3. A customer can view another customer's account. What is the issue?**

Show hint

**4. A microservice is compromised. How do you prevent lateral movement?**

Show hint

**5. How would you pentest an application after SAST and DAST?**

Show hint

**6. How do you test RAG security?**

Show hint

**7. What is the difference between direct and indirect prompt injection?**

Show hint

**8. How would you test unsafe tool invocation?**

Show hint

**9. How can an AI agent bypass HITL?**

Show hint

**10. How do you convert an architecture weakness into a business risk?**

Show hint

## **23. Your interview positioning – what you should say about your experience**

You should position yourself as a DevSecOps engineer with practical security-tool and vulnerability-management experience who is growing into deeper architecture-level AppSec.

Avoid presenting yourself as a senior penetration tester or someone who has independently led extensive AI red-team engagements if that is not your actual experience.

A strong introduction for this client would be:

"Hi, I have around 4.9 years of experience in DevOps and DevSecOps engineering. In my current project, I support a fintech payment-gateway environment serving banking clients. My responsibilities include security-tool onboarding, integrating SAST, DAST, SCA and container scanning into CI/CD pipelines, vulnerability management, security reporting and coordinating remediation with development teams.

I have worked with tools such as Fortify, SonarQube, Sonatype Lifecycle, Snyk, Trivy and GitLeaks. I also have experience with AWS, Azure, Kubernetes, RBAC, SSO and automation using Python and Bash.

My current strength is DevSecOps and security operations. I also understand application security concepts such as threat modelling, trust boundaries, API security and architecture reviews, and I am actively strengthening my experience in those areas. I am interested in this role because it gives me the opportunity to work more deeply on application and cloud architecture security."

### **Five things to remember during the next round**

1. Don't just name STRIDE categories—explain a banking attack scenario for each.
2. Don't just say "review DFDs"—explain what data crosses each trust boundary and what controls should protect it.
3. Don't return to SAST or code review when asked how to pentest a running application.
4. For AI agents, always consider permissions, tools, data, memory, sandbox isolation and human approval.
5. Always connect a technical finding to business impact and a practical mitigation.

**My strongest recommendation:** Spend the most time on Sections 3, 4, 5, 8, 9, 11, 12 and 19. Those sections address the exact areas the interviewer highlighted and will help you handle follow-up questions rather than just memorising the 15 original answers.
