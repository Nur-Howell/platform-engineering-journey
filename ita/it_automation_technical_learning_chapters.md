# IT Automation Technical Learning Chapters

Got you. I'll treat these as three technical learning chapters rather than just lists of topics. The goal is to give you actual knowledge to read, understand and eventually apply in your IT automation development work.

I'll use practical enterprise IT examples, PowerShell/Python/Linux concepts and connections to Platform Engineering.

---

## Chapter 1: Deployment and Orchestration
*Platform Engineering foundation*

### 1.1 Scheduled Execution

Scheduled execution is the process of automatically running a program, script or task at a predetermined time or interval.

Instead of requiring someone to manually execute a script, the operating system or an external scheduler manages its execution.

**Example:**  
An IT department has a script that checks whether workstation configurations comply with company standards. Rather than manually running it every morning, the script executes automatically at 06:00.

**Common scheduling approaches:**

| Technology | Environment |
| :--- | :--- |
| Windows Task Scheduler | Windows |
| cron | Linux/Unix |
| systemd timers | Linux |
| Jenkins Scheduler | CI/CD |
| GitLab Scheduled Pipelines | GitLab |

**Important concepts:**
* **Trigger:** What causes the task to execute?
* **Schedule:** When should it execute?
* **Execution context:** Under which user or service account does it run?
* **Permissions:** What resources can it access?
* **Exit status:** Did the execution succeed or fail?
* **Logging:** Where is execution information recorded?

> **Note:** One important consideration is that a scheduled task does not necessarily execute with the same permissions or environment as your interactive terminal.
>
> For example, a script may work perfectly when you run it manually but fail when executed by Task Scheduler because the scheduled account lacks permissions or environment variables.

---

### 1.2 Task Orchestration

Task orchestration is the coordination of multiple tasks to achieve a larger objective.

Automation typically focuses on performing individual operations. Orchestration focuses on coordinating those operations, their dependencies and their execution order.

Consider an employee onboarding workflow:

```text
Employee onboarding request
            │
            ▼
Validate employee information
            │
            ▼
   Create user account
            │
            ▼
      Assign groups
            │
            ▼
     Provision access
            │
            ▼
   Verify configuration
            │
            ▼
Generate completion report
```

The orchestrator determines:
* Which task runs first.
* Which tasks depend on other tasks.
* Which tasks can run simultaneously.
* What happens when a task fails.
* Whether a failed task should be retried.
* When the entire workflow is considered complete.

**Important concepts:**
* **Sequential execution:** Tasks execute one after another.
* **Parallel execution:** Independent tasks execute simultaneously.
* **Dependencies:** A task cannot begin until its prerequisites are satisfied.
* **State management:** Tracking whether tasks are pending, running, completed or failed.
* **Retries:** Attempting a failed operation again.
* **Idempotency:** Ensuring repeated execution does not produce unintended duplicate changes.

**Automation vs orchestration:**

| Automation | Orchestration |
| :--- | :--- |
| Performs an operation | Coordinates operations |
| Executes a script | Manages workflows |
| Solves an individual task | Manages an entire process |
| Can work independently | Often coordinates multiple systems |

---

### 1.3 CI/CD Pipelines

CI/CD stands for Continuous Integration and Continuous Delivery/Deployment.

It describes practices that automate the process of building, testing and delivering software.

Imagine you're developing an automation tool with another developer. Every time someone changes the source code, you want to ensure that the application still works before those changes reach production.

A CI/CD pipeline helps accomplish this.

#### Continuous Integration (CI)
Developers regularly integrate their code changes into a shared repository. The CI pipeline can automatically:
* Retrieve the latest code.
* Install dependencies.
* Perform syntax checks.
* Run automated tests.
* Analyse code quality.
* Report the results.

#### Continuous Delivery (CD)
After successful integration and testing, the application is prepared for deployment. Production deployment may still require manual approval.

#### Continuous Deployment
Every change that passes the required pipeline stages is automatically deployed to production.

#### Example GitLab pipeline
A simplified pipeline might look like this:

```text
Developer pushes code
          │
          ▼
        Build      (Prepare application and dependencies)
          │
          ▼
        Test       (Execute automated tests)
          │
          ▼
      Validate     (Check quality and security)
          │
          ▼
       Deploy      (Release to target environment)
          │
          ▼
Application deployed
```

**Important GitLab terminology:**
* **Pipeline:** The complete automated workflow.
* **Stage:** A logical phase, such as build or test.
* **Job:** An individual task within a stage.
* **Runner:** The agent that executes jobs.
* **Artifact:** A file or output produced by a job.
* **Variable:** Configuration data passed into jobs.
* **Trigger:** An event that starts a pipeline.

**Example `.gitlab-ci.yml`:**

```yaml
stages:
  - test

test_automation:
  stage: test
  script:
    - python --version
    - python -m pytest
```

This is a basic example of a pipeline that executes Python tests.

---

### 1.4 Containers

Containerisation is the process of packaging an application and its required dependencies into an isolated, portable environment.

The most common technology you'll encounter is Docker.

#### Why containers exist
Imagine developing a Python automation application. Your machine has:
* Python 3.12
* Specific Python libraries.
* Particular environment variables.
* Certain system dependencies.

Another developer has Python 3.10 and different libraries. Your application might behave differently on their machine.

Containers help reduce these inconsistencies by packaging the application environment.

**Important concepts:**

| Concept | Explanation |
| :--- | :--- |
| Image | Blueprint used to create containers |
| Container | Running instance of an image |
| Dockerfile | Instructions for building an image |
| Registry | Storage location for container images |
| Volume | Persistent storage accessible to containers |
| Network | Communication between containers |

**Container lifecycle:**
1. Build an image.
2. Store or distribute the image.
3. Create a container.
4. Start the container.
5. Monitor its execution.
6. Stop or remove the container when necessary.

**Virtual machines vs containers:**

| Virtual machine | Container |
| :--- | :--- |
| Runs a guest operating system | Shares the host OS kernel |
| Generally heavier | Generally lightweight |
| Has its own OS environment | Isolates application processes |
| Uses a hypervisor | Uses a container runtime |

Containers are especially useful for deploying automation applications consistently across development, testing and production environments.

---

### 1.5 Environment Configuration

Environment configuration refers to managing the settings required for an application to operate in different environments.

Consider an automation tool that connects to an internal API. Your development environment might use a test API, while production connects to the actual enterprise API.

You don't want to modify your source code every time you switch environments. Instead, separate configuration from application logic.

**Common configuration methods:**
* Environment variables.
* `.env` files.
* JSON configuration files.
* YAML configuration files.
* Configuration management systems.
* Secret management services.

**Example:**

```python
import os

api_url = os.getenv("API_URL")

if not api_url:
    raise ValueError("API_URL is not configured")
```

The application retrieves its API endpoint from its environment rather than hardcoding it.

**Important concepts:**
* Development vs testing vs production.
* Configuration files.
* Environment variables.
* Configuration validation.
* Secrets and credentials.
* Environment-specific dependencies.
* Configuration drift.

> **Important:** Configuration and secrets are related but should not be treated identically. Passwords, API keys and tokens should be stored in appropriate secret-management systems rather than committed to Git.

---

### 1.6 Infrastructure as Code (IaC)

Infrastructure as Code is the practice of defining and managing infrastructure through machine-readable configuration files.

Traditionally, administrators might manually create servers, networks and other resources. With IaC, infrastructure can be described in code and provisioned consistently.

For example, imagine you need to create:
* An AWS virtual machine.
* A network interface.
* A security group.
* Storage.
* Appropriate access permissions.

Instead of manually configuring each resource, you define the desired infrastructure.

**Two important approaches:**
* **Declarative:** Describe what the desired end state should look like.
* **Imperative:** Describe the specific instructions required to reach that state.

#### Terraform
Terraform is an IaC tool that allows you to define infrastructure using configuration files.

**Example:**

```hcl
resource "aws_s3_bucket" "automation_storage" {
  bucket = "my-automation-storage-example"
}
```

This describes an AWS S3 bucket resource. Terraform then compares the declared configuration against its tracked infrastructure state and determines what changes are required.

**Important Terraform concepts:**
* Providers.
* Resources.
* Data sources.
* Variables.
* Outputs.
* Modules.
* State files.
* Plans.
* Applies.
* Infrastructure drift.

**Terraform workflow:**

```text
   Write configuration
            │
            ▼
     terraform init
            │
            ▼
     terraform plan
            │
            ▼
  Review proposed changes
            │
            ▼
     terraform apply
            │
            ▼
 Infrastructure provisioned
```

Terraform is particularly relevant to Platform Engineering because it allows infrastructure to be version-controlled, reviewed and reproduced.

---

### 1.7 Linux-Based Deployment

Linux-based deployment means running applications and automation tools on Linux systems rather than relying exclusively on Windows machines.

This is important because Linux is widely used for:
* Cloud infrastructure.
* Servers.
* Containers.
* Application hosting.
* CI/CD runners.
* Automation platforms.

**Important Linux concepts:**

* **Process management**  
  Understand how Linux starts, manages and terminates processes.  
  *Commands:* `ps`, `top`, `htop`, `kill`, `pgrep`

* **Service management**  
  Understand how background services are managed.  
  *Commands:* `systemctl`, `systemctl status`, `systemctl start`, `systemctl stop`, `systemctl enable`

* **Permissions**  
  Understand:
  * File ownership.
  * Users and groups.
  * Read, write and execute permissions.
  * `chmod`.
  * `chown`.
  * `sudo`.

* **Environment configuration**  
  Understand:
  * Environment variables.
  * Shell profiles.
  * Configuration files.
  * `PATH`.
  * Working directories.

* **Application execution**  
  Understand:
  * Executable files.
  * Shell scripts.
  * Background processes.
  * Process exit codes.
  * Standard output and error.
  * Application logs.

**Example:**  
You have a Python automation tool called `automation.py`. On Linux, you might execute:

```bash
python3 automation.py
```

Or configure it to run through a `systemd` service.

The important thing is understanding how applications execute and operate independently of an interactive user session.

---

### 1.8 Cloud Execution Environments

Cloud execution environments allow applications and automation workloads to run on cloud infrastructure.

Instead of hosting everything on physical hardware or local machines, you can leverage cloud services.

Using AWS as an example:

| AWS service | Purpose |
| :--- | :--- |
| EC2 | Virtual machines |
| Lambda | Serverless execution |
| S3 | Object storage |
| IAM | Identity and permissions |
| Systems Manager | Managing AWS infrastructure |
| CloudWatch | Monitoring and logging |
| EventBridge | Event-driven automation |

**Important concepts:**
* **Compute:** Where your application executes.
* **Storage:** Where application data and files are stored.
* **Networking:** How systems communicate.
* **IAM:** Which identities can access which resources.
* **Serverless:** Running workloads without managing the underlying server infrastructure directly.
* **Event-driven architecture:** Applications execute in response to events rather than only scheduled requests.

**Example:**  
Imagine an automation process that checks uploaded files:
1. A file is uploaded to S3.
2. An event triggers AWS Lambda.
3. Lambda executes Python code.
4. The file is validated.
5. The result is logged in CloudWatch.

This is an example of event-driven cloud automation.

---

## Chapter 2: APIs and Data Handling
*Enterprise automation foundation*

### 2.1 What is an API?

API stands for Application Programming Interface.

An API provides a defined way for different software applications to communicate and exchange information. Think of an API as an interface between two systems.

For example, an automation application might need information from an employee management system. Instead of manually accessing that system, your application can communicate with its API.

**Basic communication flow:**

```text
  Automation application (Python / PowerShell)
                      │
           HTTP request / response
                      ▼
                 API server
 (Processes requests and applies business logic)
                      │
                      ▼
         Database / external service
```

The automation application sends a request, the API processes it and returns a response.

---

### 2.2 REST APIs

REST stands for Representational State Transfer.

It is an architectural style commonly used to build web APIs. REST APIs typically use HTTP to allow applications to interact with resources.

A resource might represent:
* An employee.
* A workstation.
* A user account.
* A department.
* A service.
* A configuration.

For example:
```text
https://api.example.com/users
```
This endpoint represents a collection of users.

A specific user might be accessed through:
```text
https://api.example.com/users/123
```

**Important REST concepts:**
* Resources.
* Endpoints.
* Client-server architecture.
* Stateless communication.
* HTTP methods.
* Resource representations.
* Request and response structures.

REST is commonly used in enterprise automation because it provides a standard way for applications to interact with external systems.

---

### 2.3 HTTP Methods

HTTP methods indicate what action a client wants to perform on a resource.

| Method | Purpose | Example |
| :--- | :--- | :--- |
| `GET` | Retrieve information | Get employee details |
| `POST` | Create or submit information | Create a user |
| `PUT` | Replace a resource | Replace configuration |
| `PATCH` | Partially update a resource | Change email address |
| `DELETE` | Remove a resource | Delete a record |

**A critical distinction:**
* `PUT` generally represents replacing a resource.
* `PATCH` generally represents modifying selected fields.

The exact behaviour depends on the API implementation.

**Examples:**
* `GET /users/123` — Requests information about user 123.
* `POST /users` — Submits a request to create a user.
* `PATCH /users/123` — Requests an update to selected fields belonging to user 123.

---

### 2.4 HTTP Status Codes

Status codes communicate the result of an HTTP request. They are divided into five categories:

| Range | Meaning |
| :--- | :--- |
| `1xx` | Informational |
| `2xx` | Success |
| `3xx` | Redirection |
| `4xx` | Client-side error |
| `5xx` | Server-side error |

**Important codes to understand:**

| Code | Meaning |
| :--- | :--- |
| `200` | OK |
| `201` | Created |
| `202` | Accepted |
| `204` | No Content |
| `301` | Moved Permanently |
| `400` | Bad Request |
| `401` | Unauthorised |
| `403` | Forbidden |
| `404` | Not Found |
| `409` | Conflict |
| `429` | Too Many Requests |
| `500` | Internal Server Error |
| `502` | Bad Gateway |
| `503` | Service Unavailable |
| `504` | Gateway Timeout |

> **Note:** A successful HTTP response does not necessarily mean your business operation achieved its intended outcome. You should also inspect the response body and verify the resulting state where appropriate.

---

### 2.5 JSON and XML

APIs need a way to represent and exchange structured data. Two common formats are JSON and XML.

#### JSON
JSON stands for JavaScript Object Notation. It is widely used in modern REST APIs.

**Example:**

```json
{
  "employee_id": 123,
  "name": "John",
  "department": "IT",
  "active": true
}
```

JSON supports:
* Objects.
* Arrays.
* Strings.
* Numbers.
* Booleans.
* Null values.

An object contains key-value pairs. An array contains an ordered collection of values.

#### XML
XML stands for Extensible Markup Language. It represents structured data through nested elements.

**Example:**

```xml
<employee>
  <employee_id>123</employee_id>
  <name>John</name>
  <department>IT</department>
  <active>true</active>
</employee>
```

**JSON vs XML:**

| JSON | XML |
| :--- | :--- |
| Generally lightweight | Generally more verbose |
| Uses objects and arrays | Uses nested elements |
| Common in REST APIs | Common in enterprise integrations |
| Easy to work with in Python | Supports attributes and namespaces |

You should be comfortable reading, parsing, validating and transforming both formats.

---

### 2.6 Authentication Tokens

When an application communicates with an API, the API may require proof of identity. This is API authentication.

One common approach is using access tokens. A token is a credential issued to an application or user after successful authentication. The application then includes that token in subsequent requests.

**Example:**

```http
GET /users/123
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The API validates the token before deciding whether to process the request.

**Important concepts:**
* Access tokens.
* Refresh tokens.
* Bearer authentication.
* Token expiration.
* Token scopes.
* OAuth 2.0.
* OpenID Connect.
* API keys.
* Token revocation.

#### OAuth 2.0
OAuth 2.0 is an authorisation framework that allows applications to obtain limited access to resources.

For example, an automation application may need permission to read employee information without being granted unrestricted access to an entire system.

Understand these grant types:
* Client Credentials.
* Authorisation Code.
* Device Authorisation Grant.

For enterprise machine-to-machine automation, **Client Credentials** is particularly worth understanding.

> **Security note:** Never hardcode tokens into scripts or commit them to repositories. Tokens should be retrieved securely and protected throughout their lifecycle.

---

### 2.7 API Requests and Responses

An HTTP request contains several possible components:
* Request method.
* URL.
* Headers.
* Query parameters.
* Request body.

A response can contain:
* Status code.
* Response headers.
* Response body.

**Example using Python:**

```python
import requests

url = "https://api.example.com/users/123"
response = requests.get(
    url,
    timeout=10
)

print(response.status_code)
print(response.json())
```

The `requests` library handles the HTTP communication.

**PowerShell equivalent:**

```powershell
$uri = "https://api.example.com/users/123"
$response = Invoke-RestMethod -Uri $uri -Method Get
$response
```

**Important concepts:**
* Request headers.
* Query parameters.
* Request payloads.
* Response parsing.
* HTTP timeouts.
* Connection errors.
* Authentication headers.
* Response validation.

---

### 2.8 Pagination and Rate Limits

APIs sometimes return large amounts of information. Imagine requesting all employee records from an enterprise system containing 50,000 employees. Returning everything in one response could be inefficient.

#### Pagination
Pagination divides large datasets into smaller sections called pages.

For example:
```http
GET /employees?page=1&limit=100
GET /employees?page=2&limit=100
GET /employees?page=3&limit=100
```

Some APIs use:
* Page numbers.
* Offset and limit.
* Continuation tokens.
* Cursor-based pagination.

Your automation should continue retrieving data until there are no more results.

#### Rate limiting
Rate limiting restricts how many API requests a client can make within a given period.

For example, an API might permit 100 requests per minute. Exceeding that limit may result in:
```text
429 Too Many Requests
```

**Important concepts:**
* Request quotas.
* Rate limits.
* Pagination.
* Retry mechanisms.
* Exponential backoff.
* API throttling.
* Concurrency limits.

---

### 2.9 Data Validation

Data validation ensures that information meets predefined requirements before an application processes it.

Imagine an automation tool receives this employee record:

```json
{
  "employee_id": "",
  "email": "invalid-email",
  "department": null
}
```

The data is structurally valid JSON, but the values may be invalid for your application.

Validation checks things such as:
* Required fields.
* Data types.
* Empty values.
* String formats.
* Numeric ranges.
* Allowed values.
* Duplicate records.
* Business rules.

**Two important distinctions:**
* **Syntactic validation:** Is the data correctly structured?
* **Semantic validation:** Does the data make sense in the business context?

For example, an employee ID might be a valid string syntactically but still refer to an employee who does not exist.

---

### 2.10 Webhooks

A webhook is a mechanism through which one application sends an HTTP request to another application when a particular event occurs.

Unlike polling, where an application repeatedly asks whether something has changed, webhooks allow the source system to notify the receiving system.

**Polling example:**
```text
Automation application
         │
         ▼
Check for new requests
         │
         ▼
        Wait
         │
         ▼
    Check again
```

**Webhook example:**
```text
       An event occurs
              │
              ▼
Source system sends HTTP request
              │
              ▼
Receiving application processes event
```

**Common use cases:**
* New employee created.
* Ticket status changed.
* Payment processed.
* Deployment completed.
* File uploaded.

**Important concepts:**
* Event-driven architecture.
* Webhook endpoints.
* HTTP POST requests.
* Payload validation.
* Signature verification.
* Duplicate event handling.
* Retry delivery.
* Event ordering.

Webhooks are particularly useful when you want automation to react to events rather than constantly check for changes.

---

## Chapter 3: Identity and Access Management (IAM)
*Enterprise systems foundation*

This is especially relevant to enterprise IT automation because automation frequently needs to interact with user accounts, devices, applications and permissions.

### 3.1 Active Directory Fundamentals

Active Directory (AD) is Microsoft's directory service used to manage identities, computers, groups and other network resources within a Windows domain environment.

It allows organisations to centrally manage access to their IT resources.

**Important AD components:**
* **Domain:** A logical administrative boundary containing users, computers and other resources.
* **Domain Controller (DC):** A server responsible for providing directory services and handling domain authentication.
* **Organisational Unit (OU):** A container used to organise directory objects and apply administrative policies.
* **Users:** Objects representing individual identities.
* **Groups:** Collections of users or other objects used to manage permissions.
* **Group Policy:** A mechanism for centrally applying configuration and security policies to users and computers.
* **Forest:** A collection of one or more domains sharing a common directory structure and trust framework.

**Example structure:**

```text
Company Domain
├── IT Department OU
│   ├── IT Support Group
│   ├── IT Administrators Group
│   └── Employee Account
└── Finance Department OU
    └── Finance Group
```

**Useful PowerShell commands:**

```powershell
Get-ADUser -Identity username
Get-ADGroup -Identity "IT Support"
Get-ADComputer -Identity "WORKSTATION01"
Get-ADUser -Filter *
```

These commands require the appropriate Active Directory module and permissions. Understand how to retrieve, inspect and manage directory objects.

---

### 3.2 LDAP Basics

LDAP stands for Lightweight Directory Access Protocol. It is a protocol used to access and manage directory information. Active Directory supports LDAP.

LDAP allows applications to query directory information such as:
* Users.
* Groups.
* Computers.
* Email addresses.
* Organisational units.
* Directory attributes.

**LDAP directory structure:**  
LDAP organises information hierarchically. For example:

```text
DC=company,DC=com
   |
   +-- OU=Employees
   |      |
   |      +-- CN=John Smith
   |
   +-- OU=IT
          |
          +-- CN=IT Support
```

**Important LDAP terminology:**

| Term | Meaning |
| :--- | :--- |
| `DN` | Distinguished Name |
| `CN` | Common Name |
| `OU` | Organisational Unit |
| `DC` | Domain Component |
| `Attribute` | Property of an object |
| `Filter` | Criteria used to find objects |
| `Bind` | Establishing an LDAP session |

**Example DN:**
```text
CN=John Smith,OU=Employees,DC=company,DC=com
```
This identifies an object within the directory hierarchy.

**LDAP operations:**
* **Bind:** Authenticate to the directory.
* **Search:** Retrieve matching objects.
* **Add:** Create an object.
* **Modify:** Change attributes.
* **Delete:** Remove an object.
* **Unbind:** Close the session.

**LDAP ports:**

| Port | Purpose |
| :--- | :--- |
| `389` | LDAP |
| `636` | LDAPS |
| `3268` | Global Catalog |
| `3269` | Global Catalog over SSL/TLS |

LDAPS protects LDAP communication using TLS.

---

### 3.3 Authentication vs Authorisation

These are two fundamental security concepts.

* **Authentication answers:** Who are you?
* **Authorisation answers:** What are you allowed to do?

Consider an employee accessing an internal IT application:
1. The employee provides credentials.
2. The system verifies their identity.
3. The system determines their permissions.
4. The application allows or denies specific actions.

Authentication does not automatically grant access to every resource.

**Authentication examples:**
* Passwords.
* Multi-factor authentication.
* Certificates.
* Kerberos tickets.
* Access tokens.
* Biometric authentication.

**Authorisation examples:**
* Reading files.
* Modifying configurations.
* Accessing databases.
* Managing user accounts.
* Deploying applications.

**Important concepts:**
* Identity verification.
* Access control.
* Permissions.
* Authentication factors.
* Single Sign-On (SSO).
* Multi-Factor Authentication (MFA).
* Session management.

---

### 3.4 Kerberos Fundamentals

Kerberos is a network authentication protocol designed to authenticate users and services securely. It is widely used within Active Directory environments.

Instead of repeatedly transmitting a user's password to every service, Kerberos uses tickets to establish authenticated sessions.

**Main components:**
* **Client:** The user or application requesting access.
* **Key Distribution Center (KDC):** The trusted authority responsible for issuing Kerberos tickets. The KDC has two major logical services:
  * Authentication Service (AS).
  * Ticket Granting Service (TGS).
* **Service:** The resource the client wants to access.

**Simplified authentication process:**
1. Client requests authentication
2. KDC issues Ticket Granting Ticket (TGT)
3. Client requests service ticket
4. KDC issues service ticket
5. Client presents ticket to service

**Important concepts:**
* Ticket Granting Ticket (TGT).
* Service tickets.
* KDC.
* Ticket expiration.
* Mutual authentication.
* Service Principal Names (SPNs).
* Time synchronisation.
* Kerberos delegation.

> **Troubleshooting tip:** One particularly useful troubleshooting concept is time synchronisation. Kerberos authentication is sensitive to clock differences between participating systems.

---

### 3.5 RBAC (Role-Based Access Control)

RBAC is an access-control model where permissions are assigned to roles rather than individually assigning permissions to every user.

Imagine an organisation with three roles:

| Role | Permissions |
| :--- | :--- |
| IT Support | Read diagnostics, troubleshoot workstations |
| IT Administrator | Manage systems and configurations |
| Developer | Access development environments |

Users are assigned roles, and those roles determine their permissions.

**Why RBAC is useful:**
* Centralised permission management.
* Consistent access control.
* Easier employee onboarding.
* Easier employee offboarding.
* Reduced permission-management complexity.
* Better auditing.

**Important concepts:**
* Roles.
* Permissions.
* Users.
* Role assignments.
* Role hierarchies.
* Separation of duties.
* Role inheritance.

Understand the difference between RBAC and directly assigning individual permissions.

---

### 3.6 Service Accounts

A service account is an identity used by an application, service or automated process rather than a human user.

For example, an automation tool might need to query Active Directory every morning. Instead of relying on an employee's personal account, it can use a dedicated service identity.

**Why service accounts exist:**
* Applications need identities.
* Automated tasks need permissions.
* Services must authenticate to other systems.
* Processes should operate independently of individual employees.

**Important concepts:**
* Dedicated identities.
* Non-interactive accounts.
* Service permissions.
* Account ownership.
* Credential rotation.
* Account expiration.
* Auditability.
* Managed Service Accounts.

#### Managed Service Accounts
Microsoft provides Managed Service Accounts and Group Managed Service Accounts (gMSAs). These help reduce manual password management for services operating within supported Windows domain environments.

A gMSA can have its password managed automatically by Active Directory.

---

### 3.7 Secrets Management

Secrets management concerns the secure storage, distribution, use and rotation of sensitive authentication information.

**Examples of secrets:**
* Passwords.
* API keys.
* Access tokens.
* Private keys.
* Database credentials.
* Certificates.

Consider an automation script that connects to an internal API.

**A bad implementation:**
```python
API_TOKEN = "my-secret-token"
```
This exposes the credential in the source code.

A better approach is to retrieve the secret from a secure source at runtime.

**Important concepts:**
* Secret storage.
* Secret retrieval.
* Encryption at rest.
* Encryption in transit.
* Credential rotation.
* Secret expiration.
* Access auditing.
* Secret revocation.
* Environment variable limitations.

**Tools worth exploring:**
* AWS Secrets Manager.
* Azure Key Vault.
* HashiCorp Vault.
* Windows Credential Manager.
* PowerShell SecretManagement.

---

### 3.8 Least Privilege

The Principle of Least Privilege states that an identity should receive only the permissions necessary to perform its intended function.

Imagine an automation tool that only needs to retrieve workstation information. It should not require full domain administrator privileges.

Giving it excessive permissions increases the potential impact of:
* Compromised credentials.
* Software vulnerabilities.
* Programming mistakes.
* Unintended operations.
* Malicious activity.

**Important concepts:**
* Permission boundaries.
* Privilege escalation.
* Administrative accounts.
* Just-in-Time access.
* Just Enough Administration (JEA).
* Role separation.
* Audit trails.
* Periodic access reviews.

**Practical example:**  
An automation tool that creates user accounts may need permission to create users in a specific organisational unit. It does not necessarily need unrestricted permission to modify every object in the entire Active Directory domain.

That's least privilege in practice.

---

## How the three chapters connect

These areas aren't independent. They form an interconnected system.

Consider an enterprise automation application that provisions employee accounts:

1. **APIs and Data Handling** — *Receives employee information*  
   Accepts a request through an API, validates JSON and processes the submitted data.
2. **Identity and Access Management** — *Establishes authorised access*  
   Authenticates using a service identity and checks whether it has the required permissions.
3. **Deployment and Orchestration** — *Executes the workflow*  
   Runs the application, coordinates tasks and manages its execution environment.
4. **Result** — *Employee account provisioned*  
   The application verifies the outcome and records the execution.

### Suggested learning order

I would study them in this order:

| Order | Topic | Why |
| :--- | :--- | :--- |
| 1 | REST APIs and HTTP | Understand system communication |
| 2 | JSON and data validation | Understand the information being exchanged |
| 3 | Authentication and authorisation | Understand secure access |
| 4 | Active Directory and LDAP | Understand enterprise identity systems |
| 5 | Kerberos and service accounts | Understand enterprise authentication |
| 6 | Secrets management and RBAC | Understand secure automation |
| 7 | Scheduled execution | Understand automated execution |
| 8 | Linux deployment | Understand application execution environments |
| 9 | Docker | Understand application packaging |
| 10 | Task orchestration | Understand coordinated workflows |
| 11 | CI/CD | Understand automated software delivery |
| 12 | Terraform and cloud | Understand infrastructure provisioning |

> **My advice:** Don't try to master everything immediately. Read each section, understand the underlying concept, then investigate how it appears in PowerShell, Python or Linux.
>
> A particularly useful milestone would be being able to explain how an application authenticates with an API, retrieves data, performs an operation using a restricted service identity, and executes reliably through a scheduled or orchestrated workflow.
>
> That's a genuinely useful foundation for both enterprise IT automation and your eventual Platform Engineering direction.