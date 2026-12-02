Test Manager – Automated Test Execution Association and History Persistence

Hello LambdaTest Support Team,

We would like your assistance in investigating an issue related to automated test executions and test case associations in Test Manager.

Currently, whenever we execute an automated test scenario, Test Manager automatically creates or associates the execution with a separate automation project, which in our case is called Hercules.

However, our QA governance requires all test execution records and history to be centralized within the official project managed by each team or tribe.

To achieve this, we are manually removing the association with the automatically generated test case in the Hercules project and linking the automation to the corresponding test case that already exists in our Tribe project.

The issue is that this association is not being saved permanently. Even after changing the link, the relationship is eventually removed, and the execution history is not correctly maintained in the intended project.

Our expected behavior is to have automated executions associated with existing test cases in the official Tribe project, ensuring that all execution results and historical records remain centralized.

We understand that the automatic creation of the Hercules project may be part of the current integration behavior. However, if this creation cannot be avoided, we would at least need the ability to permanently associate the automation with an existing test case in another project, ensuring that subsequent executions respect this association.

Could you please help us clarify the following points?

- Is there a supported configuration to define the target Test Manager project and the corresponding Test Case ID directly in the automation execution?
- Is the "project" and "tms.tc_id" configuration also supported for App Automation?
- Is it possible to permanently maintain an association between an automated test and an existing test case in another project?
- Could the behavior we are experiencing indicate an issue with the persistence of test case associations?

This is important for our QA governance, as we need to maintain centralized execution history, traceability, and reliable reporting within each Tribe project.

We can also provide screenshots and additional information to help your team reproduce and investigate the issue.

We appreciate your support and look forward to your recommendations.

Best regards,
