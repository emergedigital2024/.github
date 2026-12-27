# Engineering at Emerge Digital

At [Emerge Digital](https://emergedigital.com/), our engineers work alongside the teams who answer calls, manage orders and visit customers. Together we decide which tasks to automate, which decisions need a person and how to measure the results.

[Explore our work](https://emergedigital.com/case-studies/) · [Talk to our team](https://emergedigital.com/contact/) · [LinkedIn](https://www.linkedin.com/company/emerge-digital-ae/)

## Open source

### [Twenty CRM Gatekeeper](https://github.com/emergedigital2024/cloudflare-os-gatekeeper-twenty)

A TypeScript connector for Cloudflare OS that lets an agent read Twenty CRM records and propose changes. The account owner decides which changes go live.

**What happens when a customer changes their phone number?**

1. [Queue the edit](https://github.com/emergedigital2024/cloudflare-os-gatekeeper-twenty/blob/e7113ec2d8206b24967662383086848ace959420/src/twenty.ts#L1652-L1672). The connector captures the current contact and sends the proposed number for review.
2. [Preview the change](https://github.com/emergedigital2024/cloudflare-os-gatekeeper-twenty/blob/e7113ec2d8206b24967662383086848ace959420/src/twenty.ts#L1203-L1223). The agent can see the proposed number while the live CRM record stays unchanged.
3. [Apply the approved edit](https://github.com/emergedigital2024/cloudflare-os-gatekeeper-twenty/blob/e7113ec2d8206b24967662383086848ace959420/src/twenty.ts#L1026-L1068). Once the owner approves, the connector updates the contact in Twenty.

[Install in a Cloudflare OS checkout](https://github.com/emergedigital2024/cloudflare-os-gatekeeper-twenty#install) · [Report an issue](https://github.com/emergedigital2024/cloudflare-os-gatekeeper-twenty/issues) · Apache 2.0

## Platforms

- **[VaultOS](https://emergedigital.com/platforms/vaultos/)** helps teams find answers in their own documents. Each answer cites its sources, and the system runs in the customer's Google Cloud environment.
- **[Vela](https://emergedigital.com/platforms/vela/)** shows clients and delivery teams what shipped, how much it cost and how key business metrics changed. [Take the guided tour](https://emergedigital.com/platforms/vela/guide/) with sample data.

## Client work

**[J Pools and Aquora · Dubai](https://emergedigital.com/case-studies/j-pools-aquora/)**<br>
Pool owners can review a technician's visit report or use a photo to find equipment with Aquora's shopping assistant.

**[Birch Tech · Australia](https://emergedigital.com/case-studies/birch-tech-business-transformation/)**<br>
We rebuilt the telecom company's website and gave staff a shared workspace to handle incoming service requests.
