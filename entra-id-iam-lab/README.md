# Microsoft Entra ID – Identity & Access Management Lab

## 🎯 Objective

To practise identity and access management in Microsoft Entra ID (formerly Azure AD): creating users and security groups, assigning an administrative role, and testing how role-based access control (RBAC) and least privilege work in practice.

## 🧰 Environment

- Microsoft Entra ID (Free tier)
- Microsoft Entra admin centre
- Separate browser session (InPrivate/Incognito) for testing a second user's access

## 🪜 Steps

### 1. Created test users
- Created test user accounts in the Entra admin centre.

### 2. Created security groups and managed membership
- Created security groups and added test users as members.
- Reviewed group membership and owners.

### 3. Assigned the Groups Administrator role
- Assigned the built-in **Groups Administrator** role to one test user.
- Reviewed which permissions this role includes, and which it does not.

### 4. Tested role-based permissions
- Signed in as the test user in a **separate browser session**.
- Confirmed the user **could** manage groups and **could not** perform actions outside the role.

## ✅ Results

- Users and groups were created and managed successfully.
- The Groups Administrator role gave the test user only the permissions needed to manage groups, demonstrating **least privilege** in practice.

## 💡 What I learned

- How **RBAC** in Entra ID limits administrative access to specific tasks.
- Why organisations should assign the **least privileged role** needed, rather than Global Administrator.
- How joiner, mover and leaver processes work at identity level.
- How to verify permissions by testing from the user's own perspective.

## 🔜 Next steps

- Explore Conditional Access and multi-factor authentication (MFA).
- Review sign-in and audit logs for user and role changes.
