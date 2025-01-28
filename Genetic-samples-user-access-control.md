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


 