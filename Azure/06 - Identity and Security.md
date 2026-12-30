---
tags: [az-900, identity, security]
---

# Identity, Access and Security

This domain contains several similar-sounding services. Learn the question each one answers.

## Microsoft Entra ID

Microsoft Entra ID (formerly Azure Active Directory) is Microsoft's cloud identity and access management service. It manages identities and supports authentication, single sign-on, multifactor authentication, application access and identity governance capabilities.

### Authentication vs authorization

- **Authentication:** prove who you are.
- **Authorization:** determine what you are allowed to do.

A successful sign-in does not automatically grant permission to manage Azure resources.

### SSO, MFA and passwordless

- **Single sign-on (SSO):** sign in once and access multiple applications without repeatedly authenticating.
- **Multifactor authentication (MFA):** require multiple types of evidence (for example, something you know plus something you have).
- **Passwordless:** authenticate without a traditional password, using methods such as security keys, authenticator-based methods or biometrics, depending on configuration.

### Conditional Access

Conditional Access evaluates signals and applies access decisions/policies. Conditions can include user/group, application, device state, location, risk and other supported signals. Controls can require MFA, require a compliant device, restrict access or block access.

Scenario cue: “Allow sign-in only from compliant devices / approved locations / require MFA” → **Microsoft Entra Conditional Access**.

Conditional Access is not the mechanism for limiting which Azure resources a user can modify after sign-in.

### External identities

Enables collaboration with people outside the organization, such as partners, suppliers and customers, using supported external identity scenarios.

### Microsoft Entra Domain Services

Provides managed domain services such as domain join, Group Policy, LDAP and Kerberos/NTLM compatibility for workloads that need traditional domain capabilities, without deploying and managing domain controllers yourself.

It is not identical to Microsoft Entra ID. Entra ID is the cloud identity platform; Domain Services provides managed traditional domain capabilities.

## Azure RBAC

Azure role-based access control determines **who can perform which actions on which Azure resources**.

A role assignment combines:
1. **Security principal** — user, group, service principal or managed identity.
2. **Role definition** — allowed actions (permissions).
3. **Scope** — where the permissions apply.

```text
Role assignment = Principal + Role + Scope
```

### Scope hierarchy

Management group → Subscription → Resource group → Resource.

Assignments at a broader scope are inherited by child scopes. Use the smallest practical scope to implement least privilege.

### Built-in role intuition

- **Owner:** full management including assigning access.
- **Contributor:** manage resources, but cannot grant access to others through role assignment.
- **Reader:** view resources, no management changes.
- **User Access Administrator:** manage user access to Azure resources.
- **Virtual Machine Contributor:** manage virtual machines, without broad network-resource administration.
- **Network Contributor:** manage network resources.

Role names and permissions are precise. Always read the role definition if a scenario has a subtle permission requirement.

### Critical distinction: RBAC vs Conditional Access

- “Can Alice create/delete this VM?” → RBAC.
- “Can Alice sign in from this device/location, and must she use MFA?” → Conditional Access.

Your earlier mock mistake was choosing Conditional Access for a VM/network authorization problem. That is the wrong layer: sign-in conditions are identity policy; resource actions are RBAC.

## Azure Policy

Azure Policy evaluates resource configurations against organizational rules. It can audit, deny, modify or deploy related configuration depending on the policy effect and scenario.

Examples:
- deny resources in unapproved regions;
- require a tag;
- audit whether resources use an approved SKU;
- enforce or remediate supported configuration requirements.

Policy is about **what configurations/resources are compliant**, not which user is allowed to perform an action.

### Policy vs RBAC

| Requirement | Correct feature |
|---|---|
| User can manage VMs but not networks | Azure RBAC |
| Block creation of resources in a disallowed region | Azure Policy |
| Require a tag on resources | Azure Policy |
| User must use MFA to sign in | Conditional Access |
| Determine whether deployed resources meet standards | Azure Policy |
| Determine whether a user can delete a storage account | Azure RBAC (plus locks/policy constraints as applicable) |

## Microsoft Defender for Cloud

Security posture management and workload protection. It helps assess security posture, identify recommendations and protect supported workloads against threats.

Exam cue: vulnerabilities, security posture, recommendations to harden workloads, threat protection → **Microsoft Defender for Cloud**.

## Azure Advisor

Personalized best-practice recommendations across categories such as cost, security, reliability, operational excellence and performance. It is an optimization/advisory service, not the primary threat protection service.

Your earlier mock confused Advisor with Defender for Cloud:
- Advisor: “How can I optimize this Azure environment?”
- Defender for Cloud: “What security risks exist, and how do I improve/protect workloads?”

## Zero Trust

“Never trust, always verify” is a useful shorthand. Verify explicitly, use least privilege, and assume breach. Apply identity, device, network, application and data protections rather than trusting a network location by default.

## Defense in depth

Layer security controls so that if one layer fails, other layers still reduce risk. Typical conceptual layers include physical, identity/access, perimeter, network, compute, application and data.

## Resource locks

Locks protect resources from accidental changes:
- **CanNotDelete:** authorized users can read and modify the resource, but cannot delete it while the lock applies.
- **ReadOnly:** users cannot modify or delete the resource through normal management operations while the lock applies.

Locks can be inherited from higher scopes. A sufficiently privileged user may remove a lock if they have permission to manage locks; do not confuse a lock with an immutable security boundary. A lock is not a substitute for backups or access control.

## Common traps

- RBAC ≠ Conditional Access.
- Azure Policy ≠ RBAC.
- Defender for Cloud ≠ Azure Advisor.
- ReadOnly ≠ CanNotDelete.
- MFA is an authentication control; RBAC is authorization.
