   #ACTIVE DIRECTORY
#Simulated Active Directory Lab (Okta Universal Directory)
Browser-based IAM portfolio lab modelling Active Directory Organizational Unit (OU)- style security groups, and atttribute-driven membership using Okta Universal Directory


  SETUP
1. OU-Style Security Groups (Directory > Groups) - Navigated through the okta console to create groups for the most common departments you can find in any given company.
       - IT                                  - HR
       - Finance                             - Interns
       - Engineering  
   

2. Automation of basic group rules ( Directory > Groups > Rules) - After creating the groups, I automated a rule to automatically assign employees to their respective groups depending on their departments. This way, one does not have to keep adding Employees to their group manually as it could prove tiresome if the amount of employees are many.              

3. Verification & Audit Trail
- Provisioned test identifies and confirmed automatic group assignment without overrides.
- Verified dynamic reassignment by updating a user's `department` attribute and reviewing **Reports > System Log**.
i

          #USER ONBOARDING AND OFFBOARDING
   - This is the Joiner -> Mover -> Leaver cycle. The Joiner(On boarding) is the new guy in a company who is given specific attributes to determine what resources they can get access t       The Joiner was demonstrated in the previous project where we created groups and enforced rules to place employees to their respective departments.

   - The mover is a current employee who moves from one department to another. For example, the employee could be in the IT department but then moves to the Engineering          department. My work as an IAM analyst is to add them to the Engineering group and give them access to engineering resources and most importantly to remove access from       his/her former department.
 
   - Lastly, the Leaver. This is someone whose services are no longer required by the company. Therefore, any access they have to the company should be removed to prevent        unauthorized access, data theft and costly compliance violations once someone leaves an organization.
 
   - So we will simulate mover and leaver cycle.

1. MOVER (Transfer) - Updated an active user's department attribute on their profile. The user was named Mason Mount and was originally in the IT department. I went to their profile and edited the department section to Finance and automatically updated his department to Finance.

2. Leaver (Off boarding) - Selected a test user named Marcus Rashford and transitioned them via **More Actions > Suspend** (temporary lock), then **More Actions > Deactivate** (permanent offboarding). User sessions and sign-in access were revoked, and the account status moved to **Deactivated**. |
     
 

   
