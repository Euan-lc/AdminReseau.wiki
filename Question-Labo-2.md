## 1. What is an Organisational Unit (OU)? What is it used for?  

The Organisational Unit (OU) is a key element in the organisational structure of a directory, mainly in the context of computer network management or Windows Active Directory domain administration.

Its main role is to organize and prioritize the various objects - be they users, groups, computers or other resources - within the directory or IT infrastructure. They are an indispensable tool for efficiently organizing, managing and securing resources within a directory or IT domain.

## 2. What is a GPO? What's it for?

A GPO, or "Group Policy Object", is a key element of group policy management in Windows environments. A GPO is a set of rules and settings that control the behavior of computers and users in a Windows Active Directory domain. 

GPOs can be used to simplify administration, apply security policies, deploy software and centrally manage many aspects of the IT environment, contributing to more efficient and consistent management of the IT infrastructure.

## 3. In User Groups, what's the difference between a Security Group and a Distribution Group? What are the possible scopes of a Security Group, and what does each scope correspond to?

1. Security Group:
 * Usage: Security Groups are mainly used to manage access to resources, such as shared files, printers, folders, etc. They are designed to control security and access authorizations. They are designed to control security and access authorizations. You can assign users or other groups to a Security Group to grant or deny them access to specific resources.
 * Possible scopes :
   * Local Security Group: Applicable only to the local computer.
   * Domain Local Security Group: Can contain users, groups and other domains.
   * Global Security Group: Can contain users and groups from the same domain.
   * Universal Security Group: Can contain users and groups from any domain in the forest.
2. Distribution Group:
 * Usage: Distribution Groups are primarily used to send emails to a group of people. They are not designed to control access to resources. When you send an email to a Distribution Group, the message is distributed to all members of the group.
 * Possible scopes :
   * Global Distribution Group: Can contain users and other groups from the same domain.
   * Universal Distribution Group: Can contain users and groups from any domain in the forest.

### Bibliograph

TechTarget - Organization Unit (OU) definition: https://www.techtarget.com/searchwindowsserver/definition/organizational-unit-OU (Date consulted: 2023-11-06)

OU creation - Microsoft Learn: https://learn.microsoft.com/en-us/entra/identity/domain-services/create-ou (Date consulted: 2023-11-06)

Netwrix Blog - Understanding GPOs : https://blog.netwrix.fr/2020/09/02/que-sont-la-strategie-de-groupe-et-les-objets-de-strategie-de-groupe-gpo/#:~:text=A%20object%20of%20strat%C3%A9gie%20of,user%20and%20a%20configuration%20computer. (Date consulted: 2023-11-06)

IT Connect - What is a Group Policy (GPO): https://www.it-connect.fr/chapitres/quest-ce-quune-strategie-de-groupe-ou-gpo/ (Date consulted: 2023-11-06)

Microsoft 365 Groups Comparison: https://learn.microsoft.com/en-us/microsoft-365/admin/create-groups/compare-groups?view=o365-worldwide (Date consulted: 2023-11-06)

Security Groups vs Distribution Groups - Netwrix Blog: https://blog.netwrix.com/2023/04/28/active-directory-security-groups-vs-distribution-groups/ (Date consulted: 2023-11-06)

Understanding Active Directory Security Groups: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups (Date consulted: 2023-11-06)

Understanding the scope of groups in Active Directory - Netwrix Blog: https://blog.netwrix.com/2022/10/19/group-scope-in-active-directory/ (Date consulted: 2023-11-06)

AD Group Types: Universal, Global, Domain Local: https://blog.netwrix.com/2023/05/09/ad-group-types-universal-groups-global-groups-domain-local-groups/ (Date consulted: 2023-11-06)

Understanding group types and scopes: https://www.serverbrain.org/active-directory-infrastructure-2003/understanding-group-types-and-scopes.html (Date consulted: 2023-11-06)

