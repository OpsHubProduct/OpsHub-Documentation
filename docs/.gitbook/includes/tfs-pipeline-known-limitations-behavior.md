* Attachments, Comments, and Inline images' synchronization is not supported.
  * Reason: Build Pipeline does not have Attachments, Comments, and Inline images.
* End System Criteria Storage is not supported.
  * Reason: Build Pipeline does not have any custom fields.
* Secure Files and Azure Git Repositories used in the source Build Pipeline must be present in the target system to avoid any sync failures.
  * If the names are the same in the source and target, no additional configuration is required.
  * If the name of a Secure File is different in the target, map the name in the advanced mapping of the **process** field.
  * If the name of an Azure Git Repository is different in the target, map the name in the advanced mapping of the **Repository name** field.
  * For the steps, refer to [Map Names in Azure DevOps Pipeline Fields](../../integrate/advance-mapping-utility.md#example-map-names-in-azure-devops-pipeline-fields).
* Impersonation is not supported.
* For on-premise deployment, there is a Retention tab in the Build Pipeline entity [not available in cloud deployment]. This Retention tab synchronization is not supported.
* Process parameters are not supported.
* During the Build Pipeline entity synchronization, the processing failure may come while syncing the Service Connection for the below mentioned use case. For more details around the next steps, refer to [this](../../help-center/faqs/tfs/pipelineserviceconnectionfailure.md) section.
  * Use case: Service Connection 1 was associated with some steps of any job in the Pipeline entity. The user changed the Service Connection from Service Connection 1 to Service Connection 2 and deleted the Service Connection 1 from the end system.

{% if "OM4ADO" === visitor.claims.unsigned.product %}

* Actual revision time and user email are suffixed to the comment of that particular revision.

{% endif %}
