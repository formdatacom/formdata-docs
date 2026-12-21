---
sidebar_position: 6
---

# Data Processing Agreement

Version 2026-12-17. Effective on publication, subject to any notice requirements for existing customers.

## Scope and roles

Form-Data operates the Service. By using the Service under our [Terms of Use](./terms-of-use.md), you agree to this Data Processing Agreement (DPA) when we process personal data on your behalf. The DPA forms part of those Terms. If you act on behalf of a company or other legal entity, you represent that you have authority to bind that entity.

Where you determine why and how personal data is collected through your forms, you act as the controller and we act as your processor. If you use the Service as a processor for another controller, you must have that controller’s authority to engage us, and we act as your subprocessor. You are responsible for the lawfulness of collection and disclosure, providing required notices, obtaining consent where required, and giving lawful instructions. Our [Privacy Policy](./privacy-policy.md) describes processing for our own purposes, such as account administration and billing.

This DPA supplements the Terms of Use and takes precedence over them for the processing it covers. Mandatory data protection law and any applicable international transfer clauses take precedence over this DPA in the event of conflict.

## What we process

| Processing detail | Description |
| --- | --- |
| Subject matter | Personal data processed to host forms, receive submissions, and deliver the form services you configure. |
| People | Visitors who view or submit forms, people identified in submissions, and recipients you designate for notifications and delivery. |
| Data | Fields and files you collect, including contact details and free-text responses, and available request and submission metadata. A hosted embed can provide browser request data such as IP address, user agent, and referrer on page load. Contact Form 7 forwarding sends the selected fields and may include a user agent and sanitized referrer. WordPress sends the visitor IP address for forwarding if you enable that option. |
| Operations | Render forms, receive and validate submissions, filter spam, store submissions and attachments, hold eligible submissions when credits run out, deliver data to destinations you configure, and provide submission management, reporting, and support. Submission reporting can use identifiers, approximate country, spam status, and counts of fields and files. |
| Duration | For the period we provide the Service, subject to the applicable form and file retention settings, followed by return or deletion as described below. If processing pauses for lack of credits, an eligible submission may remain pending for up to 30 days. |

The restrictions on collecting sensitive data described in the [Terms of Use](./terms-of-use.md) and [GDPR information](./gdpr.md) apply to your use of the Service.

## Instructions and confidentiality

We process personal data only on your documented instructions, including instructions regarding transfers. Your instructions include this DPA, the Terms of Use, the settings and destinations you configure, and other lawful instructions we agree to in writing. If binding law requires us to process data outside those instructions, we will inform you of that requirement before processing unless the law prohibits notice. We will inform you immediately if, in our opinion, an instruction infringes applicable data protection law.

We limit access to people who need it to provide or secure the Service. We require people authorized to process personal data to be bound by confidentiality and to follow the safeguards that apply to their work.

## Security

We maintain technical and organizational measures appropriate to the risk, including the measures required by Article 32 of the GDPR where applicable. These cover confidentiality, integrity, availability, recovery after an incident, and periodic evaluation of the measures.

- Our documented form submission, file, and API endpoints use HTTPS. Content delivered to a webhook, email address, or other destination you choose is also subject to that destination’s transport and security settings.
- Access to workspace submissions uses authenticated accounts and workspace permissions. WordPress connections use credentials scoped to the approved installation and workspace and can be revoked.
- Access to hosted attachments uses controlled download links. Submissions and files have separate retention settings. Access and retention choices available to you are described in the [retention documentation](/docs/data-retention).

You are responsible for protecting your account credentials and for the permissions, recipients, and destinations you configure.

## Subprocessors and transfers

You authorize us to use the subprocessors listed below for their stated purposes. We will notify you in writing at your account or designated privacy email at least 15 days before adding or replacing a subprocessor that handles personal data under this DPA. You may object on reasonable data protection grounds within that period. We will work with you to resolve the objection. If we cannot resolve it or provide the affected feature without the new subprocessor, you may stop using or terminate the affected service before the change applies to your data.

We impose the applicable obligations of this DPA on our subprocessors through binding written agreements and remain responsible to you for their performance. When you instruct us to send a submission to a webhook, email recipient, or third-party integration you configure, such as Zapier, you are responsible for your arrangements with that destination.

Form-Data processes requests on servers around the world. We store submission records long term in Cloud Firestore in the United States. Uploaded files use separate file storage and retention settings.

| Provider | Processing for the Service | Location |
| --- | --- | --- |
| [Cloudflare](https://www.cloudflare.com/cloudflare-customer-dpa/) | Hosting and delivery, submission processing infrastructure, and file storage. | Request processing on a global network. |
| [Google Cloud and Firebase](https://firebase.google.com/support/privacy) | Cloud Firestore storage and associated service infrastructure. | United States. |
| [Postmark](https://postmarkapp.com/dpa) | Delivery of email notifications and autoresponses, which can include submission data according to your settings. | United States. |
| [CleanTalk](https://cleantalk.org/publicoffer) | Spam checks using available email address, IP address, request metadata, and the value of a configured name or message field when available. | United States for stored data. Live checks may also use servers in other countries without retaining data there. |
| [Reoon Technology](https://www.reoon.com/dpa/) | Email deliverability checks using the address from the submission when you enable No-Bounce Email Protection for a form in an eligible workspace. We may use the result to classify the submission as spam. | European Union for stored data. Checks may also involve processing in other countries without retaining data there. Reoon’s authorized staff may access data from Bangladesh as described in its DPA. |

Where data protection law restricts a transfer, including onward transfers and remote access covered by that law, we use a valid mechanism for that transfer before it takes place. Depending on the route and recipient, this may be an applicable adequacy decision or standard contractual clauses with any required addenda, assessment, and supplementary measures. We will make information about the processing locations and the applicable safeguards available to you on request. Where additional transfer clauses must be agreed between you and us, those clauses must be in place before the affected transfer.

## Individual rights and security incidents

Taking into account the nature of the processing, we assist you through appropriate technical and organizational measures, to the extent possible, in responding to requests from individuals exercising their data protection rights. If a request concerning data we process on your behalf comes directly to us, we will advise the individual to contact you and notify you when we can identify the relevant account. We respond on your behalf only on your instructions or as required by law.

We will notify you without undue delay after becoming aware of a personal data breach affecting the data we process on your behalf. We will provide the information available to us about the breach, its likely effects, and measures taken or proposed, with updates as more information becomes available. Taking into account the nature of our processing and the information available to us, we will assist you with security, breach reporting and notification, data protection impact assessments, and prior consultation with regulators, as required by applicable law.

## Return, deletion, and verification

At the end of the Service, we will at your choice return or delete the personal data processed on your behalf and delete existing copies unless applicable law requires storage. You can export submissions while you have account access or contact us to request a copy of the data we hold for or about you. That copy comes from Form-Data’s own records. Data held separately by vendors follows the deletion terms and controls in our agreements with them.

We delete account content from active systems within 30 days of cancellation. Backup copies are kept for recovery for up to 10 days after creation and expire automatically. Individual records cannot be removed from an existing backup. Any backup that contains deleted records remains protected and expires on its normal schedule. We will confirm deletion on request.

We will make available the information necessary to demonstrate compliance with this DPA and applicable processor obligations. We will allow and contribute to audits and inspections by you or your appointed auditor. We may coordinate timing, confidentiality, and safeguards for other customers’ data, subject to any urgent incident or regulatory requirement. Where Israel’s outsourcing rules apply to our processing, we will also provide the required security compliance report at least annually and notify you of relevant security incidents.

## Contact

For questions, notices, and requests under this DPA, email [hello@form-data.com](mailto:hello@form-data.com?subject=Data%20Processing%20Agreement).

Form-Data  
4 Moldovski St.  
Petah-Tikva  
Israel
