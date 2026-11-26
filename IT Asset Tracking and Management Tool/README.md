## Asset Management Tool Using Microsoft Power Apps

The Power Apps-based Asset Management solution helps teams manage the complete asset lifecycle from one place. It reduces the need to switch between spreadsheets, SharePoint lists, forms, emails and Teams chats, and third-party tools by bringing complete asset lifecycle into a single solution. IT teams can add, assign, and manage assets throughout their lifecycle, while employees can view their assigned assets, submit return requests, and track the status of their requests from one application.

---
## Advantages of the Asset Tracking System

Here are the key benefits of the asset lifecycle tracker built with Power Apps:
- Offers role-based access, allowing users to view their owned assets and IT team to handle inventory, approvals, assignments, returns, and reassignments.
- Manage the complete asset lifecycle in one application with the ability to add and remove assets, assign and unassign assets, handle returns, process reassignments, and more.
- Provides a user-friendly experience with filters, summary cards, tables, colour-coded status indicators, and action buttons for quick navigation.
- Integrates with M365 connectors such as Power Automate, Outlook, SharePoint, Microsoft Teams, Office 365 Users, and Microsoft Entra ID to store asset data, automate workflows, and send instant notifications.
- Makes the application easily accessible by embedding it in Microsoft Teams and SharePoint pages.
- Allows organizations to customize the application using Power Fx and Canvas co-authoring to match their asset management requirements.
- Supports access across desktop, tablet, and mobile devices for a consistent experience anywhere.

## Features of the Asset Tracking Application

The asset management application consists of three main pages:

 1. My Assets
 2. Asset Overview
 3. Approval Center

### 1. My Assets: Your Hub for Assigned Assets and Requests
The **My Assets** page lets all users, including members of the designated IT security group view assigned assets, request new assets, return assets, and track their requests in one place.

The page displays asset details such as Request ID, Asset ID, Category, Type, Quantity, Assigned On, Expected Return Date, Returned On, Status, and Actions. Users can filter requests by status, view manager comments and approval notes, and quickly identify assets that are overdue by 'n' number of days.

Different statuses are used to track asset requests and return process, including:
- *Asset Requested*, *Asset Approved*, and *Asset Rejected* for assets requested by users.
- *Return Requested*, *Return Approved*, and *Return Rejected* when users initiate an asset return.
- *Directly Assigned* for assets assigned by the IT team without a user request.
- *Direct Return Requested* when the IT team initiates a return request for an assigned asset.
- *Returned* after the employee confirms the asset has been physically handed over.

Here's a preview of the 'My Assets' page.

![My Assets Page](https://blog.admindroid.com/wp-content/uploads/2026/09/My-Assets-page-to-view-and-manage-assigned-assets-1024x575.png)

#### Request a New Asset
When employees need a new asset, they can click **+ Request Asset** to open the request form. The app automatically fills the logged-in user's name and department from Entra ID. If the department isn't configured in Entra ID, the request can't be submitted until it's added.

Users can request only assets that are currently available in the inventory. After selecting an *Asset Category*, the form displays only the asset types mapped to that category. Users then enter the required quantity and business justification. If they aren't sure which specific asset should be assigned, they can leave *Asset Name* blank and let the approver select it during approval.

Once submitted, the request is sent to the *Approval Center* for review.

#### Edit or Withdraw an Asset Request
While a request is pending, users can edit or withdraw it if they selected the wrong category, type, quantity, or no longer need the asset.
- **Edit the request and send it again:** Update the quantity, expected return date, or business justification. The request is automatically updated in the Approval Center.
- **Withdraw the request entirely:** Cancel the pending request before approval. It is removed from the Approval Center.

#### Return an Assigned Asset
Users can also initiate the return process directly from the *My Assets* page by selecting **Return this item**, choosing a return reason, adding comments if needed, and submitting the request. The request is sent to the Approval Center, and the IT team is notified through Microsoft Teams and Outlook. Pending return requests can also be withdrawn before approval.

After the return request is approved and the asset is physically handed over, users can click **Returned** and confirm the handover. For assets assigned in multiple quantities, users can return only the required quantity along with justification on returning fewer items while keeping others. Once confirmed, the asset is marked as **Returned**, unassigned from the employee, and added to the inventory.

### 2. Asset Overview: The IT Workspace for Asset Inventory Management

The **Asset Overview** page is available only to members of the IT team, where they can manage asset inventory, assignments, returns, and inventory updates from one place.  

This page includes:
 - Summary cards showing the counts of total, assigned, and available assets.
 - Quick actions to add assets, assign assets, view returned assets, and access assets moved to trash.
 - Inventory table to view asset details and perform asset management actions like edit, assign this asset, and request to return.
 - Filters to search the inventory by Asset Name, Assigned To, and Category, with support for multiple filter conditions and a *Clear filters* option.

Here's how the 'Asset Overview' page looks:
![Asset Overview page](https://blog.admindroid.com/wp-content/uploads/2026/09/Asset-Overview-page-to-manage-inventory-1024x573.png)

#### Add an Asset to the Inventory 

Click **Add Asset** to create a new inventory item by entering the asset name, category, type, quantity, purchase details, and asset condition. Assets can be marked as *New* or *Used* during creation.

The IT team can create a new category with its first asset type or add new asset types to an existing category directly from the form. The form also shows Total, Available, and Assigned counts for the selected asset.
![Add asset form in asset management tool](https://blog.admindroid.com/wp-content/uploads/2026/09/Add-asset-form-in-asset-management-tool-1024x577.png)

#### Assign and Manage IT Asset to Users
Once asset is added, IT team can select **Assign Asset** to assign available assets to employees. For returnable assets, such as temporary access cards, admins can enable *Is Returnable* and set an *Expected Return Date* during assignment.  

The **Select an action** menu lets the IT team:
- **Edit:** Update inventory details (asset name, quantity, purchase information, and condition) or assignment details (expected return date and assignment notes), depending on the asset's current status.
- **Assign this Asset:** Assign a specific unassigned asset to an employee.
- **Request to Return:** Request an assigned asset to be returned or withdraw the request if it's no longer required.
- **Delete:** Move retired, decommissioned, damaged, or mistakenly added assets to trash. Deleted assets can be restored later from the *Assets Moved to Trash* page.

#### Returned Assets and Reassignments

The *Returned Assets* page shows all assets returned by employees. From here, the IT team can quickly reassign returned assets to the same employee or a different employee based on business requirements.

### 3. Approval Center: Review Employee Asset & Return Requests in One Place

The **Approval Center** is available only to members of the IT team. It provides a single place to review, approve, reject, and manage asset and return requests.

The page includes two tabs:
- **Asset Requests:** Review asset requests with details such as Asset Category, Asset Type, Requested By, Quantity, Needed From, and Business Justification. Approvers can approve or reject requests, add notes, and approve fewer items than requested.
- **Return Requests:** Review return requests with details such as Asset Category, Asset Type, Requested By, Return Reason, and Quantity. Approvers can approve or reject returns, add comments, and approve returns for only the required quantity while keeping the remaining assets assigned to the employee.

##### Email and Microsoft Teams Notifications

The app automatically sends email and Microsoft Teams notifications for key asset lifecycle events, including asset requests, assignments, approvals, rejections, return requests, return approvals, and withdrawn requests. This keeps employees and the IT team informed at every stage.

Take a look at the 'Approval Center' page.

![Approval Center Page](https://blog.admindroid.com/wp-content/uploads/2026/09/Approval-Center-page-to-manage-approvals-1024x577.png)

For more details, refer to: <https://blog.admindroid.com/asset-management-tool-using-power-apps/>

---

## How the Asset Lifecycle Tracker App Works

Here is the simple workflow of the Power Apps-based asset tracking software.

1. The IT team adds a new asset to the inventory from the *Asset Overview* page by entering the required asset details. Once added, the asset becomes available for assignments and asset requests.
2. When an employee needs an asset, they submit a request from the *My Assets* page. The request is sent to the *Approval Center* for review. 
3. The IT team reviews the request in the *Approval Center* and selects the asset to assign. For returnable assets, they set the expected return date. If the requested quantity is more than one, they can adjust the quantity if needed and approve or reject the request. Once the request is processed, the employee receives email and Microsoft Teams notifications.
4. When the employee is done using the asset or the asset is overdue or damaged, they submit a return request from the *My Assets* page by selecting **Return this item** and choosing a return reason. 
5. After the return request is approved and the asset is physically handed over, the employee confirms the return by selecting **Returned** on the My Assets page. Partial returns are also supported for assets assigned in multiple quantities.
6. Based on the selected return reason, the IT team inspects the asset on the *Returned Assets* page and updates its status to make it available for reassignment. Assets that require repair are marked *In Repair* and later updated as **Refurbished** once they are repaired, making them available for reassignment. After repair process, if the asset is unusable, it is marked **Damaged**. Assets returned during employee offboarding are marked **Inactive**.
7. The IT team can move retired, decommissioned, damaged, or mistakenly added assets to *Assets Moved to Trash* page. They can also restore the deleted assets if required which is then returned to the inventory for reassignment.