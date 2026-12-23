**Pre-requisite:**

Before starting synchronization, please make sure the following items already exist in the target environment.
These are required to in target due to Azure DevOps API Restrictions/limitations.

> **Note**: Once the required data exists in the target environment, the synchronization automatically links/refers to the above components during Release Pipeline synchronization, ensuring no references are lost.

- **Azure Artifacts:** The feed and package must pre-exist in the target project.
  * If the feed or package has a different name in the target — for example, abc-package in the source and Synced_abc-package in the target — map the name in the **Artifacts** field.
  * For TFS versions earlier than 2019, along with pre-existing data, their linkage must be done manually after Release Pipeline sync, as Azure Artifacts APIs are only supported from TFS 2019 onward.
- **Deployment Group:** If a release stage includes a Deployment Group Job, the corresponding deployment group must pre-exist in the target project.
  * If the group has a different name in the target — for example, Prod-Deploy in the source and Prod-Deploy-New in the target — map the name in the **Stages** field.
- **Secure Files:** Secure files must pre-exist in the target project.
  * If the file has a different name in the target — for example, BuildKey in the source and Synced_BuildKey in the target — map the name in the **Stages** field.
- **Azure Git Repositories:** The repositories must pre-exist in the target project.
  * If the repository has a different name in the target, map the name in the **Artifacts** field. If the repository is also used in a pull request trigger, map it in the **Triggers** field as well.

If the names are the same in the source and target, no additional configuration is required. If the names are different, configure the advanced mapping of the field mentioned above. Refer to [Map Names in Azure DevOps Pipeline Fields](../../integrate/advance-mapping-utility.md#example-map-names-in-azure-devops-pipeline-fields).

> **Note:** If any of the above resources do not exist in the target project, the sync operation will fail because the Release Pipeline depends on these resources for successful execution.

* Release Pipeline may contain reference of Query, Agent Pools, Service Connection, Task Group, Build Pipeline so these dependent entities must be synced before Release Pipeline to avoid the sync failure. **<code class="expression">visitor.claims.unsigned.product</code>** support all these dependent artifacts sync along with Release Pipeline.
    * For TFS versions earlier than 2020, due to API unavailability, the Agent Pools must pre-exist and be linked manually after Release Pipeline sync.

**Known Behaviour and Limitations:**
  * Release Pipeline will be synced TFS version 2018 or above, as APIs are available from that version only.
  * Release Pipeline does not have Attachments, Comments, and Inline images, hence Attachments, Comments, and Inline images won't be synchronization.
  * End System Criteria Storage is not supported.
    * Reason: Release Pipeline does not have any custom fields.
  * Impersonation is not supported.
    * Reason: ADO/TFS API limitation.
  * Synchronization of security permissions for individual Release Pipelines is not supported.
  * Cross-Project Team/Group Synchronization Behavior for Stage **Owners** and **Approvers**:
    * In Release Pipeline, stage owners and approvers can belong to:
      * A team/group from the same project
      * An organization-level team/group
      * A team/group from another project (cross-project)

      | Source Team/Group | Target Synchronization Behavior                                                                   |
      |-------------------|---------------------------------------------------------------------------------------------------|
      | Same project team/group | Synchronized with the corresponding team/group in the target project.                             |
      | Organization-level team/group | Synchronized at the target organization level.                                                    |
      | Cross-project team/group with matching project and team/group available in target organization | Synchronized with the corresponding cross-project team/group in the target organization.          |
      | Cross-project team/group where the project exists but the corresponding team/group is unavailable in target organization | Synchronization fails with error as teams/groups are not present.                                 |
      | Cross-project team/group where the project is unavailable in target organization | Synchronized with the corresponding team/group in the current target project (fallback behavior). |