# 🟦🟨 cuwall 🟥🟦

🟥 **Andrew Yuan** `💬 Database, Service Layer`  
🟨 **David Kaplan** `💬 Service Layer, Frontend`  
🟦 **Anthony Nosaryev** `💬 Frontend, Design`  
🏫 **Cooper Union ECE-366 Software Eng. and Large Systems Design** `🗓️ Spring 2025` 

## 💬 Description
`cuwall` (CooperWall) is an interactive online database where members of the Cooper community can quote their peers! Users can submit anything, whether a funny remark or a wistful lament. Quotes are subject to moderation insofar that harmful or toxic quotes are not shared.

**Note:** This repository is a preview of a private collaborative project.

## 🗃️ Dependencies
### Backend
- `Java` to implement the backend, designed using the Eclipse Temurin 21 JDK.
- `Docker` for deployment in a docker container.
- `PostgreSQL` to implement database.
- `Maven` to build backend executable.
### Frontend
- `Node.js`, `NPM` and `Next.js` to build the the React-based frontend.

## 🧪 Test Coverage
![image](https://github.com/user-attachments/assets/c0572b95-bbe2-47eb-a47b-0951a2029f13)


## ⚖️ Ethical Principles
`cuwall` is a student-made project whose goal is to provide an accessible, safe and fun service to members of an academic setting. The development, deployment, upkeep and distribution of `cuwall` strictly adheres to [The Software Engineering Code of Ethics and Professional Practice](https://www.acm.org/code-of-ethics/software-engineering-code). The following ten principles guide the project most closely:
- 1.01) Accept full responsibility for their own work.
  - We take full responsibility for the design and functionality of `cuwall`. Should the platform deviate from its intended purpose to foster a fun and safe space for Cooper students, we are committed to taking prompt action to correct and improve it, ensuring fair and just use of the application.
- 1.03) Approve software only if they have a well-founded belief that it is safe, meets specifications, passes appropriate tests, and does not diminish quality of life, diminish privacy or harm the environment. The ultimate effect of the work should be to the public good.
  - The active deployment of `cuwall` is contingent on its functionality, privacy and safety for all users of the platform. API calls and software elements critical to the flow of data are tested to ensure expected behaviour and the preservation of data integrity. Posts to the service are moderated to prevent the proliferation of toxic or harmful content conducive to the diminishing of quality of life. `cuwall` causes no more harm to the environment than the negligible cost of its deployment, as it is a lightweight service. The sole aim of the project is to provide a recreational service to an academic community.
- 2.01) Provide service in their areas of competence, being honest and forthright about any limitations of their experience and education.
  - The development of the application was motivated by and performed in parallel with study in Software Engineering and the very tools utilised in the creation of the application. The project utilises `Java`, `Docker`, `PostgreSQL`, `Maven` and `React`, all of which were subjects of academic study prior to and during the introductions of the features reliant on said tools. Additional tools, such as `Next.js`, were introduced after further research regarding full-stack Software Engineering.
- 2.04) Ensure that any document upon which they rely has been approved, when required, by someone authorized to approve it.
  - No document, dependency or tool used in the development of `cuwall` was acquired through unofficial channels or by unethical means. The application stack contains resources and dependencies distributed by trusted and reliable sources such as VMware, the Eclipse Foundation and Docker.
- 2.09) Promote no interest adverse to their employer or client, unless a higher ethical concern is being compromised; in that case, inform the employer or another appropriate authority of the ethical concern.
  - The end goal of `cuwall` is to promote a fun and fair environment where students can have fun and share their experiences around the school. We ensure that all platform features and updates aligned with this goal in mind. We maintained transparency in our development process and regularly updated stakeholders on progress in developing this application.
- 3.01) Strive for high quality, acceptable cost and a reasonable schedule, ensuring significant tradeoffs are clear to and accepted by the employer and the client, and are available for consideration by the user and the public.
  - In developing `cuwall`, we strive to uphold high standards of software quality, ensuring the application is secure, intuitive, and reliable. We maintain an acceptable cost by leveraging open-source tools and developmental feedback to adhere to a realistic project schedule, delivering core features on time while allowing room for iterative improvement based on user feedback.
- 3.09) Ensure realistic quantitative estimates of cost, scheduling, personnel, quality and outcomes on any project on which they work or propose to work and provide an uncertainty assessment of these estimates.
  - All team members communicated regarding project timelines, changes, or issues with the application. This transparency ensured all team members worked efficiently and effectively to ensure the end goal of `cuwall` and to be prepared for any unexpected adjustments.
- 3.10) Ensure adequate testing, debugging, and review of software and related documents on which they work.
  - We performed adequete testing including unit tests, integration tests, and user acceptance testing, to minimize bugs and improve the user experience. These protocols were crucial in ensuring that the final product was both functional and user-friendly.
- 3.13) Be careful to use only accurate data derived by ethical and lawful means, and use it only in ways properly authorized.
  - `cuwall` strictly acquires only data that users voluntarily submit and which is necessary to facilitate the service. Identifying information such as account emails, usernames and passwords are submitted by users of the service when registering for an account, and the only other information stored by the application are post metadata and user interactions with the service, such as likes/dislikes.
- 7.04) Review the work of others in an objective, candid, and properly-documented way.
  - Throughout the development of `cuwall`, we engaged in peer review with mentors and other developers to provide and receive feedback. This collaboration allowed us to realize potential issues in our own work as well as draw inspiration from other developers with their permission. Internal review consisted of `GitHub` issues and pull requests, whereas external review occurred during classroom presentations of project milestones.

## 📄 Info Links
🟨 Home 🟦 [Backend](backend/cuwall#readme) 🟥 [Database](backend/database#readme) 🟨 [Service Layer](backend/cuwall/src#readme) 🟦
