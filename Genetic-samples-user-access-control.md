# User access control

The database allow for multiple different levels of sample data "visibility" to other users. This can be achieved trough combining access control to the sample based on two criteria:
 1. access control for individual users
 2. access control for groups of users (organizations)

Access to data is granted to each sample. There is a spectrum of options for sharing the data the to extermes being: Data is available only to the users who uploaded the sample <-> Data is avalible to all users of the mbase portal.


![user_organization.svg.drawio.svg](uploads/1c7e7337a19b918c40d5f716a95dc699/user_organization.svg.drawio.svg)


User has access permissions for the data:

1. uploaded by user
2. uploaded by user from other organisation where I am a member
3. uploaded by user from other organisation where he is not a member but the data are shared with one of the organisations where he is a member (shared with me)

The data can be shared. User can share his own data and data of the organisations where he is administrator.
- show my private data
- show my data shared with others
- data of others shared with me or my organisations

## Access control setup

Without any specific actions the samples metadata and/or genotype data are visible just to the user that uploaded the data. To make your data visible to others you must share it with a group of users (organization) or individual users.

> **IMPORTANT NOTE**  
> Even if the user is member of one or many organizations the **data** the user uploads is **not automatically shared** with all the users that are a part of the organization(s). To share the data with the users organization the user who uploads the data has to do this manualy.

### Sharing a single sample
Sample sharing for single sample can be done by the `User access` and `Organisation access` fields at the end of the [sample metadata entry form](https://github.com/divjalabs/mbase-genetics-wiki/wiki/Importing-sample-metadata#sample-entry-form).

![image](https://github.com/user-attachments/assets/6b0252e2-22ad-429a-80cd-802ed3b4647d)


![image](https://github.com/user-attachments/assets/aa499788-139f-483c-9d08-95760bfbe7a8)

If the user is entering the metadata trough the [entry form](https://github.com/divjalabs/mbase-genetics-wiki/wiki/Importing-sample-metadata#sample-entry-form) this is the optimal way to set user permissions.

### Sharing multiple samples at once
Sample sharing can also be achieved trough ![image](https://github.com/user-attachments/assets/bf280891-7c67-4792-8d96-1b4277e36408) menu.
The user must first select the samples to share by marking them with a checkmark. And than select the `Add access premissions` form the *Actions on slelected samples* menu.

![image](https://github.com/user-attachments/assets/f61cff11-77af-4302-b49c-4109a9fbdf56)

A new popup will open with the `User access` and `Organisation access` fields.

![Screenshot from 2025-02-25 13-40-41](https://github.com/user-attachments/assets/62352204-923a-400b-a92a-1a22bb200052)

# Data Ownership Licenses

The **Data Ownership License** or **Licence**  attribute  in the database defines the legal terms under which the data can be used, shared, or reproduced. It specifies the rights and restrictions imposed by the data owner on the use of genetic sample data. Each data provider must submit its own licence text and licence name.

A typical license statement may include details such as:  
- The entity responsible for data ownership and maintenance.  
- Restrictions on data sharing and reproduction without prior consent.  
- Contact information for requesting permission or further details.  

>**Example:**  
*This data belongs to the **Department of Wildlife Research and Conservation** and is managed and maintained by the **Greenwood Ecology Institute**. Data cannot be used or reproduced in any case without written consent from the data owners. For Terms of Use, please contact: John Doe, Phone: +1 555 123 4567, data.ownership@greenwoodecology.org*

**Why It Matters:**  
- Ensures clarity on data usage rights.  
- Protects sensitive genetic information.  
- Facilitates proper citation and acknowledgment.  

When importing data, specifying the correct license helps ensure compliance with data governance policies and informs users about the legal boundaries of data utilization.

**Adding New Licenses:**  
Licenses can be added only by the main administrator. To create a new license, you must contact the site administrator with the license details for approval and inclusion in the database.


 