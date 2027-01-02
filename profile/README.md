# IDLantern

### Evidence-based AI assistance for teams running MOSIP® installations

Find causes, get answers and see risks early, with the evidence shown. IDLantern sits beside a [MOSIP](https://docs.mosip.io/) installation and gives the people who run it five kinds of help: explaining faults, answering questions, predicting capacity, spotting unusual activity and checking scanned documents. It needs no change to MOSIP code, has no way to change registrations or identity data, and can be removed at any time.

![The live flow page shows each registration stage. The biometric check is marked as stopped, with 375 registrations waiting.](https://raw.githubusercontent.com/mosip-ai/.github/main/profile/live-flow.png)

*One example: registrations are stuck, and the live flow shows where. Sample page with invented data.*

> **Where it stands:** all five capabilities are built and run together in a laptop demo with a simulated MOSIP. It has **not yet run beside a real MOSIP**, so it is ready to evaluate, not for production. The code is private for now. **[Ask for a demo or for access](#get-involved)**.
>
> IDLantern is an independent project. It is not an official MOSIP project and is not endorsed by MOSIP. The name MOSIP® only says which system it works with, see the [MOSIP trademark policy](https://mosip.io/ip_policy). Some addresses and technical names still contain `mosip-ai`, from an earlier name of this project.

This is the overview. For installation, API, operation and every setting, read the **[full documentation](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md)**.

**New here?** [Why it exists](#why-it-exists) · [What you get](#what-you-get) · [Where it helps](#where-it-helps) · [What is ready](#what-is-ready-and-what-is-not)

**Evaluating?** [How it works](#how-it-works) · [Security](#security-and-privacy) · [Reliability](#reliability) · [Measured results](#what-was-measured) · [Limits](#known-limits)

**Adopting?** [Your path](#your-path-from-first-look-to-production) · [Try it](#2-try-it-on-a-laptop) · [Install](#4-install-it-and-connect-your-mosip) · [Full documentation](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md)

---

## Why it exists

A national ID system is many services, people and documents working together. When it slows down, people wait for an identity that they need for health care, a bank account or a job. Five problems can make running it harder than it needs to be:

- **Faults are hard to explain.** The evidence is scattered across logs, metrics, queues and Kubernetes, and an error message often says what was tried, not why it failed.
- **Answers are hard to find.** They sit in long documents, old reports and the memory of a few people.
- **Limits arrive as a surprise.** A full disk or an overloaded service is often noticed only when work stops.
- **Unusual activity hides in the volume.** One machine or account that behaves differently is easy to miss among thousands of registrations.
- **Poor scans surface late.** By then, the person may have to come back with the document.

### Why the usual tools are not enough

| The usual way | What it does well | What is still missing |
| --- | --- | --- |
| Dashboards and alerts | Show that a number is high | Connecting numbers from different systems to one cause is mostly left to you |
| Searching the logs | Shows every detail | Someone has to know what to search for, and the log of an identity system can hold personal data |
| A general AI chatbot | Writes fluent answers | Identity data should not be pasted into it, and it knows nothing about the state of your site |
| An AI agent that acts on its own | Saves steps | It can act on a wrong conclusion, on a system where mistakes affect people |
| A change inside MOSIP | Sits close to the data | It has to be maintained with every MOSIP release |

This platform keeps the data under your control, shows what each result is based on, and leaves the decision to a person. It adds to your dashboards and logs. It does not replace them.

## What you get

| Capability | Instead of | You get |
| --- | --- | --- |
| **Operations assistant** | Searching logs and dashboards one by one | The likely cause, its evidence and the next checks, for registration, ID Authentication and errors in other services' logs |
| **Knowledge assistant** | Hunting through documents | An answer from documents your team approved, with the passages it came from, or a clear "no approved source" |
| **Capacity prediction** | Finding out when a disk is full | The date a resource is likely to reach its limit, shown only if the forecast beats simply repeating last week |
| **Fraud intelligence** | Reviewing activity by hand | Unusual patterns by centre, machine, officer, device or partner, with reasons, for your analysts to judge |
| **Document quality** | Discovering bad scans late | Flags for scans that are blurred, crooked or too dark. The scan never leaves the MOSIP site |

Also included:

- **Live flow.** The state of every registration stage and of ID Authentication, updated as it changes.
- **Log analysis.** Every error and warning of every connected service, with its stack trace, what it means, and what only follows from another error.
- **Follow one request** through the logs of several services by its trace ID.
- **Worked before.** What people recorded as the fix, shown again when the same cause comes back.
- **Audit trail and kill switches** for everything above.

### What it looks like

Ask *"Why are registrations stuck at bio-dedupe?"* and get a cause, the numbers behind it and a review by a second person:

![An investigation report names the cause, labels the text written by an AI model, and shows the measurements that prove it.](https://raw.githubusercontent.com/mosip-ai/.github/main/profile/investigation.png)

*Sample page. The report, its numbers and its times are invented.*

### What makes it different

Each advantage comes from a decision in the design, not from a promise. With access to the code, you can check each one.

| Advantage | The decision behind it | What it gives you |
| --- | --- | --- |
| **Evidence first** | Code calculates the evidence. The model may only choose among causes that the evidence supports, and code checks every claim | A report you can verify line by line |
| **Useful without an AI model** | Fixed rules find what is unusual, and a catalogue of 40 kinds of errors explains the log. If the log shows a fault, they name its cause. The model explains causes that the log does not show, and words the report | You can start before you have approved a model |
| **Private at the source** | The add-on rewrites each log message from approved texts at the MOSIP site and drops the rest | Free log text never leaves the site |
| **Free choice of model** | One standard interface, a benchmark to measure a model first, and an end date for its approval | You can change the model without changing code, and run it on your own hardware |
| **Suggests, never acts** | No component can change registrations, settings or services of MOSIP | A wrong result stays a suggestion until a person acts on it |
| **Keeps up with MOSIP versions** | Names of stages, queues and services are in profile files, not in code | A new release or a country's own stage is a change in a file |
| **Simple to run** | PostgreSQL does storage, search and job queues. Kafka or ActiveMQ carries the messages | No search engine, workflow server or vector database to operate |
| **Grows in parts** | Each capability is a service with its own database, chart and switch | Start with one, add the others later |
| **Two people for decisions** | The rules compare accounts on the server, not on the page | Nobody confirms their own report or approves their own document |

**What it costs you:** a separate set of infrastructure, read-only accounts at your MOSIP, and time to compare the first results with reality. The two optional capabilities for fraud and documents need [something more at MOSIP](#known-limits), and an approval.

### Who it is for

| If you are | What matters |
| --- | --- |
| **Running MOSIP** | Less searching, a clear starting point, and next steps you can check yourself |
| **An architect** | A separate system with one outbound connection, read-only accounts and no MOSIP code changes |
| **Responsible for the programme** | Your choice of model and hosting, people in control, and a full audit trail |
| **Responsible for data protection** | Approvals with an end date, short retention, and a list of everything that leaves the site |
| **A developer** | One repository for each service, documented API and message contracts, and configuration instead of forks |

## Where it helps

<details>
<summary><strong>1. Registrations are stuck</strong></summary>

- **Situation:** registrations wait at one stage and the queue grows.
- **Today:** someone compares queue lengths, pods, logs and metrics, often in four tools.
- **With the platform:** the live flow marks the stage. **Find the cause** starts an investigation that names, for example, a stage that no longer reads its queue, a service that ran out of memory, or database connections that are used up.
- **Uses:** collector, operations assistant, and a language model to name the cause. Without one you still see what is unusual and its evidence.
- **Needs:** read access to Kafka positions, Prometheus, Kubernetes and the logs.
- **Limit:** it finds only the kinds of causes that its rules know. Everything else is listed without an explanation.

</details>

<details>
<summary><strong>2. Authentications time out</strong></summary>

- **Situation:** partners report that ID Authentication is slow.
- **Today:** the error that they see says "timeout", which fits many causes.
- **With the platform:** errors with the same innermost cause are put together, and the report says what came from where. If the logs carry a trace ID, one failed request can be followed through several services.
- **Uses:** collector, operations assistant.
- **Limit:** some MOSIP services do not keep the trace ID. Then the match is by service and time, and the page says that it is only likely.

</details>

<details>
<summary><strong>3. A new colleague needs an answer at night</strong></summary>

- **Situation:** someone asks what to do when a storage volume is almost full.
- **Today:** the answer is in a runbook, if you know which one.
- **With the platform:** the knowledge assistant answers from approved documents and shows the passages. If there is none, it says so and does not guess.
- **Uses:** knowledge assistant, a language model, and better results with an embedding model.
- **Needs:** two people who upload and approve documents.
- **Limit:** measured with English documents only.

</details>

<details>
<summary><strong>4. Planning for a registration campaign</strong></summary>

- **Situation:** a campaign will double the load next month.
- **Today:** sizing is often a guess.
- **With the platform:** you enter the campaign as a planned event. The forecast shows which volume, connection pool or stage reaches its limit, and when.
- **Uses:** collector, capacity prediction. No language model.
- **Needs:** eight weeks of measurements for more than low confidence.
- **Limit:** it cannot foresee yearly patterns or the effect of a new release.

</details>

<details>
<summary><strong>5. One centre behaves differently</strong></summary>

- **Situation:** a machine makes more registrations in an hour than one person can do carefully.
- **Today:** it is one line among thousands.
- **With the platform:** the case appears the next morning, with its reasons in numbers. An analyst decides, and a second one can review.
- **Uses:** collector, fraud intelligence. No language model.
- **Needs:** a legal basis, an approval by the data protection officer, and access to MOSIP Reporting or the events of ID Authentication.
- **Limit:** it shows what is unusual. It does not prove fraud, and it never scores residents.

</details>

<details>
<summary><strong>6. Scans that nobody can read</strong></summary>

- **Situation:** a scanner at one centre produces crooked pages.
- **Today:** it is noticed when somebody opens the document.
- **With the platform:** a quality analyst asks for a check with a reason. The checker at the site measures the scan in memory and sends only flags. A monthly comparison shows which centres need help.
- **Uses:** document quality. No language model and no text recognition.
- **Needs:** an approval by the data protection officer, and a client that Packet Manager accepts.
- **Limit:** it cannot tell whether a document is genuine or the right one.

</details>

## What is ready and what is not

| State | What it means here | Parts |
| --- | --- | --- |
| **Implemented and validated** in tests with real infrastructure and a simulated MOSIP | Automatic tests run the complete platform on Kafka and on ActiveMQ | All five capabilities, live flow, log analysis, recorded fixes, login and roles, audit trail, switches and approvals, data cleaning, encrypted buffer, restart and restore |
| **Implemented, not fully validated** | Built and partly tested. Something important was not tried | Helm charts (accepted by a Kubernetes API server, no pods started), the demo on Windows beyond one laptop, search by meaning in the demo, virus scan (tested with a stand-in), traces (not looked at in a real collector), ActiveMQ and WebSub of a real MOSIP |
| **Partially implemented** | Useful today, with a gap | Following a request (MOSIP does not always keep the trace ID), country packs (loader tested with an invented example) |
| **Planned** | Decided, not built | A trial beside a MOSIP test site, a first versioned release, distributed traces as evidence |
| **Under consideration** | Not decided in detail | Help in more languages, reading text in scanned documents |

No language model is approved for real data yet. That is a decision for each installation, on the hardware that will run the model.

## How it works

### The big picture

Two parts run on separate infrastructure. A small add-on beside MOSIP reads and cleans. The platform does everything else. The only connection between them is opened from the MOSIP site, to the broker of the platform.

```mermaid
flowchart LR
  subgraph site["MOSIP site"]
    mosip["MOSIP: logs, metrics, queue positions, pods"]
    collector["aip-collector<br>reads, cleans, sends"]
    pm["Packet Manager"]
    checker["aip-document<br>checks scans in memory<br>(optional)"]
    mosip -->|"read-only"| collector
    pm -->|"one document at a time"| checker
  end
  subgraph platform["AI platform, separate infrastructure"]
    broker[["Kafka or ActiveMQ"]]
    gateway["aip-gateway<br>login, roles, audit, switches"]
    console["aip-console<br>web pages"]
    services["Five capabilities"]
    db[("PostgreSQL")]
    console --> gateway
    gateway --> services
    services <--> broker
    gateway <--> broker
    services --> db
    gateway --> db
  end
  model["Model server<br>of your choice (optional)"]
  login["Login system<br>Keycloak"]
  people["Operators, analysts,<br>auditors"]
  collector -->|"cleaned messages"| broker
  broker -->|"switches, requests"| collector
  checker <-->|"requests, flags"| broker
  services -->|"questions, facts, passages,<br>never log lines"| model
  people --> console
  people -->|"sign in"| login
```

| Boundary | What protects it |
| --- | --- |
| MOSIP and the add-on | Read-only accounts, a limit on requests, lower priority than every MOSIP pod, no MOSIP service waits for an answer |
| The site and the platform | One outbound connection with mutual TLS, rights for each channel, and a second check for personal data on arrival |
| People and the platform | Login with OpenID Connect, roles, a limit for each user, and an audit entry before each request runs |
| Services among each other | Certificate of the caller and token of the user, both checked. Every other connection is blocked |
| The platform and the model | Questions, listed facts and passages of approved documents go out, never log lines. A question that seems to hold personal data is refused. The answer is checked and never executed |

### The components

Each service can be installed and replaced alone. Those that store data have their own database, and none reads the tables of another one.

<details>
<summary><strong>What each component does, gets and gives</strong></summary>

| Component | Responsibility | Gets | Gives | Depends on |
| --- | --- | --- | --- | --- |
| **aip-collector** | Reads operational data of MOSIP, removes personal data, buffers while the platform is away | Kafka positions, ActiveMQ counts, Prometheus, Kubernetes, Elasticsearch. For fraud: MOSIP Reporting and the WebSub hub | Cleaned messages, answers to requests, the profile check | Broker. Profile of `aip-mosip-profiles` |
| **aip-document** | Measures scanned documents at the site | Requests from the broker, documents from Packet Manager | Flags, never a document | Broker, Packet Manager |
| **aip-gateway** | Single entry for the API. Login, roles, limits, audit trail, switches, approvals | Requests from people and tools | Answers of the services, switches to all parts | PostgreSQL, broker, login system |
| **aip-console** | Web pages | The API | What people see | Gateway, login system |
| **aip-operations** | Live state, log analysis, investigations, reviews, recorded fixes | Measurements, errors, questions | Reports with evidence | PostgreSQL, broker. Optional: model, aip-knowledge |
| **aip-knowledge** | Documents, approval, search, answers with sources | Documents, questions | Passages and answers | PostgreSQL with pgvector, broker. Optional: models, ClamAV |
| **aip-capacity** | Hourly summaries and nightly forecasts | Measurements, planned events, limits | Dates with a range and a confidence | PostgreSQL, broker |
| **aip-risk** | Nightly search for unusual patterns, cases, fairness report | Approved signals | Cases with reasons | PostgreSQL, broker |
| **aip-document-results** | Requests, daily limits, results, comparison of centres | Requests of analysts, flags | Results | PostgreSQL, broker |

</details>

**Inside a service.** Every Java service has the same four layers. `domain` holds the rules in plain Java, `application` the use cases, `adapters` the connections to the outside, and `app` the start. A test fails the build if the domain begins to depend on a framework or a database.

```mermaid
flowchart TB
  console["aip-console"] -->|"HTTPS, token"| gw["aip-gateway"]
  gw -->|"mutual TLS, token of the user"| ops["aip-operations"]
  gw -->|"mutual TLS, token of the user"| kn["aip-knowledge"]
  gw -->|"mutual TLS, token of the user"| cap["aip-capacity"]
  gw -->|"mutual TLS, token of the user"| risk["aip-risk"]
  gw -->|"mutual TLS, token of the user"| doc["aip-document-results"]
  ops -->|"mutual TLS, as a service"| kn
  ops -->|"chat"| llm["Language model"]
  kn -->|"chat, embedding, rerank"| llm
  kn -->|"uploaded files"| av["ClamAV"]
  gw -.->|"switches"| b[["Broker"]]
  b -.->|"switches"| ops & kn & cap & risk & doc & col["aip-collector"] & chk["aip-document"]
  col -.->|"measurements, errors, signals"| b
  ops & kn & cap & risk & doc -.->|"audit entries"| b
  doc -.->|"requests"| b
  chk -.->|"flags"| b
```

Solid lines are calls, dotted lines are messages. Models and ClamAV are optional.

### What happens when someone asks why

```mermaid
sequenceDiagram
  autonumber
  actor P as Analyst
  participant G as aip-gateway
  participant O as aip-operations
  participant B as Broker
  participant C as aip-collector
  participant M as Language model
  actor R as Reviewer
  P->>G: POST /api/v1/investigations
  G->>G: check token, role and limit, write audit entry
  G->>O: pass on
  O-->>P: 202 and the ID of the investigation
  O->>M: sort the question (site, system, time)
  O->>O: collect signals, apply fixed rules
  opt more evidence is needed
    O->>B: search the log of the site
    B->>C: request
    C->>C: check, search, clean
    C->>B: answer
    B->>O: answer
  end
  O->>M: evidence, without the question
  M-->>O: cause and explanation
  O->>O: check every claim against the evidence
  O->>O: add passages, error analysis and suggestions
  P->>G: GET /api/v1/investigations/{id}
  G-->>P: report with evidence
  R->>G: POST /api/v1/investigations/{id}/review
  G->>O: approve, correct or reject (not the person who asked)
```

- **State:** after each step the investigation is saved. If its instance stops, another one goes on.
- **No model, or the model fails:** the report shows what is unusual, its evidence, and the log errors explained by rules. If the log shows a fault, its cause is named and the report goes to a reviewer. If not, the report gives the reason why no cause is named.
- **A claim without evidence** is refused once and explained again. If it fails again, it is left out.
- **Too long:** an investigation ends after 5 minutes at most, the log search at the site after 60 seconds. Both are settings.

### What happens to the data

```mermaid
flowchart LR
  raw["Log line at the site"] --> read["Read code, time,<br>service, class"]
  read --> match{"Known text?"}
  match -->|"yes"| write["Write it again from the<br>approved text"]
  match -->|"no"| drop["Drop the text,<br>keep the facts"]
  write --> check1{"Personal data<br>left?"}
  drop --> check1
  check1 -->|"yes"| stop1["Not sent, counted, alert"]
  check1 -->|"no"| wire["Broker of the platform"]
  wire --> check2{"Checked again<br>on arrival"}
  check2 -->|"bad"| dead["Refused, without content"]
  check2 -->|"good"| store["Stored for 7 or 30 days"]
  store --> facts["Counts, codes, names<br>of services"]
  facts --> llm["Language model"]
  store --> report["Report, up to one year,<br>without registration IDs<br>after 30 days"]
```

### Where it runs

```mermaid
flowchart TB
  subgraph mc["Kubernetes cluster of MOSIP"]
    subgraph ns1["Namespace mosip-ai-addon"]
      c1["aip-collector, 2 pods<br>one reads, one waits"]
    end
    subgraph ns2["Namespace mosip-ai-documents (optional)"]
      d1["aip-document, 1 pod<br>no disk"]
    end
    m1["MOSIP namespaces<br>nothing is installed here,<br>except a role to list pods and events"]
  end
  subgraph pc["Kubernetes cluster of the platform"]
    subgraph ns3["Namespace aip-edge"]
      i["Ingress"] --> con["aip-console, 2 pods"] --> g["aip-gateway, 2 to 6 pods"]
      g --> s["aip-operations, aip-knowledge: 2 to 6 pods<br>aip-capacity, aip-risk, aip-document-results: 2 pods"]
    end
  end
  subgraph ext["You provide"]
    pg[("PostgreSQL 18<br>with pgvector")]
    br[["Kafka or ActiveMQ"]]
    kc["Keycloak"]
    gpu["Model server"]
    mon["Prometheus, Grafana"]
  end
  c1 -->|"outbound"| br
  d1 -->|"outbound"| br
  g & s --> pg
  g & s --> br
  g & s --> kc
  s --> gpu
  mon --> g & s
```

| Environment | How | State |
| --- | --- | --- |
| Laptop demo | Docker Compose, simulated MOSIP | Works |
| Development | Docker Compose, without MOSIP | Works |
| Test, staging, production | Helm charts on Kubernetes 1.28 or later, in a cloud or in your own data centre | Charts checked, not yet run in a cluster |

The platform does not depend on a cloud provider. Upstream it needs the systems under "You provide". Downstream, your own tools can use its API. MOSIP never calls it, with one optional exception: the WebSub hub can deliver fraud events of ID Authentication, and nobody waits for the answer.

### Why it is built this way

The most important one: **the model explains, and does not measure or act.** Models can invent numbers and follow orders hidden in texts, so code does the measuring and checks each claim. The price is that the platform cannot find a kind of cause that no rule knows.

<details>
<summary><strong>The decisions and their price</strong></summary>

| Decision | Why | The price |
| --- | --- | --- |
| The model explains and does not measure or act | Models invent numbers and follow orders hidden in texts | It cannot find a kind of cause that no rule knows |
| The explanation never sees the words of the question | A test showed that a question could put its own words into a report | The explanation cannot react to every detail of the question |
| Log text leaves only if it is approved | No pattern finds every name in free text | New texts are missing until someone adds them |
| Messages instead of calls between site and platform | MOSIP and the platform can fail without each other | Answers of a site take a moment |
| The platform has its own broker | The load and the rights stay apart from MOSIP | One more broker to run |
| Outbox and inbox tables | A message is sent if and only if its change was saved, and has an effect once | More writes in the database |
| An investigation is a job in PostgreSQL | It survives a restart, and needs no workflow server | Each step must be safe to repeat |
| Search in PostgreSQL with pgvector | Documents, rights and passages stay in step | From some hundred thousand passages on, it needs a change |
| Simple statistics for forecasts | People who plan hardware can check the reason | It cannot foresee growth that speeds up |
| A small isolation forest, trained each night at each site | No examples of real fraud exist, and "usual" differs by country | Long-lasting fraud becomes usual, so fixed limits stay necessary |
| Document checks measure and do not read | Text recognition would put personal data into memory as text | It cannot say that the wrong document was scanned |
| No request without an audit entry | A trail with silent gaps is worth little | If the gateway's database is down, its API is down |
| No framework in the browser | Nothing foreign runs on pages that show risk cases | A few hundred lines of own code |
| One repository for each service | Each can be changed, released and removed alone | More builds to look after |

</details>

### Built with

| Area | Technology |
| --- | --- |
| Services | Java 21, Spring Boot 4.2, LangGraph4j (investigations), Spring AI (calls to the model), Resilience4j (pauses and rate limits) |
| Web pages | TypeScript without a framework, nginx |
| Data | PostgreSQL 18, pgvector 0.8.7 |
| Messages | Apache Kafka 4.4 or Apache ActiveMQ Classic 6.2, CloudEvents 1.0, AsyncAPI 3.1 |
| API | REST with OpenAPI 3.1, errors as RFC 9457, server-sent events for live pages |
| Login | OpenID Connect, tested with Keycloak 26.8 |
| Models | Any server with the chat interface of OpenAI that can keep to a JSON schema |
| Operation | Docker, Helm, Prometheus metrics, OpenTelemetry traces, Grafana dashboards |
| Checks | JUnit, Testcontainers, ArchUnit, Playwright, axe, Trivy, Gitleaks |

## Security and privacy

**Implemented today**

| Topic | What is there |
| --- | --- |
| **Who you are** | Login with OpenID Connect and PKCE. Every service checks signature, issuer, expiry and audience of the token. The pages keep tokens in memory only |
| **What you may do** | Eight roles. Each address of the API names the roles that may use it, and the service behind the gateway checks again |
| **Services among each other** | Mutual TLS with a certificate for each service. Only the gateway may call the services, and only aip-operations may ask aip-knowledge directly |
| **Sensitive features** | Fraud and document checks need an approval by the data protection officer with a purpose and an end date. Another person switches them on. They switch off by themselves |
| **Secrets** | Mounted as files, never in values, images, logs or repositories. Each service has two database accounts, one for running and one for changing tables |
| **On the way** | TLS on every connection of the platform |
| **At rest** | The buffer of the add-on is encrypted with AES-256. Encrypt the volumes of the database and the broker with your storage |
| **Network** | Each chart blocks everything that is not listed. The add-on opens one outbound connection |
| **Containers** | No root user, no extra rights, read-only file system, images fixed by digest |
| **Input** | Checked against the published API. Errors have fixed codes and never show internals |
| **Language model** | Texts from outside are marked as data. The model has no tools, its answer must fit a fixed form, and code checks it. Every call is recorded with the version of the prompt |
| **Web pages** | A strict Content Security Policy, no foreign scripts, text is never shown as HTML |
| **Audit** | An entry before and after each request, linked by hashes, so that changed entries show. A daily copy to separate storage can be switched on |
| **Build** | Every build scans the dependencies, the images and the history for secrets. Images carry a list of their contents, and the release build stops if it cannot sign them. There is no release yet |

**Roles**

| Role | May do |
| --- | --- |
| `analyst` | Start investigations, see the live state and the log analysis, record fixes, read forecasts |
| `reviewer` | Confirm, correct or reject the reports of other people |
| `risk-analyst` | Decide risk cases and review the decisions of others. Cases about the own account are hidden |
| `quality-analyst` | Ask for document checks |
| `knowledge-administrator` | Upload documents and approve those of others |
| `platform-operator` | Switch features on and off, check connections, enter limits and planned events |
| `data-protection-officer` | Approve restricted features, read the fairness report |
| `auditor` | Read the audit trail and the fairness report |

Everyone with a role except the data protection officer may ask the knowledge assistant. It searches only the collections that the roles of the person allow.

**Which personal data remains**

| Data | Where | How long |
| --- | --- | --- |
| Registration IDs in errors | aip-operations | 30 days |
| Registration IDs and the reason of a document check | aip-document-results | 30 days |
| Registration IDs, accounts of officers and supervisors, and serial numbers of devices, if fraud checks are on | aip-risk | 30 days, in cases one year after the decision |
| Hashes that MOSIP made of IDs, if fraud checks are on | aip-risk | 30 days |
| Accounts of the users of the platform | All services and the audit trail | With the record. Names are read from the login system and not stored |

The add-on does not collect UINs, VIDs, names of residents, biometrics or the content of documents. People can still type a name into a question, because software cannot recognise every name. MOSIP databases are never read.

If you use document checks: Packet Manager of MOSIP keeps each document that it reads in its own cache for some time, in the reference configuration two hours.

**Not there yet:** an independent security review, a command that deletes everything about one registration before its period ends, and protection against floods of requests without a login, which your ingress has to provide.

## Reliability

| If this happens | The platform does this |
| --- | --- |
| The platform is down | MOSIP goes on. The add-on keeps messages in an encrypted buffer, 24 hours or 200 MB |
| The broker is down | Requests still work. Messages wait in the database and are sent later |
| A message cannot be handled | Three more tries after 1, 5 and 25 seconds. Then it is put aside without its content, and an alert shows it |
| A message arrives twice | It has an effect once |
| A service stops in the middle of an investigation | Another instance goes on from the last saved step |
| The model is slow or down | Each call ends after 90 seconds. After repeated failures the service leaves it alone for 30 seconds. Reports show the evidence without an explanation |
| A source at MOSIP fails | It is left alone for a minute. The other sources go on |
| One capability fails | The others go on. The gateway answers with a clear error for the one that is missing |
| The gateway's database is down | The API answers 503, because nothing may run without an audit entry |
| No measurement arrives | The state is shown as "no data", never as "working" |
| The login system is down | People who are signed in can go on until their token ends. Nobody new can sign in |

**What you can watch**

- **Health:** `/actuator/health/liveness` and `/actuator/health/readiness` on port 8081 of each service.
- **Metrics:** `/actuator/prometheus` on the same port. The chart brings six Grafana dashboards and 13 alerts.
- **Logs:** JSON on the console, in the ECS form, with a trace ID.
- **Traces:** OpenTelemetry through all services, if you provide a collector.

## What was measured

| Test | Result |
| --- | --- |
| Cause found for planted faults, with Gemma 4 31B | 24 of 25 |
| Planted personal data found in messages, databases or logs | 0 |
| Investigations that came to an end despite 100 forced restarts | 106 of 106 |
| One minute at 30 requests each second | 1,800 answered, none failed. Half within 18 ms, 95 of 100 within 90 ms |
| Right passage among the first five, 116 questions on the public MOSIP documentation | 87 %, or 84 % without an embedding model |
| Forecasts that were better than repeating last week | 286 of 300 invented series |
| Right flags on 264 invented document specimens | 259 |
| Automatic accessibility rules (WCAG 2.2 A and AA) on all pages | No finding |

**Read these with care.** They come from invented data and stand-ins for MOSIP, in tests written by the project's own developers, who also tuned the rules on similar faults. Load and restarts were measured on one computer with four processor cores, and the load test used a stand-in for the model. Expect weaker results on a real site.

## Known limits

**What it will not do by design**

- Change MOSIP, restart a service, or approve or reject a registration.
- Read MOSIP databases or the content of MOSIP's Kafka messages.
- Score residents, or replace biometric deduplication and adjudication.
- Tell whether a document is genuine.

**What the optional parts need at MOSIP**

- **Document checks:** a client with a reading role, its name in one setting of Packet Manager, and perhaps a restart of Packet Manager.
- **Fraud checks for ID Authentication:** a client that may subscribe at the WebSub hub. The add-on then registers itself there as a receiver.

**What is still open**

- It has never run beside a real MOSIP. The profiles were checked against the published source of MOSIP 1.2.0.1 and the registration module 1.3.1.
- The Helm charts have not run in a cluster.
- Nobody independent has reviewed the security.
- No language model is approved for real data. In our own tests, one of 14 hostile texts was still quoted in a report, and with two others a suggested solution followed the hostile text. The right cause was named in all 14.
- There is no versioned release yet.
- eSignet and Inji were not looked at.
- The pages and the tested documents are in English. Nobody has tested the pages with a screen reader.
- A change of a database goes only forward, so an older version must work with the newer tables.

---

## Your path from first look to production

| Step | What you do | What you need | You are done when |
| --- | --- | --- | --- |
| **1. Understand** | Read [what you get](#what-you-get), [what is ready](#what-is-ready-and-what-is-not) and the [limits](#known-limits) | 15 minutes | You know which of the five problems is yours |
| **2. Evaluate** | [Try it on a laptop](#2-try-it-on-a-laptop) with invented data | Access to the code, a computer with 16 GB | You have found the cause of a planted fault yourself |
| **3. Decide** | Choose the first capability, a model and its host. Write down the legal basis if personal data is involved | The people responsible for MOSIP, data protection and security | Named people have agreed |
| **4. Install** | [Put the platform on its own cluster](#4-install-it-and-connect-your-mosip) | Kubernetes, PostgreSQL, a broker, Keycloak | Login, pages and audit trail work, a restore was tried |
| **5. Connect** | [Add-on beside a MOSIP **test** site](#4-install-it-and-connect-your-mosip) | Read-only accounts | The profile check shows only expected differences |
| **6. Trial** | One capability at a time, and compare each result with what people find | Some weeks, and a reviewer | 8 of 10 reviewed causes are right, or the target that you set |
| **7. Run** | [Operate it](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#operate-it): alerts, backups, approvals, model checks | A team on duty | Two people can switch it off |
| **8. Extend** | [Own stages, models, tools](#make-it-yours) | A developer or operator | |

Start with the operations assistant. It needs no personal data except registration IDs in error records, and shows its value first. Install capacity prediction at the same time, because it needs weeks of history.

### 1. What you need

| For | You need |
| --- | --- |
| **Everything** | Access to the code and the images. Both are private for now, so [ask for it](#get-involved) |
| **The laptop demo** | Docker with Compose, Git, 16 GB of memory (the demo uses about 6), 20 GB of free disk space, the free ports 8080, 8090, 8099 and 8443 |
| **Kubernetes** | Version 1.28 or later, a network plug-in that enforces NetworkPolicy, Helm |
| **Size to begin with** | The platform asks for about 5.2 processor cores and 10 GB of memory with two pods of each service, the add-on for 0.5 cores and 1.5 GB. Database, broker, login system and model server come on top. These are starting values, not measured on a real site |
| **Beside it** | PostgreSQL 18 with pgvector 0.8 or later, Apache Kafka 4.4 or Apache ActiveMQ Classic 6.2, Keycloak 26.8, certificates, a tool for secrets |
| **Optional** | A model server, an embedding model, ClamAV, Prometheus and Grafana, an OpenTelemetry collector |

<details>
<summary><strong>Versions that were tested together</strong></summary>

| Software | Version | How it was tested |
| --- | --- | --- |
| PostgreSQL with pgvector | 18 with 0.8.7 | System tests |
| Apache Kafka | 4.4.0 | System tests |
| Apache ActiveMQ Classic | 6.2.0 | System tests |
| Keycloak | 26.8 | System tests |
| Kubernetes | 1.28.3 | Charts accepted by a real API server, pods not started |
| Kafka of MOSIP | 3.7, 4.4 | System tests with 3.7, connector tests with both |
| Elasticsearch of MOSIP | 7.17, 8.19, 9.1 | System tests with 7.17, connector tests with all |
| Prometheus of MOSIP | 3.5.0 | System tests |
| ActiveMQ of MOSIP | Artemis 2.39, Classic 6.2 | Connector tests |
| Prometheus and Grafana for the platform | 3.17.0 and 13.4.1 | Dashboards with Compose |
| Model server | Any with the chat interface of OpenAI | Benchmarks with Ollama 0.40 and a hosted Gemma 4 31B, not with vLLM |
| ClamAV | 1.x | Protocol only, with a stand-in |

`versions.yaml` in `aip-deployment` holds the current list.

</details>

### 2. Try it on a laptop

The demo runs the real platform next to a simulated MOSIP with invented data. You need Docker, 16 GB of memory and [access](#get-involved). It starts with a [few commands](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#2-try-it-on-a-laptop). Then you can:

1. Switch on one of five faults in the simulator, for example a stage that stops reading its queue.
2. Watch the stage turn red in the **Live flow**, without a reload.
3. Select **Find the cause** after about three minutes, and read the report and its evidence.
4. Sign in as a second person and confirm or reject the report. The person who asked cannot do it.
5. Ask the knowledge assistant something that its documents answer, and something that they do not.

It works without a language model too. Then the report shows what is unusual and its evidence. It names a cause only if the log shows one.

### 3. Decide

| Question | Our advice |
| --- | --- |
| Which capability first? | Operations, and capacity in the background |
| Which model? | One on your own hardware. Measure it with the benchmark in `aip-operations`, then approve its card in `aip-models` with an end date. To begin, no model at all is fine |
| Kafka or ActiveMQ? | The one your team knows. Both pass the same tests |
| What may the model receive? | If another organisation runs it, start with `model.sends.exceptions: false` until the owner of the data agrees |
| Fraud and document checks? | Later. They need a legal basis, an impact assessment and trained analysts |

### 4. Install it and connect your MOSIP

The platform is installed with one Helm chart, and the add-on beside MOSIP with a second one. You then describe your site in one file: which queues, metrics, pods and logs the add-on may read. The full documentation has the steps and commands for [the platform](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#4-install-it-on-kubernetes) and for [the connection to MOSIP](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#5-connect-your-mosip). To run them you need [access to the code](#get-involved).

## Full documentation

**[Read the full documentation](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md)** if you want to evaluate the details, install the platform or connect your own tools. It repeats this page and adds:

| You want to | Go to |
| --- | --- |
| Start the demo, with every command | [Try it on a laptop](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#2-try-it-on-a-laptop) |
| Install the platform | [Install it on Kubernetes](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#4-install-it-on-kubernetes) |
| Connect a MOSIP test site | [Connect your MOSIP](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#5-connect-your-mosip) |
| Use the API | [Examples, errors and all addresses](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#use-it-from-your-own-tools) |
| Run it every day | [Alerts, backup, updates and troubleshooting](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#operate-it) |
| Look up a setting | [Configuration reference](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#configuration-reference) |

## Make it yours

| You want to | You change | Code needed |
| --- | --- | --- |
| Support your country's own stages, error codes or ID formats | A [country pack](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#the-site-file) | No |
| Follow a new MOSIP version | The profile files in `aip-mosip-profiles` | No |
| Use another model | Its address and name. Measure it first | No |
| Use ActiveMQ instead of Kafka | `broker.type` and `broker.address` | No |
| Leave a capability out | `<service>.enabled: false`, or its switch | No |
| Call it from your own tools | The [API](https://github.com/mosip-ai/.github/blob/main/profile/DOCUMENTATION.md#use-it-from-your-own-tools) and the contracts in `aip-contracts` | In your tool |
| Use another login system | `aip.security.roles-claim`, if it puts roles into the token. Tested with Keycloak only | Perhaps |
| Know a new kind of error | One entry in the error catalogue of `aip-operations` | Data, then a new build |
| Know a new kind of cause | A rule in the domain of `aip-operations` | Yes |
| Add a new service | The shared parent, libraries and architecture test in `aip-java-libs` | Yes |

## What comes next

Nothing in this list is built yet, and no dates are set.

**Planned**

1. A trial beside a MOSIP test environment.
2. A first versioned and signed release.
3. Distributed traces as another source of evidence.

**Under consideration**

- Help in more languages.
- Reading text in scanned documents, which needs its own privacy approval.

**Needed before production**

- An independent security review.
- A language model that is approved for real data, measured on the hardware that will run it. Or the decision to run without one.
- A first run of the charts in a real cluster, with a restore test.
- The impact assessments, completed by the organisation that runs MOSIP. Drafts exist for each capability.

## Get involved

The code repositories are private for now, and no licence has been published yet, so please ask before you use the code.

- **Do you run MOSIP?** A test environment to try this on is what the project needs most.
- **Want a demo or access to the code?** Say what you would like to evaluate.
- **Are you a security, privacy or MOSIP expert?** Critical reviews are welcome.

**[Open an issue](https://github.com/mosip-ai/.github/issues)** to start. Issues are public, so please leave out logs, addresses and personal data. Do not report a security problem in a public issue. Ask for a private contact there instead.

**If you have access and want to contribute**

1. Agree on the change in an issue first.
2. Work on a branch and open a pull request. `docs/BRANCHING.md` in each repository has the rules.
3. Run the tests of the repository: `mvn install`, or `npm test` and `npm run test:pages` for the web pages.
4. A change of the API or a message starts in `aip-contracts`. A test in each service compares the code with it.
5. Never put real logs, addresses or personal data into a repository, a test or an issue.

**Licence:** none yet. Until one is published, all rights are reserved.
**Support:** there is no paid support and no promised time for an answer.

<details>
<summary><strong>Words used on this page</strong></summary>

| Word | Meaning |
| --- | --- |
| **Site** | One MOSIP installation that the add-on reads |
| **Stage** | One step of registration processing in MOSIP, for example `bio-dedupe` |
| **bio-dedupe** | The stage that compares biometrics, so that nobody is registered twice |
| **Packet Manager** | The MOSIP service that gives access to the files of a registration |
| **UIN, VID** | The ID number of a resident, and a replaceable number that stands for it |
| **WebSub hub** | The MOSIP service that delivers events to subscribers |
| **Broker** | The server that carries messages between programs, here Kafka or ActiveMQ |
| **Evidence** | Numbers and events that code collected, each with its source and time |
| **Passage** | A piece of an approved document |
| **Embedding model** | A model that finds texts with a similar meaning |
| **Mutual TLS** | An encrypted connection where both sides show a certificate |
| **Isolation forest** | A statistical method that finds unusual entries without examples of fraud |

</details>

<details>
<summary><strong>Repositories</strong></summary>

| Repository | Purpose |
| --- | --- |
| `aip-deployment` | Demo, Docker Compose, Helm charts, operation and security documents. **Start here** |
| `aip-gateway` | Login, roles, limits, audit trail, kill switches |
| `aip-console` | Web pages |
| `aip-operations` | Operations assistant |
| `aip-knowledge` | Knowledge assistant |
| `aip-capacity` | Capacity prediction |
| `aip-risk` | Fraud intelligence |
| `aip-document` | Document quality: checker at the site, results on the platform |
| `aip-collector` | Add-on that reads, cleans and sends operational data |
| `aip-mosip-profiles` | What the add-on knows about MOSIP modules and versions |
| `aip-contracts` | API and message definitions |
| `aip-java-libs` | Shared technical libraries |
| `aip-models` | Model register and model cards |
| `aip-system-tests` | Tests across all running services |

</details>

*Checked against the code on 1 January 2027.*
