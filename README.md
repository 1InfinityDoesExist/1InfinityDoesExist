<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Avinash%20Patel&fontSize=58&fontColor=ffffff&fontAlignY=38&desc=Senior%20Backend%20%26%20Data%20Platform%20Engineer&descAlignY=58&descSize=20&animation=fadeIn" alt="Avinash Patel - Senior Backend and Data Platform Engineer" />

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=760&lines=7.7%2B+years+building+Java+backends+that+run+in+production;Event-driven+systems%3A+Kafka%2C+outbox%2C+reliable+delivery;Data+platforms%3A+Flink%2C+Hudi%2C+MinIO%2C+multi-engine+stores;Tenant+isolation%2C+reliable+async+APIs%2C+calm+on-call)](https://github.com/1InfinityDoesExist)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/avinash-p-014)
[![Email](https://img.shields.io/badge/Email-Say%20hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:patelavinashbirgunj@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-avinash__patel-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://www.leetcode.com/avinash_patel)
[![Location](https://img.shields.io/badge/Bengaluru-India-2ea44f?style=for-the-badge&logo=googlemaps&logoColor=white)](https://github.com/1InfinityDoesExist)
[![Open to work](https://img.shields.io/badge/Open%20to-Senior%20Backend%20roles-8A2BE2?style=for-the-badge)](mailto:patelavinashbirgunj@gmail.com)

</div>

---

## 👋 About me

I design and run the **server side of data-heavy products**: APIs that stay correct under retries, pipelines that survive restarts, and platforms several tenants share without seeing each other.
Most of my recent work is on a multi-tenant data platform where I own the **async operation flow, the ingestion path, and the release train** that ships it.

> I like problems where *correctness under failure* matters more than the happy path.

<table>
<tr>
<td width="25%" align="center"><h2>7.7+</h2>years of backend<br/>engineering</td>
<td width="25%" align="center"><h2>90</h2>API operations<br/>across 47 handlers</td>
<td width="25%" align="center"><h2>9,300+</h2>automated tests<br/>behind the platform</td>
<td width="25%" align="center"><h2>54</h2>library releases<br/>shipped on a train</td>
</tr>
<tr>
<td align="center"><h2>30 → 4</h2>repositories<br/>consolidated</td>
<td align="center"><h2>60 s → 3 s</h2>worst-case Kafka<br/>blocking time</td>
<td align="center"><h2>15 min</h2>live data<br/>evaluation run</td>
<td align="center"><h2>6</h2>storage engines<br/>behind one API</td>
</tr>
</table>

---

## 🛠️ Tech stack

<div align="center">

**Languages**

![Java](https://skillicons.dev/icons?i=java,c,cpp,python,bash&theme=dark)

**Frameworks and messaging**

![Spring](https://skillicons.dev/icons?i=spring,kafka,rabbitmq,graphql&theme=dark)

**Data and storage**

![Data](https://skillicons.dev/icons?i=mongodb,postgres,mysql,redis,neo4j,elasticsearch,oracle&theme=dark)

**Big data**

[![Flink](https://img.shields.io/badge/Apache%20Flink-E6526F?style=for-the-badge&logo=apacheflink&logoColor=white)](https://flink.apache.org)
[![Hudi](https://img.shields.io/badge/Apache%20Hudi-1E88E5?style=for-the-badge)](https://hudi.apache.org)
[![Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org)
[![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white)](https://min.io)
[![TiDB](https://img.shields.io/badge/TiDB-DC150B?style=for-the-badge)](https://www.pingcap.com)

**Platform and delivery**

![Platform](https://skillicons.dev/icons?i=docker,kubernetes,maven,jenkins,githubactions,grafana,git,linux&theme=dark)

[![Vault](https://img.shields.io/badge/HashiCorp%20Vault-000000?style=for-the-badge&logo=vault&logoColor=white)](https://www.vaultproject.io)
[![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)](https://www.sonarsource.com)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)](https://www.openapis.org)

</div>

---

## 🚀 What I have built and run

| Area | What I did | Why it matters |
|---|---|---|
| **Reliable async APIs** | Designed the operation flow on a **transactional outbox**: a command is stored with its event in one transaction and a relay publishes it to Kafka | No lost or duplicated work when a pod restarts mid-request |
| **Kafka publishing** | Replaced blocking producer calls with one shared publish path and bounded waits | Worst-case blocking fell from **60 s to 3 s** |
| **Cursor paging** | Built next and previous cursors with a stable sort tie-breaker across engines | Pages never skip or repeat a row while data changes |
| **Multi-tenant isolation** | Tenant-scoped primary keys on **six engines** plus a catalog of tenant datastores | One tenant can never read or overwrite another's data |
| **Ingestion at scale** | File ingestion on **Flink**, with an auto-restore scheduler for failed, lost or stuck runs | Long jobs recover on their own instead of paging a human |
| **Lakehouse tiers** | Moved cold data from MongoDB or TiDB into **Apache Hudi on MinIO** in paged batches | Cheaper storage with the same query API |
| **Release engineering** | Collapsed **30 repositories into 4** and ran **54 library releases** with a fixed order | Predictable releases and one place to look |
| **Quality gates** | Spotless, Checkstyle, PMD, SpotBugs and coverage gates in every build | Defects are caught before review, not after deploy |

---

## 🧪 Reference projects

I keep a portfolio of **73 runnable Spring Boot 3.5 / Java 21 services**, each one a complete answer to a real hiring assignment: low-level design problems, REST services, event-driven and stream-processing designs.

| | |
|---|---|
| **Architecture** | Hexagonal: domain, application, ports and adapters kept apart |
| **Quality** | Static gates on every build: Spotless, Checkstyle, PMD, SpotBugs with FindSecBugs, Error Prone |
| **Delivery** | Docker Compose stack, smoke script, recorded run evidence, OpenAPI contract |
| **Documentation** | A design document per project: requirements, trade-offs, failure modes, scaling path |
| **Big data where it fits** | Flink, Kafka, Hudi and MinIO in the projects that need streaming or batch |

The repositories are private. **Ask me and I will walk you through any of them.**

---

## 📚 Always learning

![Reactive](https://img.shields.io/badge/Reactive%20programming-in%20progress-0ea5e9?style=flat-square)
![Lakehouse](https://img.shields.io/badge/Lakehouse%20design-in%20progress-0ea5e9?style=flat-square)
![Observability](https://img.shields.io/badge/Observability-in%20progress-0ea5e9?style=flat-square)

---

<div align="center">

### 📫 Let's build something reliable together

**[patelavinashbirgunj@gmail.com](mailto:patelavinashbirgunj@gmail.com)**  ·  [LinkedIn](https://linkedin.com/in/avinash-p-014)  ·  [LeetCode](https://www.leetcode.com/avinash_patel)  ·  [HackerRank](https://www.hackerrank.com/patel_1518)  ·  [GeeksforGeeks](https://auth.geeksforgeeks.org/user/infinitydoesexist)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" alt="" />

</div>
