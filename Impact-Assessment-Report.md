After successfully building a system, it is important to take into account any potential impacts the system may have. This page aims to assess potential impacts via a number of categories.

## Legal Issues

In terms of legal issues, there is 1 law that may be relevant to the use of the system since the client is part of the private sector:

### Personal Information Protection and Electronic Documents Act (PIPEDA)

PIPEDA is a Canadian government act that dictates how private sector companies may collect, use, or disclose personal information with regards to commercial activities. Organizations are not allowed to collect, use, or disclose any individuals' personal information without receiving their expressed consent. Our client, as part of contract's signed with individuals, receives consent for their data before entering it into the system. On our end, we safeguard the data by providing authentication mechanisms to ensure collected data can only be accessed by employees at the company with permission. This is achieved through providing secure JSON Web Tokens for the API and through implementing role-based security mechanisms on the client-side of the system.

## Standards

In terms of standards, there was 2 primary standards of interest for our system:

### HTTPS / TLS 1.0

Our system uses TLS 1.0, more commonly known as HTTPS in order to secure traffic and avoid packet sniffing from potential attackers. In today's online world, having your site run on HTTPS is the bare minimum needed for security. In fact, many modern browsers will alert to the user that the site is insecure if it is still running on HTTP and requires things like passwords.

### Web Content Accessibility Guidelines (WCAG)

WCAG are a series of guidelines that dictate how a website should be created in order to be accessible to those with various disabilities. The relevant authority for this standard is the W3C or World Wide Web Consortium. Specifically, we were most concerned with the colour contrast portions of the standards in case any employees may have difficulties with vision.  In order to ensure conformance to these standards, we have followed principles outlines by them (i.e. ensuring all images have alt tags, pages can be navigated via tabs, etc.) and where possible, used tools to verify conformance. Specifically, we made use of [WebAIM](https://webaim.org/) and their colour contrast checker tool to ensure the relevant portions of our site met or exceeded colour contrast accessibility guidelines.

## Liability Issues

As agreed upon with our client, we are handing over the system as is and all liability resulting from misuse or flaws in the system would fall on them. There are 2 potential sources of liability: integrity of data and confidentiality of data.

Integrity of data represents the accuracy of information within the system. The system will be used to contact clients, find addresses for project sites or client homes, figure out statistics which will lead to future business decisions (such as choosing where to allocate advertising budgets), and more. In general, the client will begin to rely on the system and it's accuracy for dealing with their clients and making future business decisions, therefore we need to ensure the integrity of data is maintained at all times. In order to maintain data integrity, we have imposed access control mechanisms that control which user can see which data as well as which user can edit, delete, or add data. This limits data manipulation to just those trusted by the client. Moreover, we have implemented JSON Web Tokens and various other authentication mechanisms to stop outside attackers.

Confidentiality of data represents keeping all customer data secret and out of the public's eyes. This system will contain contact information from customers and as a result, needs to be confidential. In order to maintain data confidentiality, we have imposed authentication on both the client-side and the server-side, meaning you cannot access either unless you have the correct credentials.

## Societal Issues

Since this system is very niche and serves a specific purpose within a single company, there are no larger, societal benefits or detriments; everything is strictly confined for access only by employees of the client's company.

## User Community

The User Community of this system are employees at the company. Where possible, everyday work that was originally on paper will be moved onto the system, thus speeding up their work processes as automation was added where it could be. As a result, work could be halted should the system be down for an extended period of time. In order to safeguard the interests of the users, we have added redundancy and backups where possible. The database and the application itself are stored on separate cloud instances so if the application cloud instance were to crash, for example, the database would still be functioning and a new cloud instance could quickly be spun up for the application and reconnected with the database. On the other hand, should the database crash or become corrupted, daily backups are taken to ensure minimal amounts of data are lost.

## Financial Impact

Through developing the system, we have come across 4 areas of potential financial impact. For each of the 4 categories, we have brought it to the client for prior approval. Below you can find the 4 categories, their purpose, and rough estimates of associated costs.

### Host

The host is what the system lives on. We currently use Heroku for hosting purposes and it has a monthly cost of roughly $7-$25 based on the needs of the client. We have recommended the $25/month tier as it provides more features and benefits, such as threshold alerts, easy scalability, and more.

### Database-as-a-Service

The system's database does not live on the host but on a third-party server for additional redundancy. We use MLab to host the system's MongoDB database and it has a cost of $15/GB of data per month.

### Domain

The system needs a specific domain in order to be visited by the customer. We use NameCheap to buy domains and it costs roughly $12/year or $1/month.

### Additional Object Storage

Since the system has the ability to store files and photos, additional object storage may be required as it won't fit on the host server once the storage capability increases. We use Amazon S3 for Object Storage and it costs roughly $0.023 per GB for the first 50TB of data.
