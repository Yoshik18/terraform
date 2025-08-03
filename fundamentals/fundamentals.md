# What is Terraform?

Terraform is an open-source, cloud-agnostic Infrastructure as Code (IaC) tool created by HashiCorp.

## Key Features

- Declarative configuration using HashiCorp Configuration Language (HCL)
- Cloud agnostic - works with AWS, Azure, GCP, Kubernetes, and 1000+ providers
- State management - tracks infrastructure state
- Plan and predict changes before applying
- Dependency management - automatically handles resource dependencies
- Terraform Registry - public repository of modules and providers

### Notable Capabilities

- Installable modules for reusable infrastructure components
- Execution plans to preview changes
- Resource dependency graphing
- Remote state storage via Terraform Cloud
- Infrastructure provisioning in familiar languages (via CDK integration)



## Infrastructure as Code (IaC) Concepts

### The Problem with Manual Configuration

- Human error - easy to misconfigure services
- State management - hard to track expected configuration state
- Knowledge transfer - difficult to share configuration knowledge
- Compliance - challenging to maintain consistent configurations

### Benefits of IaC

- Automation - scripted infrastructure provisioning
- Version control - infrastructure as blueprints
- Repeatability - consistent deployments
- Collaboration - shareable and reviewable infrastructure code



## Terraform Certification Overview - as of Aug'2025

**HashiCorp Terraform Associate (Version 003)**

- Duration: 1 hour (60 minutes)
- Questions: ~57 questions
- Passing Score: ~70%
- Cost: ~$70 USD
- Validity: 24 months
- Format: Multiple choice, multiple answer, fill-in-the-blank

### Question Types

- CLI commands and flags
- Configuration syntax
- Code interpretation
- Practical implementation scenarios

### Study Recommendations

- Beginners: 30+ hours (new to IaC)
- Experienced: 12+ hours (familiar with IaC tools)
- General guideline: 1-2 hours/day for 14 days



## IaC Tools Comparison

### Declarative vs Imperative

#### Declarative Tools (What you see is what you get):

- Azure: ARM Templates, Azure Blueprints
- AWS: CloudFormation
- GCP: Cloud Deployment Manager
- Multi-cloud: Terraform
- Language: JSON, YAML, XML, HCL
- Characteristics: Explicit, verbose, zero chance of misconfiguration

#### Imperative Tools (Say what you want, rest is filled in):

- AWS: CDK (Cloud Development Kit)
- Multi-cloud: Pulumi
- Language: Python, JavaScript, TypeScript, Go
- Characteristics: Programming languages, more flexible, implicit defaults

### Terraform's "Declarative Plus" Approach

Terraform combines declarative syntax with imperative-like features:

- For loops and dynamic blocks
- Complex data structures
- Built-in functions
- Local values and variables



## Infrastructure Lifecycle

### Day 0, Day 1, Day 2 Methodology

- Day 0: Planning and designing infrastructure
- Day 1: Developing, iterating, and testing infrastructure
- Day 2: Live production, maintenance, and monitoring

### IaC Advantages

- Reliability: Idempotent, consistent, repeatable, predictable
- Manageability: Mutation via code, minimal change revisions
- Sensibility: Avoid financial/reputational losses



## Key Concepts

### Idempotency

Critical concept: No matter how many times you run your IaC, you always end up with the same expected state.

**Example:**

- Non-idempotent: Deploy 2 VMs → Update config → Deploy again = 4 VMs total
- Idempotent: Deploy 2 VMs → Update config → Deploy again = 2 VMs (modified)



### Configuration Drift

**Definition:** When provisioned infrastructure has unexpected configuration changes.

**Causes:**

- Manual adjustments by team members
- Malicious actors
- Side effects from APIs, SDKs, or CLI tools

**Solutions:**

- Detection: Compliance tools, Terraform state files
- Correction: Terraform refresh/plan commands, compliance remediation
- Prevention: Immutable infrastructure, GitOps workflows



### Immutable Infrastructure

**Principle:** Always create and destroy, never reuse or modify.

**Implementation:**

- Bake AMI images or containers
- Use tools like Packer, AWS Image Builder
- Blue-green deployment strategies
- Golden images for consistency



### GitOps

**Methodology:** Use Git repository to manage infrastructure changes with formal review process.

**Workflow:**

- Infrastructure code in Git repository
- Pull request for changes
- Peer review and approval
- Automated deployment trigger
- Infrastructure updates



## HashiCorp Ecosystem

HashiCorp specializes in managed open-source tools for large-scale, service-oriented software installations.

### Key Products

- Terraform: Infrastructure as Code
- Vault: Secret management and identity-based access
- Consul: Service mesh for secure service segmentation
- Nomad: Task scheduling and deployment
- Packer: Virtual machine image building
- Boundary: Secure remote access
- Vagrant: Development environment virtualization
- Waypoint: Modern build, deploy, and release workflows

### HashiCorp Cloud Platform (HCP)

Unified platform for accessing HashiCorp products with cloud-agnostic, multi-cloud focus.