---
sidebar_position: 20
---

# Data retention

You can control for how long data is going to be stored on Form-Data's servers. There are 2 different related settings:

* Data retention
* Files retention

### Data retention

This setting controls for how many days submissions are stored on Form-Data's servers. During this time the submissions are available via Form-Data inbox.
New forms default to one month. The **Data retention** workspace add-on enables longer periods, up to 13 months.

To change this setting:
1. Open **Settings** in the form editor.
2. Under **Submissions retention**, choose a period and click **Save**.

![Submissions retention slider set to one month](/img/data-retention.png)

:::caution Note
Submissions marked as spam are deleted after a few days, regardless of this setting.
:::

:::caution Note
Changing this setting only affects submissions that are made _after_ the new setting was made.
:::

### Files retention

This setting controls for how many days Form-Data will keep files that were uploaded by your users.
File retention can be as short as one week and is capped by the form's submissions retention period.

To change this setting:
1. Open **File upload** in the form editor.
2. Under **Files retention**, choose a period and click **Save**.

:::info Note
This setting requires the **File Upload** workspace add-on.
:::

:::caution Note
Changing this setting only affects submissions that are made _after_ the new setting was made.
:::

![Files retention slider in the File upload settings](/img/file-retention.png)
