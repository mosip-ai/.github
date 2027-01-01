# IDLantern: full documentation

### Evidence-based AI assistance for teams running MOSIP® installations

Find causes, get answers and see risks early, with the evidence shown. IDLantern sits beside a [MOSIP](https://docs.mosip.io/) installation and gives the people who run it five kinds of help: explaining faults, answering questions, predicting capacity, spotting unusual activity and checking scanned documents. It needs no change to MOSIP code, has no way to change registrations or identity data, and can be removed at any time.

![The live flow page shows each registration stage. The biometric check is marked as stopped, with 375 registrations waiting.](https://raw.githubusercontent.com/mosip-ai/.github/main/profile/live-flow.png)

*One example: registrations are stuck, and the live flow shows where. Sample page with invented data.*

> **Where it stands:** all five capabilities are built and run together in a laptop demo with a simulated MOSIP. It has **not yet run beside a real MOSIP**, so it is ready to evaluate, not for production. The code is private for now. **[Ask for a demo or for access](#get-involved)**.
>
> IDLantern is an independent project. It is not an official MOSIP project and is not endorsed by MOSIP. The name MOSIP® only says which system it works with, see the [MOSIP trademark policy](https://mosip.io/ip_policy). Some addresses and technical names still contain `mosip-ai`, from an earlier name of this project.

This is the full documentation, with installation, API, operation and every setting. For a shorter introduction, read the **[overview](https://github.com/mosip-ai)**.

**New here?** [Why it exists](#why-it-exists) · [What you get](#what-you-get) · [Where it helps](#where-it-helps) · [What is ready](#what-is-ready-and-what-is-not)

**Evaluating?** [How it works](#how-it-works) · [Security](#security-and-privacy) · [Reliability](#reliability) · [Measured results](#what-was-measured) · [Limits](#known-limits)

**Adopting?** [Your path](#your-path-from-first-look-to-production) · [Try it](#2-try-it-on-a-laptop) · [Install](#4-install-it-on-kubernetes) · [API](#use-it-from-your-own-tools) · [Operate](#operate-it) · [Configuration](#configuration-reference)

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
| **4. Install** | [Put the platform on its own cluster](#4-install-it-on-kubernetes) | Kubernetes, PostgreSQL, a broker, Keycloak | Login, pages and audit trail work, a restore was tried |
| **5. Connect** | [Add-on beside a MOSIP **test** site](#5-connect-your-mosip) | Read-only accounts | The profile check shows only expected differences |
| **6. Trial** | One capability at a time, and compare each result with what people find | Some weeks, and a reviewer | 8 of 10 reviewed causes are right, or the target that you set |
| **7. Run** | [Operate it](#operate-it): alerts, backups, approvals, model checks | A team on duty | Two people can switch it off |
| **8. Extend** | [Own stages, models, tools](#make-it-yours) | A developer or operator | |

Start with the operations assistant. It needs no personal data except registration IDs in error records, and shows its value first. Install capacity prediction at the same time, because it needs weeks of history.

### 1. What you need

| For | You need |
| --- | --- |
| **Everything** | Access to the code and the images. Both are private for now, so [ask for it](#get-involved) |
| **The laptop demo** | Docker with Compose, Git, 16 GB of memory (the demo uses about 6), 20 GB of free disk space, the free ports 8080, 8090, 8099 and 8443 |
| **Building it** | Java 21, Maven 3.9 or later, Node.js 22 or later, Docker |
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

The demo runs the real platform with Kafka, Elasticsearch, Prometheus, PostgreSQL and Keycloak, next to a simulated MOSIP with five faults that you can switch on.

```bash
git clone https://github.com/mosip-ai/aip-deployment.git
cd aip-deployment/demo
docker login ghcr.io -u YOUR-GITHUB-NAME     # the password is a GitHub token that can read packages
cp .env.example .env
```

In `.env`, set `DEMO_DATA=invented`. Then enter the address, name and key of your model, or leave `AIP_MODEL_URL` empty to start without one.

```bash
docker compose up -d --wait
docker compose run --rm demo-setup
```

After the first download this takes a few minutes. `demo-setup` ends with:

```text
Ready. Web pages: https://localhost:8090, simulator: http://localhost:8099
```

**See it work**

1. Show the password of the first account:

   ```bash
   docker compose run --rm --no-deps -T --entrypoint cat setup /secrets/local/first-password
   ```

2. Open `https://localhost:8443` and `https://localhost:8090` once and accept the local certificates. Sign in as `first-person`.
3. Open the simulator at `http://localhost:8099` and switch on a fault.
4. Watch the stage turn red in the **Live flow**, without a reload.
5. Wait about three minutes, then select **Find the cause**. Without a model, the report shows what is unusual and its evidence. It names a cause only if the log shows one.
6. Sign in as `second-person` in a private window and review the report. The person who asked cannot do it.

**Stop it, or delete everything**

```bash
docker compose stop                                 # keep everything
docker compose --profile setup down --volumes       # remove the demo. Databases in your own PostgreSQL stay
./start-fresh.sh                                    # delete all data and start again. It asks first
```

On Windows, `start-fresh.cmd` does the same. It has not been tried on Windows yet.

The demo guide in `aip-deployment/demo` has a 40-minute tour. It can also play your own log files, which are masked first and stay on your computer. **They can hold personal data, so ask who is responsible for it first.**

### 3. Decide

| Question | Our advice |
| --- | --- |
| Which capability first? | Operations, and capacity in the background |
| Which model? | One on your own hardware. Measure it with the benchmark in `aip-operations`, then approve its card in `aip-models` with an end date. To begin, no model at all is fine |
| Kafka or ActiveMQ? | The one your team knows. Both pass the same tests |
| What may the model receive? | If another organisation runs it, start with `model.sends.exceptions: false` until the owner of the data agrees |
| Fraud and document checks? | Later. They need a legal basis, an impact assessment and trained analysts |

### 4. Install it on Kubernetes

The charts have been checked with Helm and accepted by a Kubernetes API server, but not run in a cluster yet. Plan time for the first try. `aip-deployment/docs/installation.md` has every detail.

1. **Get the code and create the namespace.**

   ```bash
   git clone https://github.com/mosip-ai/aip-deployment.git
   cd aip-deployment
   kubectl apply -f namespaces/ai-platform.yaml
   ```

2. **Create a database for each service**, with one account for the owner and one for the service. For the gateway:

   ```sql
   create role aip_gateway_owner login password '...';
   create role aip_gateway_app login password '...';
   create database aip_gateway owner aip_gateway_owner;
   revoke all on database aip_gateway from public;
   grant connect on database aip_gateway to aip_gateway_app;
   ```

   Do the same for `aip_operations`, `aip_knowledge`, `aip_capacity`, `aip_risk` and `aip_document_results`. In `aip_knowledge`, a superuser also runs `create extension vector`.

3. **Set up the login system.** Create the [eight roles](#security-and-privacy) in a realm, the public client `aip-console` with PKCE, and the audience `aip-platform` in the tokens. `compose/setup/realm.json` shows a working example. Do not import its local clients and people.
4. **Set up the broker.** `compose/kafka/setup.sh` creates the channels and rights for Kafka (`REPLICATION_FACTOR=3`), and `compose/activemq/activemq.xml` shows them for ActiveMQ.
5. **Create the [secrets](#secrets)** in the namespace `aip-edge`.
6. **Write your values.** Start from `charts/ai-platform/ci/example-values.yaml`, which holds every required value.
7. **Install.**

   ```bash
   helm dependency update charts/ai-platform
   helm upgrade --install ai-platform charts/ai-platform --namespace aip-edge --values site.yaml
   ```

   Until the first release there are no published charts. Clone the service repositories next to `aip-deployment` and run `tools/use-local-charts.sh` instead of the first command.

8. **Check it.**

   ```bash
   kubectl get pods --namespace aip-edge
   ```

   All pods should be ready. Then sign in to the web pages. `GET /api/v1/features` should show that everything is switched off.

### 5. Connect your MOSIP

Begin with a **test** environment. A connection is a file, not a fork:

```yaml
site: example
base: mosip-base
systems: [registration-processor, id-authentication, other-services]
capabilities: { operations: on, capacity: on }
connectors:
  kubernetes: {}
  prometheus: { url: "http://prometheus.monitoring:9090" }
  elasticsearch:
    url: http://elasticsearch.logging:9200
    indices: ["logstash-*"]
    secretRef: mosip-logs
  kafka: { bootstrapServers: "kafka.kafka:9092" }    # queue positions only
```

1. **Create read-only accounts** for the sources that you want to use. Leave out the others.

   | Source | Right |
   | --- | --- |
   | Kafka | `Describe` on topics, consumer groups and the cluster. Not `Read` |
   | Elasticsearch | `read` on the log indices, `monitor` on the cluster |
   | Prometheus | Queries |
   | Kubernetes | `list` on pods and events in the MOSIP namespaces. The chart creates the role |

2. **Create the namespace and the secrets** of the add-on.

   ```bash
   kubectl apply -f namespaces/mosip-addon.yaml
   ```

3. **Install the add-on.** Put the file above under `aip-collector.profile.site` in your values. Start from `charts/mosip-addon/ci/example-values.yaml`.

   ```bash
   helm dependency update charts/mosip-addon
   helm upgrade --install mosip-addon charts/mosip-addon --namespace mosip-ai-addon --values site.yaml
   ```

4. **Add the name of the site** to `aip-gateway.sites` and `aip-console.sites` on the platform.
5. **Test the connection, then switch on `collection`.** Until then, the add-on reads nothing.
6. **Read the profile check** on the page **Sites**. It lists what differs between the file and your MOSIP.
7. **Switch on one capability at a time.**

To leave, uninstall the add-on and delete the accounts. MOSIP is not affected:

```bash
helm uninstall mosip-addon --namespace mosip-ai-addon
```

**Good to know:** the two sensitive capabilities need settings in MOSIP. Document checks need a client that is allowed in Packet Manager (`auth.server.admin.allowed.audience`). Fraud checks for ID Authentication need a client with a subscriber role at the WebSub hub.

<details>
<summary><strong>Run it for development, without MOSIP</strong></summary>

Build the shared libraries first, then the services, then the images.

```bash
for r in aip-contracts aip-java-libs aip-mosip-profiles aip-gateway aip-operations aip-knowledge \
         aip-capacity aip-risk aip-document aip-collector; do
  (cd $r && mvn install -DskipTests) || break
done
(cd aip-console && npm ci && npm run build)

for s in aip-gateway aip-console aip-operations aip-knowledge aip-capacity aip-risk aip-collector; do
  docker build -t $s:dev $s
done
docker build --file aip-document/checker/Dockerfile -t aip-document:dev aip-document
docker build --file aip-document/results/Dockerfile -t aip-document-results:dev aip-document
```

```bash
cd aip-deployment/compose
docker compose -f compose.yaml -f compose.kafka.yaml up -d --wait      # or compose.activemq.yaml
```

The first start creates certificates and random passwords in a Docker volume. Add `-f compose.collector.yaml` with `AIP_BROKER=kafka` for the collector, and `-f compose.monitoring.yaml` for Grafana at `http://localhost:3000`. This setup is for development. It has one broker, one database and no backups.

To see only the web pages with a pretended login and invented answers: `npm ci && npm start` in `aip-console`, then open `http://localhost:4173`.

</details>

## Use it from your own tools

Everything on the web pages uses the same API, so your own tools can do it too. The API files in `aip-contracts` (OpenAPI 3.1) are the source of truth, and a test in each service compares them with the code.

The answers below were recorded from the laptop demo on 1 January 2027, without a language model, and shortened with `…`. The data is invented.

**Get a token.** In the folder `aip-deployment/demo`, with the demo running and `jq` installed:

```bash
secret() { docker compose run --rm --no-deps -T --entrypoint cat setup "/secrets/local/$1"; }
secret ca.crt > /tmp/aip-ca.crt
token=$(curl -s --cacert /tmp/aip-ca.crt https://localhost:8443/realms/aip/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=local-analyst -d "client_secret=$(secret analyst-secret)" | jq -r .access_token)
aip() { curl -s --cacert /tmp/aip-ca.crt -H "Authorization: Bearer $token" -H 'Content-Type: application/json' "$@"; }
```

A token is valid for five minutes here. The other local clients are `local-reviewer`, `local-operator` and `local-auditor`. They exist only in the local installation.

**What is the state of my site?**

```bash
aip "https://localhost:8080/api/v1/site-status?site=example-test" \
  | jq -c '.systems[].stages[]? | select(.state != "OK") | {name, state, problems, waiting, consumers}'
```

```json
{"name":"bio-dedupe","state":"PROBLEM","problems":[{"rule":"QUEUE_WITHOUT_CONSUMER","state":"PROBLEM","description":"messages wait, but nobody reads the queue","value":21.0}],"waiting":21,"consumers":0}
```

**Why is it so?**

```bash
aip -d '{"site":"example-test","question":"Why are registrations stuck in biometric deduplication?"}' \
  https://localhost:8080/api/v1/investigations
```

The answer comes at once, with status 202. Ask for the `id` until the status is `IN_REVIEW`:

```bash
aip https://localhost:8080/api/v1/investigations/<id>
```

```json
{
  "status": "IN_REVIEW",
  "report": {
    "findings": [],
    "anomalies": [{
      "rule": "QUEUE_WITHOUT_CONSUMER", "subject": "bio-dedupe", "value": 68.0, "evidenceId": "E1",
      "description": "bio-dedupe: messages wait, but nobody reads the queue"
    }],
    "missingSources": [{ "source": "MODEL", "reasonCode": "NO_ANSWER" }]
  },
  "evidence": [{
    "id": "E1", "source": "QUEUES", "subject": "bio-dedupe",
    "facts": { "waitingAtStart": 0, "waitingAtEnd": 68, "consumersNow": 0, "runBy": "regproc-group3", "…": "…" }
  }]
}
```

Without a model, the report says what is unusual and why it thinks so, and `findings` stays empty. If the log shows a fault, the rules name its cause in `diagnoses`. With a model, `findings` also names the most likely cause in words, with the numbers of its evidence.

**Ask the documents**

```bash
aip -d '{"question":"What do I do when landing zone storage is at 95 percent?"}' https://localhost:8080/api/v1/questions
```

```json
{
  "status": "PASSAGES_ONLY", "reasonCode": "MODEL_UNAVAILABLE",
  "passages": [{
    "label": "P1", "collection": "demo-runbooks", "title": "Storage of the landing zone",
    "text": "… 2. At 95 percent, ask the registration centres to pause their uploads. The registration client keeps the packets. …"
  }]
}
```

A question without an approved source gets `"status": "NO_SOURCE"` and no invented answer.

**When something is refused**

| Status | Code | Meaning | What to do |
| --- | --- | --- | --- |
| 400 | `invalid-request` | The request does not fit the API file | Compare it with the API file |
| 401 | `login-required` | No token, or it has ended | Get a new one |
| 403 | `not-allowed` | The role of this account does not allow it | Use an account with the right role |
| 404 | `not-found` | For example an address that does not exist, or a site that has never reported | Check the name |
| 405, 415 | `method-not-allowed`, `unsupported-media-type` | Wrong method, or a content type that is not accepted | Compare it with the API file |
| 409, 422 | varies | The state or the content does not allow it, for example a question that seems to hold personal data | Read `detail` |
| 413 | `request-too-large` | More than 64 KB, or 22 MB for documents | Send less |
| 429 | `too-many-requests`, `daily-limit` | More requests in a minute, or more document checks in a day, than allowed | Wait, then try again |
| 503 | `switched-off` | The feature is switched off | Ask a platform operator |
| 503 | `audit-unavailable` | The audit entry could not be written, so nothing was done | Try again, then look at the database of the gateway |
| 404 | `not-installed` | This capability is not part of the installation | Set its address in `aip-gateway.services` |
| 503 | `service-unavailable`, `service-busy`, `temporarily-unavailable` | The service is down or has too much to do. The others work | Try again, then look at the pod |
| 504 | `service-timeout` | The service did not answer in time | Try again |

```json
{"title":"Forbidden","status":403,"code":"not-allowed"}
```

Repeat a request only after 429, 503 and 504, and with a growing pause.

<details>
<summary><strong>All addresses of the API</strong></summary>

Everything goes through the gateway. Each address needs a token with one of the roles named.

**aip-gateway: switches, approvals, sites and audit**

| Method and path | What it does | Role |
| --- | --- | --- |
| `GET /api/v1/features` | List all features with their current state | `platform-operator`, `auditor` or `data-protection-officer` |
| `PUT /api/v1/features/{feature}` | Switch a feature on or off | `platform-operator` |
| `PUT /api/v1/features/{feature}/approval` | Allow the use of a restricted feature until a date | `data-protection-officer` |
| `DELETE /api/v1/features/{feature}/approval` | Take an approval back, which also switches the feature off | `data-protection-officer` |
| `POST /api/v1/connectivity-checks` | Ask the add-on at one site to answer | `platform-operator` |
| `GET /api/v1/connectivity-checks/{id}` | Status of one check | `platform-operator` |
| `GET /api/v1/profile/check` | Latest profile check of each site | `platform-operator` |
| `GET /api/v1/audit-entries` | Search the audit trail, newest first | `auditor` |
| `GET /api/v1/audit-entries/verification` | Recompute the hash chain of a range of entries | `auditor` |
| `GET /api/v1/people` | Names for accounts that a page shows | Any role of the platform |

**aip-operations: live state, investigations and fixes**

| Method and path | What it does | Role |
| --- | --- | --- |
| `POST /api/v1/investigations` | Start an investigation | `analyst` |
| `GET /api/v1/investigations` | List investigations, newest first, without evidence and report | `analyst` or `reviewer` |
| `GET /api/v1/investigations/{id}` | Status, evidence and report | `analyst` or `reviewer` |
| `GET /api/v1/investigations/{id}/events` | Progress as it happens | `analyst` or `reviewer` |
| `GET /api/v1/investigations/{id}/similar` | Earlier investigations of the same system with the same first cause at the same place | `analyst` or `reviewer` |
| `POST /api/v1/investigations/{id}/review` | Approve, correct or reject the report | `reviewer`, but not the person who asked |
| `GET /api/v1/site-status` | State of every stage and service now | `analyst` or `reviewer` |
| `GET /api/v1/site-status/events` | State of every stage and service as it changes | `analyst` or `reviewer` |
| `GET /api/v1/site-status/issues` | Errors and warnings in the logs of the site, equal ones together | `analyst` or `reviewer` |
| `GET /api/v1/site-status/analysis` | What the errors of a site mean together | `analyst` or `reviewer` |
| `GET /api/v1/site-status/issues/{issueId}` | One error with its stack trace, its explanation and when it happened | `analyst` or `reviewer` |
| `GET /api/v1/site-status/fixes` | What people recorded as the fix when the same causes were there before | `analyst` or `reviewer` |
| `POST /api/v1/site-status/fixes` | Record what fixed a problem | `analyst` or `reviewer` |
| `DELETE /api/v1/site-status/fixes/{id}` | Delete a fix that is wrong or holds what it should not | `analyst` for the own ones, `reviewer` for all |
| `GET /api/v1/site-status/records/{recordId}/request` | What the logs of all services say about the request of one error | `analyst` or `reviewer` |

**aip-knowledge: questions and documents**

| Method and path | What it does | Role |
| --- | --- | --- |
| `POST /api/v1/questions` | Ask a question | Any role of the platform |
| `GET /api/v1/collections` | List the collections that you may read | Any role of the platform |
| `PUT /api/v1/collections/{name}` | Create a collection or change its title and readers | `knowledge-administrator` |
| `POST /api/v1/documents` | Upload a document or a new version of it | `knowledge-administrator` |
| `GET /api/v1/documents` | List documents with their versions | `knowledge-administrator` |
| `GET /api/v1/documents/{id}` | Read a document with its versions | `knowledge-administrator` |
| `GET /api/v1/documents/{id}/versions/{version}/passages` | Read the text as it is searched and shown | `knowledge-administrator` |
| `GET /api/v1/documents/{id}/versions/{version}/file` | Download the uploaded file | `knowledge-administrator` |
| `POST /api/v1/documents/{id}/versions/{version}/approval` | Publish or reject a version | `knowledge-administrator`, but not the person who uploaded it, unless the installation allows this |
| `POST /api/v1/documents/{id}/versions/{version}/withdrawal` | Take a published version out of the search at once | `knowledge-administrator` |

**aip-capacity: forecasts**

| Method and path | What it does | Role |
| --- | --- | --- |
| `GET /api/v1/capacity/forecasts` | List the newest forecast of every resource, the most urgent first | `analyst` or `platform-operator` |
| `POST /api/v1/capacity/forecasts` | Calculate all forecasts now instead of in the night | `platform-operator` |
| `GET /api/v1/capacity/forecasts/{id}` | Read a forecast with its points | `analyst` or `platform-operator` |
| `GET /api/v1/capacity/planned-events` | List planned events of the last year and of the future | `analyst` or `platform-operator` |
| `POST /api/v1/capacity/planned-events` | Announce a time with unusual load | `platform-operator` |
| `DELETE /api/v1/capacity/planned-events/{id}` | Withdraw a planned event | `platform-operator` |
| `GET /api/v1/capacity/limits` | List the known size of every resource | `analyst` or `platform-operator` |
| `PUT /api/v1/capacity/limits` | Enter a limit that no measurement shows | `platform-operator` |

**aip-risk: cases**

| Method and path | What it does | Role |
| --- | --- | --- |
| `GET /api/v1/risk-cases` | List cases, the highest score first, 200 at most | `risk-analyst` |
| `GET /api/v1/risk-cases/{id}` | Read a case | `risk-analyst` |
| `POST /api/v1/risk-cases/{id}/verdict` | Close a case with a verdict | `risk-analyst` |
| `POST /api/v1/risk-cases/{id}/review` | Give a second opinion on a closed case | `risk-analyst`, but not the person who closed it |
| `POST /api/v1/risk-cases/runs` | Look at the last days now instead of in the night | `risk-analyst` |
| `GET /api/v1/risk-cases/fairness` | Compare how often groups of centres got a case | `risk-analyst`, `auditor` or `data-protection-officer` |

**aip-document-results: document checks**

| Method and path | What it does | Role |
| --- | --- | --- |
| `POST /api/v1/document-checks` | Ask for a check | `quality-analyst` |
| `GET /api/v1/document-checks` | List the newest checks, 100 at most, without registration IDs | `quality-analyst` |
| `GET /api/v1/document-checks/{id}` | Read a check with its flags | `quality-analyst` |
| `GET /api/v1/document-checks/centres` | Compare centres | `quality-analyst`, `auditor` or `data-protection-officer` |

</details>

<details>
<summary><strong>Messages between the parts</strong></summary>

Each message is a CloudEvent in JSON, and its form is checked when it is sent and when it arrives. These names belong to the platform's own broker. They are not MOSIP topics. On ActiveMQ, each channel is the virtual topic `VirtualTopic.<channel>`.

| Channel | From | To | Content | Kept for |
| --- | --- | --- | --- | --- |
| `ai.registration.metrics` | Collector | Operations, capacity | Length and speed of each stage | 7 days |
| `ai.pipeline.events` | Collector | Operations | Cleaned warnings and errors | 7 days |
| `ai.infrastructure.events` | Collector | Operations, capacity | Processor, memory, storage, restarts, events of pods | 7 days |
| `ai.security.signals` | Collector | Risk | Approved fields for the search for fraud. Restricted | 7 days |
| `ai.collector.requests` | Gateway, operations | Collector | Connection check, log search | 24 hours |
| `ai.collector.replies` | Collector | Gateway, operations | Answers, profile check, names of stages and services | 24 hours |
| `ai.document.requests` | Document results | Document checker | Which scan to check. Restricted | 24 hours |
| `ai.document.results` | Document checker | Document results | Flags, never content. Restricted | 7 days |
| `ai.control.commands` | Gateway | All | Feature switches | 7 days |
| `ai.audit.events` | All services | Gateway | Audit entries | 7 days |
| `ai.deadletter` | All | You | Messages that could not be handled, without their content | 7 days |

The times are those of the Kafka setup in `aip-deployment`.

</details>

## Operate it

### What to watch

| Signal | Where |
| --- | --- |
| **Is a service alive and ready?** | `https://<pod>:8081/actuator/health/liveness` and `/readiness` |
| **Metrics** | `https://<pod>:8081/actuator/prometheus`. With the Prometheus Operator, set `monitoring.scrape` and `monitoring.alerts` |
| **Dashboards** | Six for Grafana, installed by the chart |
| **Logs** | `kubectl logs --namespace aip-edge deployment/aip-operations`. JSON, with the trace ID of the request |
| **Traces** | OpenTelemetry, if you provide a collector |

<details>
<summary><strong>The 13 alerts and what to do first</strong></summary>

| Alert | Look at | Good to know |
| --- | --- | --- |
| `AipServiceDown` | The pods and their events | The other services go on. After an update, go back |
| `AipJobTooOld` | Dashboard "Investigations", the model server, then the collector | A restart of `aip-operations` loses nothing |
| `AipMessagesNotSent` | The broker and the end date of the certificate | Messages wait in the database. Never delete the table `aip_outbox` |
| `AipPersonalDataStopped` | Log of the collector. It shows the rule, never the value | Nothing was sent. Tell the data protection officer |
| `AipServerPaused` | The server that is named | The pause ends by itself |
| `AipAuditEntryLost` | Channel `ai.deadletter`, then the gateway and its database | Tell the auditor about the gap |
| `AipAuditExportStopped` | Log of the gateway | "Differs from its copy" means that the trail was changed or an old backup restored. Keep both |
| `AipMessageRefused` | The versions of sender and receiver | Usually they were not updated together |
| `AipManyErrors` | Dashboard "Service health", then the log with the trace ID | |
| `AipModelAnswersUnusable` | Was the model or its server changed? | Compare the model with its card, or switch off `models` |
| `AipApprovalEnds` | Is the capability still needed? | The data protection officer approves again, or lets it end |
| `AipNightlyWorkMissing` | Log of `aip-risk` or `aip-capacity` | It can be started by hand on the web pages |
| `AipBackupTooOld` | Your backup job | It has to report `aip_backup_last_success_timestamp_seconds` |

</details>

### Everyday tasks


| Task | How |
| --- | --- |
| **Switch a capability off** | Page **Features**, or `PUT /api/v1/features/<name>`. It takes about 30 seconds. If the broker is down, stop the service instead |
| **Stop everything beside MOSIP** | `helm uninstall mosip-addon --namespace mosip-ai-addon` |
| **Update** | Test site first. `helm upgrade` changes the database, then replaces the pods one after another. Platform first, add-on second |
| **Go back** | `helm history ai-platform --namespace aip-edge`, then `helm rollback ai-platform <number> --namespace aip-edge --wait`. The database stays as it is |
| **Back up** | All databases of the platform and the one of Keycloak, with the tool of your PostgreSQL. Keep a copy that the administrators cannot change. Proposed targets, not measured: 15 minutes of lost data at most, back within 4 hours |
| **Restore** | Stop the services, restore, start them, and ask `GET /api/v1/audit-entries/verification`. It must say `"intact": true` |
| **Scale** | Gateway, operations and knowledge grow by themselves up to `autoscaling.maxReplicas`. Watch the connections of PostgreSQL. More collectors do not read faster, because only one reads |
| **Renew certificates and secrets** | Replace the secret, then restart the pods |

**Regular work**

| When | What |
| --- | --- |
| Each week | Compare the quality of the models with their cards |
| Each month | Read the fairness report and the profile check |
| Each quarter | Try a restore. Review roles and approvals |
| Each year | Renew certificates. Review the threat model and the impact assessments |

### If something does not work

| What you see | Likely reason | What to do |
| --- | --- | --- |
| `denied` or `unauthorized` when images are loaded | The GitHub token may not read packages | Use a classic token with `read:packages` |
| `port is already allocated` | Another program uses 8080, 8090, 8099 or 8443 | Stop it, or set `AIP_GATEWAY_PORT` for the API |
| The chart refuses to install | A required value is missing | The message names it. Compare with `ci/example-values.yaml` |
| A pod does not get ready | Database, login system or certificate cannot be reached | Look at the log of the pod, then at its `networkPolicy` |
| The collector stops at the start | The site file is not valid | The log lists every error in it |
| A page says that a feature is switched off | All features start switched off | Switch it on. After a restart of a service, wait 30 seconds |
| The live flow shows "no data" | `collection` is off, or a source is not connected | Page **Sites** shows each source and what is missing |
| Reports have no explanation | No model, its approval has ended, or it does not answer | The report and the log of `aip-operations` name the reason |
| The pages show IDs instead of names | The gateway may not read accounts | Check `login.people` and the role `view-users` |
| Errors arrive late or not at all | Log records take longer than 30 seconds to arrive | Raise `aip.collector.schedule.log-delay` |
| Forecasts have no date | The history is too short, or repeating last week is just as good | Wait. Eight weeks are needed for more than low confidence |

## Configuration reference

Most installations set about 30 values. The rest have defaults that you can leave alone. Open only the part you need.

**How the pieces fit.** Each service starts with its built-in defaults. The Helm chart writes your values into `/app/config/application.yaml`. Anything the chart does not name goes under `extraConfig`, in the same form as a Spring setting. Secrets are never in these files: each one is a mounted file whose name is the name of the setting.

**How to read the tables**

- **Mandatory:** *Yes* means that the chart or the service refuses to start without it. *Conditional* names the condition.
- **Default:** *none* means that there is no value and you have to choose one.
- Where a setting applies is written above each table: **Kubernetes**, **Compose** (development and demo) or **all**.
- An environment variable sets the same thing as a Spring setting: capital letters, `_` for each dot, and no hyphens. `aip.operations.rules.now` becomes `AIP_OPERATIONS_RULES_NOW`.

### What you must decide

| Decision | Settings | If you do nothing |
| --- | --- | --- |
| Which MOSIP sites are connected | `aip-gateway.sites`, `aip-console.sites`, `profile.site.site` | No site can be used. The name must be the same in all three |
| Where the database, broker and login system are | `database.url`, `broker.*`, `login.*` of each service | The chart refuses to install |
| Who may connect to what | `networkPolicy.*` of each service | The chart refuses the required ones. Every other connection is blocked |
| Which language model, and until when | `model.url`, `model.name`, `model.approvedUntil` | Reports name a cause only if the log shows one, and questions get passages without a written answer |
| What the model may receive | `model.sends.*`, `model.suggestSolutions` | Names of exceptions and places in the code are sent, passages of documents are not |
| The time zone of the site | `timeZone` of capacity and risk | Days begin at midnight UTC |
| How long data is kept | `retention.*`, `keep.*` | The defaults below |
| What leaves the MOSIP site | `profile.site.capabilities`, `profile.site.connectors` | Only what is listed is read |

**Settings that depend on each other**

- `model.url` needs `model.name` and `model.approvedUntil`. The same goes for `embedding` and `rerank`.
- `model.sends.documents` has an effect only with `knowledge.url` and `suggestSolutions: true`.
- `login.people.url` of the gateway needs the secret `aip.gateway.people.client-secret`.
- `websub.enabled` needs the connector `websub`, the capability `risk` and `websub.hub`.
- The address in `aip-gateway.services` must be a name in the certificate of that service.
- `opens` must be before `closes`, and `keep.signals` longer than `daysAgain`.
- `answerWithin` must be shorter than the 24 hours for which the broker keeps the requests.

<details>
<summary><strong>Helm: values that the service charts share</strong></summary>

Applies to **Kubernetes**, charts `aip-gateway`, `aip-operations`, `aip-knowledge`, `aip-capacity`, `aip-risk` and `aip-document-results`. In the combined chart `ai-platform`, put them under the name of the service. `NAME` stands for the name of the service, and `NAME_` for the same with underscores.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `image.repository` | Where the image comes from | `ghcr.io/mosip-ai/NAME` | Image name | No | `registry.example/NAME` | Use your own registry for sites without internet |
| `image.tag` | Version of the image | `""` (version of the chart) | Tag | No | `0.1.0` | A tag can be moved to other content |
| `image.digest` | Exact image | `""` | `sha256:` and 64 hex digits | No, recommended in production | `sha256:<64 hex digits>` | Wins over the tag. Protects against an exchanged image |
| `imagePullSecrets` | Accounts for a private registry | `[]` | List of secret names | Conditional: private registry | `[{ name: registry }]` | Use an account that can only read |
| `database.url` | PostgreSQL of this service | `""` | Begins with `jdbc:postgresql://` | Yes | `jdbc:postgresql://db.example:5432/aip_gateway?sslmode=verify-full&sslrootcert=/run/secrets/tls/ca.crt` | Each service has its own database. Keep `sslmode=verify-full` |
| `database.appRole` | Account of the running service, gets its rights from the migration job | `NAME_app` | Small letters, digits, `_`, 63 at most | No | `aip_gateway_app` | It owns no tables. In the gateway it can add audit entries and not change them |
| `login.issuerUri` | Address of the login system as written in its tokens | `""` | `https://...` | Yes | `https://login.example/realms/aip` | Tokens of any other issuer are refused |
| `login.jwkSetUri` | Address of its signing keys | `""` | `https://...` | Yes | `https://login.example/realms/aip/protocol/openid-connect/certs` | Needs a certificate from the authority in the TLS secret |
| `broker.type` | Broker of the platform | `kafka` | `kafka`, `activemq` | Yes | `activemq` | The same for all services and for the add-on |
| `broker.address` | Its address | `""` | Kafka: `host:port,...`. ActiveMQ: `failover:(ssl://...)` | Yes | `broker-1.example:9092,broker-2.example:9092` | Not the broker of MOSIP. The chart always uses mutual TLS |
| `secrets.tls` | Secret with certificate and key stores | `NAME-tls` | Secret name | Yes | `aip-gateway-tls` | The name in the certificate is the account at the broker |
| `secrets.app` | Secret with the passwords of the running service | `NAME-app` | Secret name | Yes | `aip-gateway-app` | See [Secrets](#secrets) |
| `secrets.owner` | Secret with the database owner | `NAME-owner` | Secret name | Yes | `aip-gateway-owner` | Used only by the migration job |
| `extraConfig` | More Spring settings | `{}` | YAML | No | `{ logging: { level: { root: WARN } } }` | Wins over everything else in the file. Never put a secret here |
| `resources.requests` | Reserved processor time and memory | see next table | Kubernetes quantities | No | `{ cpu: 500m, memory: 768Mi }` | Too little makes answers slow |
| `resources.limits.memory` | Most memory | see next table | Kubernetes quantity | No | `1Gi` | The service is stopped and started again above it |
| `migration.resources.requests` | For the database migration job | `{ cpu: 100m, memory: 256Mi }` | Kubernetes quantities | No | | |
| `migration.resources.limits` | For the database migration job | `{ memory: 512Mi }` | Kubernetes quantity | No | | |
| `networkPolicy.monitoring` | Who may read the metrics | `[]` | List of NetworkPolicy peers | No | `[{ namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: monitoring } } }]` | Empty: nobody. Metrics hold no personal data |
| `networkPolicy.database` | Where the database is | `{ port: 5432, peers: [] }` | Port and at least one peer | Yes | `{ port: 5432, peers: [{ ipBlock: { cidr: 192.0.2.10/32 } }] }` | Name the smallest range |
| `networkPolicy.broker` | Where the broker is | `{ port: 9092, peers: [] }` | Port and at least one peer | Yes | `{ port: 61617, peers: [...] }` for ActiveMQ | |
| `networkPolicy.login` | Where the login system is | `{ port: 443, peers: [] }` | Port and at least one peer | Yes | | |
| `networkPolicy.tracing` | Where your OpenTelemetry collector is | `{ port: 4318, peers: [] }` | Port and peers | No | | Empty: no traces leave the service |
| `nodeSelector` | On which nodes it runs | `{}` | Labels | No | `{ pool: platform }` | |
| `tolerations` | Node taints that it accepts | `[]` | List | No | | |

**What differs from service to service**

| Chart | Number of pods | Requests | Memory limit | Who may call it (required) |
| --- | --- | --- | --- | --- |
| `aip-gateway` | `autoscaling`: 2 to 6 at 70 % processor use | `{ cpu: 500m, memory: 768Mi }` | `1Gi` | `networkPolicy.api` |
| `aip-operations` | `autoscaling`: 2 to 6 at 70 % | `{ cpu: 500m, memory: 768Mi }` | `1Gi` | `networkPolicy.gateway` |
| `aip-knowledge` | `autoscaling`: 2 to 6 at 70 % | `{ cpu: 500m, memory: 768Mi }` | `1Gi` | `networkPolicy.callers` |
| `aip-capacity` | `replicas`: 2 (1 to 5) | `{ cpu: 250m, memory: 768Mi }` | `1Gi` | `networkPolicy.gateway` |
| `aip-risk` | `replicas`: 2 (1 to 5) | `{ cpu: 500m, memory: 1Gi }` | `1536Mi` | `networkPolicy.gateway` |
| `aip-document-results` | `replicas`: 2 (1 to 5) | `{ cpu: 250m, memory: 768Mi }` | `1Gi` | `networkPolicy.gateway` |

`autoscaling.minReplicas` (default `2`), `autoscaling.maxReplicas` (default `6`) and `autoscaling.cpuPercent` (default `70`) can be changed. The first two must be 2 or more. Scaling needs the Kubernetes metrics server.

</details>

<details>
<summary><strong>Helm: aip-gateway</strong></summary>

Applies to **Kubernetes**. The same settings in a file are under `aip.gateway`, see [service settings](#service-settings).

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `sites` | Names of the connected MOSIP sites | `[]` | List of short names: small letters, digits, `-` | Yes, may be empty at first | `[north, south]` | Requests and messages for other names are refused |
| `services` | Addresses of the services behind the gateway: `operations`, `knowledge`, `capacity`, `risk`, `document` | `{}` | `https://...` for each name | Conditional: for each capability that you use | `{ operations: https://aip-operations.aip-edge.svc }` | A service that is left out answers "not installed" |
| `requestsPerMinute` | Most requests of one user | `120` | 1 or more | No | `240` | Counted in each pod, so the real limit is higher with several pods |
| `login.people.url` | Keycloak without the realm, to show names instead of account IDs | `""` | `https://...` | No | `https://login.example` | Without it the pages show IDs. Names are kept in memory only, for 10 minutes |
| `login.people.realm` | Realm of the people | `aip` | Name | Conditional: with the address | `aip` | |
| `login.people.clientId` | Account that reads the names | `aip-gateway` | Client ID | Conditional: with the address | `aip-gateway` | Give it only the role `view-users` of `realm-management`. It can read all accounts of the realm |
| `auditExport.existingClaim` | Volume for a daily copy of the audit trail | `""` | Name of a claim with `ReadWriteMany` | No, strongly recommended | `audit-copy` | Use storage that the platform's administrators cannot change. Without it, a database owner could rewrite the trail unseen |
| `autoscaling.minReplicas` | Fewest pods | `2` | 2 or more | No | `3` | |
| `autoscaling.maxReplicas` | Most pods | `6` | 2 or more | No | `10` | Each pod opens up to 20 database connections |
| `autoscaling.cpuPercent` | Processor use at which a pod is added | `70` | Percent | No | `60` | |
| `ingress.enabled` | Opens the API to other systems | `false` | `true`, `false` | No | `true` | The web pages do not need it. They reach the gateway inside the cluster |
| `ingress.className` | Ingress controller | `""` | Name | Conditional: with ingress | `nginx` | |
| `ingress.host` | Host name | `""` | Name | Conditional: with ingress | `api.example` | |
| `ingress.tlsSecret` | Certificate of the ingress | `""` | Secret name | Conditional: with ingress | `api-example-tls` | |
| `ingress.annotations` | Settings of the controller | `{}` | Annotations | Conditional | `{ nginx.ingress.kubernetes.io/backend-protocol: HTTPS }` | The gateway itself uses TLS, so the controller must connect with HTTPS. Limit requests without a login here |
| `networkPolicy.api` | Who may call the API | `[]` | At least one peer | Yes | `[{ podSelector: { matchLabels: { app.kubernetes.io/name: aip-console } } }]` | Normally only the console |
| `networkPolicy.services` | Where the services are | `{ port: 8080, peers: [] }` | Port and peers | Conditional: with `services` | see `ci/example-values.yaml` | |

</details>

<details>
<summary><strong>Helm: aip-console (web pages)</strong></summary>

Applies to **Kubernetes**. It has no database and no broker, so only the values below exist.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `image.repository` | Where the image comes from | `ghcr.io/mosip-ai/aip-console` | Image name | No | | |
| `image.tag` | Version | `""` (version of the chart) | Tag | No | `0.1.0` | |
| `image.digest` | Exact image | `""` | `sha256:` and 64 hex digits | No, recommended | | Wins over the tag |
| `imagePullSecrets` | Accounts for a private registry | `[]` | List | Conditional: private registry | `[{ name: registry }]` | |
| `sites` | Sites offered in the forms | `[]` | Short names | No | `[north, south]` | Only for display. The gateway decides which sites exist |
| `simulatedSites` | Those whose data is invented | `[]` | Names out of `sites` | No | `[training]` | Every page then says that this is no live site |
| `login.issuerUri` | Login system, called by the browser | `""` | `https://...` | Yes | `https://login.example/realms/aip` | Must be reachable from the browsers of your users |
| `login.clientId` | Public client of the pages | `aip-console` | Letters, digits, `.`, `_`, `-` | No | `aip-console` | Needs PKCE with `S256`. It has no secret |
| `gatewayUrl` | Address of the gateway | `https://aip-gateway.aip-edge.svc` | `https://host[:port]` | Yes | `https://aip-gateway.aip-edge.svc` | **Change it** if the namespace is not `aip-edge`. The name must be in the certificate of the gateway |
| `tlsSecret` | Secret with `tls.crt`, `tls.key` and `ca.crt` | `aip-console-tls` | Secret name | Yes | | |
| `replicas` | Number of pods | `2` | 2 or more | No | `3` | |
| `resources.requests` | Reserved | `{ cpu: 100m, memory: 64Mi }` | Quantities | No | | |
| `resources.limits.memory` | Most memory | `256Mi` | Quantity | No | | |
| `ingress.enabled` | Opens the pages to users | `false` | `true`, `false` | Conditional: unless you have another way in | `true` | |
| `ingress.className` | Ingress controller | `""` | Name | Conditional | `nginx` | |
| `ingress.host` | Host name | `""` | Name | Conditional | `ai.example` | Must be a redirect address of the client in the login system |
| `ingress.tlsSecret` | Certificate | `""` | Secret name | Conditional | `ai-example-tls` | |
| `ingress.annotations` | Settings of the controller | `{}` | Annotations | Conditional | With ingress-nginx: `backend-protocol: HTTPS`, `proxy-body-size: 22m`, `proxy-read-timeout: "200"` | Needed for uploads and long answers |
| `networkPolicy.users` | Who may open the pages | `[]` | At least one peer | Yes | `[{ namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: ingress-nginx } } }]` | Normally the ingress controller |
| `networkPolicy.gateway` | Where the gateway is | port `8080`, pods named `aip-gateway` | Port and peers | No | | The port of the pod, not of the service |
| `nodeSelector` | On which nodes it runs | `{}` | Labels | No | | |
| `tolerations` | Node taints that it accepts | `[]` | List | No | | |

</details>

<details>
<summary><strong>Helm: aip-operations (operations assistant)</strong></summary>

Applies to **Kubernetes**.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `model.url` | Language model with the chat interface of OpenAI | `""` | `https://.../v1` | No | `https://models.example/v1` | Without it, reports show what is unusual and its evidence, and name a cause only if the log shows one |
| `model.name` | Name of the model on that server | `""` | Text | Conditional: with the address | `example-model` | Measure a model before you use it |
| `model.approvedUntil` | Last day on which it may be used | `""` | `"YYYY-MM-DD"`, in quotation marks | Conditional: with the address | `"2027-06-30"` | After this day the model is no longer asked |
| `model.timeout` | Longest time for one answer | `90s` | Seconds or minutes | No | `120s` | Small hardware needs more |
| `model.sends.exceptions` | The model gets names of exceptions, their known texts and internal addresses | `true` | `true`, `false` | No | `false` | If another organisation runs the model, ask the owner of the data first. With `false` only the rules explain errors |
| `model.sends.places` | The model gets class, method and line of an error | `true` | `true`, `false` | No | `false` | As above |
| `model.sends.documents` | The model gets passages of approved documents for its suggestions | `false` | `true`, `false` | No | `true` | Needs the consent of the owner of the documents |
| `model.suggestSolutions` | The model suggests possible solutions | `true` | `true`, `false` | No | `false` | They are marked as not verified |
| `knowledge.url` | Knowledge assistant, adds approved passages to reports | `""` | `https://...` | No | `https://aip-knowledge.aip-edge.svc` | |
| `workers` | Investigations at the same time in each pod | `4` | 1 to 50 | No | `8` | Also the most parallel calls to the model |
| `retention.samples` | Measurements and error records | `7d` | Time span | No | `3d` | Longer periods need a legal basis |
| `retention.registrations` | Records about single registrations | `30d` | Time span | No | `14d` | Registration IDs are removed from older investigations |
| `retention.reports` | Reports | `365d` | Time span | No | | |
| `retention.fixes` | What people recorded as a fix | `1095d` | Time span | No | | Some faults return once a year |
| `autoscaling.minReplicas` | Fewest pods | `2` | 2 or more | No | | |
| `autoscaling.maxReplicas` | Most pods | `6` | 2 or more | No | | |
| `autoscaling.cpuPercent` | Processor use at which a pod is added | `70` | Percent | No | | |
| `networkPolicy.gateway` | Pods of the gateway | `[]` | At least one peer | Yes | `[{ podSelector: { matchLabels: { app.kubernetes.io/name: aip-gateway } } }]` | Nobody else may call the service |
| `networkPolicy.model` | Where the model server is | `{ port: 443, peers: [] }` | Port and peers | Conditional: with `model.url` | | The only way out to a model |
| `networkPolicy.knowledge` | Where aip-knowledge is | `{ port: 8080, peers: [] }` | Port and peers | Conditional: with `knowledge.url` | | |

</details>

<details>
<summary><strong>Helm: aip-knowledge (knowledge assistant)</strong></summary>

Applies to **Kubernetes**.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `model.url` | Language model that writes the answers | `""` | `https://.../v1` | No | `https://models.example/v1` | Without it, people get the passages and no written answer. It receives the question and the passages |
| `model.name` | Its name on that server | `""` | Text | Conditional: with the address | `example-model` | |
| `model.approvedUntil` | Last day on which it may be used | `""` | `"YYYY-MM-DD"` | Conditional: with the address | `"2027-06-30"` | After this day it is no longer asked |
| `model.timeout` | Longest time for one answer | `90s` | Seconds or minutes | No | `120s` | |
| `embedding.url` | Model that finds passages by meaning, with the embedding interface of OpenAI | `""` | `https://.../v1` | No | `https://embedding.example/v1` | Without it, only words and codes are searched |
| `embedding.name` | Its name | `""` | Text | Conditional: with the address | `bge-m3` | After a change, all passages are read again in the background |
| `embedding.approvedUntil` | Last day of its approval | `""` | `"YYYY-MM-DD"` | Conditional: with the address | | |
| `rerank.url` | Model that sorts the best passages again, with a `/rerank` address | `""` | `https://.../v1` | No | | |
| `rerank.name` | Its name | `""` | Text | Conditional: with the address | | |
| `rerank.approvedUntil` | Last day of its approval | `""` | `"YYYY-MM-DD"` | Conditional: with the address | | |
| `scanner.host` | ClamAV server for uploaded files | `""` | Host name | No, recommended | `clamav.example` | Without it, files are marked as not scanned. If it is down, uploads are refused |
| `scanner.port` | Its port | `3310` | Port | No | | |
| `search` | Limits of the search, see `aip.knowledge.search` in [service settings](#service-settings) | `{}` | Settings in the form `min-similarity` | No | `{ min-similarity: 0.6 }` | The defaults fit the model `bge-m3`. Measure your own |
| `retention` | How long questions and answers are kept | `365d` | Days | No | `90d` | |
| `autoscaling.minReplicas` | Fewest pods | `2` | 2 or more | No | | |
| `autoscaling.maxReplicas` | Most pods | `6` | 2 or more | No | | |
| `autoscaling.cpuPercent` | Processor use at which a pod is added | `70` | Percent | No | | |
| `networkPolicy.callers` | Pods of the gateway and of aip-operations | `[]` | At least one peer | Yes | see `ci/example-values.yaml` | Nobody else may call the service |
| `networkPolicy.model` | Where the model servers are | `{ port: 443, peers: [] }` | Port and peers | Conditional: with a model | | For all three kinds of models |
| `networkPolicy.scanner` | Where ClamAV is | `{ port: 3310, peers: [] }` | Port and peers | Conditional: with `scanner.host` | | |

</details>

<details>
<summary><strong>Helm: aip-capacity, aip-risk and aip-document-results</strong></summary>

Applies to **Kubernetes**.

**aip-capacity**

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `timeZone` | Decides when a day begins and which weekday it is | `UTC` | Name of a time zone | No, recommended | `Asia/Manila` | A wrong zone blurs the weekly pattern |
| `siteTimeZones` | For sites in another time zone | `{}` | Site and time zone | No | `{ north: Asia/Manila }` | |
| `calculateAt` | When the forecasts are made | `"0 15 1 * * *"` | Second, minute, hour, day, month, weekday | No | `"0 0 3 * * *"` | In the time zone above |
| `full` | Share of a limit from which a resource counts as full | `0.9` | Above 0, up to 1 | No | `0.8` | Lower gives earlier warnings |
| `retention` | How long summaries and forecasts are kept | `400d` | Days, 60 or more | No | `730d` | A forecast looks no further ahead than the history goes back |
| `replicas` | Number of pods | `2` | 1 to 5 | No | `1` | Only one of them calculates |
| `networkPolicy.gateway` | Pods of the gateway | `[]` | At least one peer | Yes | | |

**aip-risk.** The starting values of the fraud rules are not published here, because they would tell people how to stay below them. They are in `aip-risk/docs/rules.md` and in the chart, for everyone with access to the code.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `timeZone` | Decides when a day begins and when it is night | `UTC` | Name of a time zone | No, recommended | `Asia/Manila` | A wrong zone creates wrong findings about night work |
| `siteTimeZones` | For sites in another time zone | `{}` | Site and time zone | No | | |
| `opens` | Work before this time is night work | `"06:00"` | `HH:MM`, before `closes` | No, check it | `"08:00"` | Set your real working hours |
| `closes` | Work from this time on is night work | `"20:00"` | `HH:MM` | No, check it | `"18:00"` | |
| `lookAt` | When the nightly search runs | `"0 45 1 * * *"` | Second, minute, hour, day, month, weekday | No | | In the time zone above |
| `daysAgain` | Past days that are looked at again each night | `3` | 1 to 14 | No | `7` | For registrations made offline that arrive late |
| `newCases` | Most new cases in one night | not published here | 1 or more | No | | Set it to what your analysts can really look at |
| `limits` | Limits of the rules: `perHour`, `operatorCentres`, `deviceCentres`, `nightShare`, `flooding`, `failuresForOneId`, `timesMore`, `leastEvents`, `unusual`, `caseFrom` | `{}` (built-in starting values) | Numbers | No | | Tune them with the verdicts of your analysts. Treat your values as confidential |
| `regions` | Region of each centre, only for the monthly fairness report | `{}` | Site, centre, region | No | `{ north: { "10001": coast } }` | Without it, regions cannot be compared |
| `keep.signals` | Signals, and totals of officers and devices | `30d` | Time span, longer than `daysAgain` | No | `30d` | Personal data of staff. Keep it short |
| `keep.totals` | Totals of centres, machines and partners | `730d` | Time span | No | | |
| `keep.cases` | Cases, after the decision | `365d` | Time span | No | | |
| `replicas` | Number of pods | `2` | 1 to 5 | No | | Only one of them searches |
| `networkPolicy.gateway` | Pods of the gateway | `[]` | At least one peer | Yes | | |

**aip-document-results**

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `dailyLimits.perUser` | Registrations that one person may have checked in 24 hours | `100` | 1 to 1,000 | No | `50` | Keeps anyone from scanning everything |
| `dailyLimits.perSite` | Registrations that may be checked at one site in 24 hours | `500` | 1 to 10,000 | No | `200` | |
| `answerWithin` | A site does not start a check after this time | `12h` | 1 to 23 hours | No | `6h` | |
| `keep.checks` | Checks with registration IDs, reasons and flags | `30d` | 2 to 30 days | No | `14d` | |
| `keep.totals` | Monthly totals of centres, without registrations | `730d` | Days | No | | |
| `replicas` | Number of pods | `2` | 1 to 5 | No | | |
| `networkPolicy.gateway` | Pods of the gateway | `[]` | At least one peer | Yes | | |

</details>

<details>
<summary><strong>Helm: the add-on beside MOSIP (aip-collector and aip-document)</strong></summary>

Applies to **Kubernetes**, in the cluster of MOSIP. In the chart `mosip-addon`, the values of the collector are under `aip-collector`. The checker of documents has a chart and a namespace of its own.

**aip-collector**

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `image.repository` | Where the image comes from | `ghcr.io/mosip-ai/aip-collector` | Image name | No | | |
| `image.tag` | Version | `""` (version of the chart) | Tag | No | | |
| `image.digest` | Exact image | `""` | `sha256:` and 64 hex digits | No, recommended | | |
| `imagePullSecrets` | Accounts for a private registry | `[]` | List | Conditional | | |
| `profile.site` | Content of the [site file](#the-site-file) | `{}` | YAML | Yes | see [the site file](#the-site-file) | Decides what is read at all. Never put a password here |
| `profile.packs` | Country packs by name | `{}` | YAML | No | `{ example: { pack: example } }` | |
| `broker.type` | Broker of the platform | `kafka` | `kafka`, `activemq` | Yes | | The same as on the platform |
| `broker.address` | Its address | `""` | As on the platform | Yes | `broker-1.example:9092` | The only connection that leaves the site |
| `secrets.tls` | Certificate and key stores | `aip-collector-tls` | Secret name | Yes | | One certificate for each site |
| `secrets.app` | Key of the buffer and password of the key stores | `aip-collector-app` | Secret name | Yes | | |
| `secrets.sources` | The secrets that the site file names under `secretRef` | `[]` | List of secret names | Conditional: sources with a login | `[mosip-logs]` | Read-only accounts only |
| `websub.enabled` | Receives events of ID Authentication for the search for fraud | `false` | `true`, `false` | No | | Opens port 8080 for the hub of MOSIP and nobody else |
| `websub.tls` | The collector itself uses TLS for these events | `true` | `true`, `false` | No | | `false` only if the network encrypts by itself. Each event is signed in both cases |
| `websub.hub` | Pods of the hub | `[]` | List of peers | Conditional: if enabled | | |
| `requests` | What the platform may ask this site for | `[connectivity-check, log-search]` | These two names | No | `[connectivity-check]` | Remove `log-search` to forbid searches in the log |
| `rbac.mosipNamespaces` | Namespaces in which the collector may list pods and events | `[]` | List | Conditional: connector `kubernetes` | `[regproc, ida]` | Creates one Role for each. Leave it empty if your administrator creates them |
| `buffer.maxSize` | Messages that wait while the platform cannot be reached | `200MB` | 1 to 999 MB | No | `500MB` | Encrypted. When it is full, the oldest metrics go first |
| `buffer.maxAge` | How long they wait | `24h` | Time span | No | `12h` | |
| `extraConfig` | More Spring settings | `{}` | YAML | No | `{ aip: { collector: { schedule: { log-delay: 2m } } } }` | |
| `replicas` | Number of pods | `2` | 1 to 3 | No | | One reads, the other takes over |
| `resources.requests` | Reserved | `{ cpu: 250m, memory: 768Mi }` | Quantities | No | | |
| `resources.limits.memory` | Most memory | `1Gi` | Quantity | No | | |
| `networkPolicy.monitoring` | Who may read the metrics | `[]` | Peers | No | | |
| `networkPolicy.broker` | Where the broker of the platform is | `{ port: 9092, peers: [] }` | Port and peers | Yes | | |
| `networkPolicy.kubernetes` | Where the API server is | `{ port: 443, peers: [] }` | Port and peers | Yes | `{ port: 6443, peers: [{ ipBlock: { cidr: 192.0.2.40/32 } }] }` | Often only the real address and port work |
| `networkPolicy.sources` | Each source in the site file | `[]` | List of port and peers | Conditional: for each source | `[{ port: 9200, peers: [...] }]` | |
| `networkPolicy.tracing` | Your OpenTelemetry collector | `{ port: 4318, peers: [] }` | Port and peers | No | | |
| `priorityClassName` | Lets MOSIP go first | `""`, in `mosip-addon`: `mosip-ai-addon` | Name | No, recommended | `mosip-ai-addon` | |
| `nodeSelector` | On which nodes it runs | `{}` | Labels | No | | |
| `tolerations` | Node taints that it accepts | `[]` | List | No | | |

**aip-document** (checker of scanned documents, optional)

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `image.repository` | Where the image comes from | `ghcr.io/mosip-ai/aip-document` | Image name | No | | |
| `image.tag` | Version | `""` (version of the chart) | Tag | No | | |
| `image.digest` | Exact image | `""` | `sha256:` and 64 hex digits | No, recommended | | |
| `imagePullSecrets` | Accounts for a private registry | `[]` | List | Conditional | | |
| `profile.site` | Site file with the connector `packetManager` | `{}` | YAML | Yes | see [the site file](#the-site-file) | Name only the documents that may be checked |
| `profile.packs` | Country packs by name | `{}` | YAML | No | | |
| `broker.type` | Broker of the platform | `kafka` | `kafka`, `activemq` | Yes | | |
| `broker.address` | Its address | `""` | As on the platform | Yes | | |
| `secrets.tls` | Certificate and key stores | `aip-document-tls` | Secret name | Yes | | |
| `secrets.app` | Password of the key stores | `aip-document-app` | Secret name | Yes | | |
| `perMinute` | Most documents in a minute | `30` | 1 to 600 | No | `10` | Protects Packet Manager |
| `limits` | Where each flag begins, see `aip.document.limits` in [service settings](#service-settings) | `{}` | Settings in the form `letter-height` | No | `{ angle: 6 }` | Tune them with scans of your own scanners |
| `extraConfig` | More Spring settings | `{}` | YAML | No | | |
| `replicas` | Number of pods | `1` | 1 to 3 | No | | Requests wait in the broker while no pod runs |
| `resources.cpu` | Reserved and most processor time | `"1"` | Quantity | Yes | | |
| `resources.memory` | Reserved and most memory | `1536Mi` | Quantity | Yes | | Documents are only held in memory, so leave room |
| `networkPolicy.monitoring` | Who may read the metrics | `[]` | Peers | No | | |
| `networkPolicy.broker` | Broker of the platform | `{ port: 9092, peers: [] }` | Port and peers | Yes | | |
| `networkPolicy.packetManager` | Packet Manager of MOSIP | `{ port: 80, peers: [] }` | Port and peers | Yes | | The port of the pod |
| `networkPolicy.login` | Login service of MOSIP | `{ port: 80, peers: [] }` | Port and peers | Yes | | The port of the pod |
| `networkPolicy.tracing` | Your OpenTelemetry collector | `{ port: 4318, peers: [] }` | Port and peers | No | | |
| `priorityClassName` | Lets MOSIP go first | `""` | Name | No, recommended | `mosip-ai-addon` | |
| `nodeSelector` | On which nodes it runs | `{}` | Labels | No | | Use nodes without swap space |
| `tolerations` | Node taints that it accepts | `[]` | List | No | | |

</details>

<details>
<summary><strong>Helm: the two combined charts</strong></summary>

Applies to **Kubernetes**. `ai-platform` installs the services of the platform, `mosip-addon` the collector beside MOSIP.

**ai-platform**

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `namespaces` | Namespaces that get limits and a rule that blocks all connections | `[aip-edge]` | List. They must exist | No | | Create them with `namespaces/ai-platform.yaml`, which also forbids pods with extra rights |
| `quota` | Largest total for each namespace | `requests.cpu: "16"`, `requests.memory: 32Gi`, `limits.memory: 48Gi`, `pods: "80"` | Kubernetes quota | No | | Adjust after the first load test |
| `defaults` | For containers that set nothing themselves | requests `{ cpu: 100m, memory: 256Mi }`, limits `{ memory: 512Mi }` | Quantities | No | | |
| `monitoring.dashboards` | Six Grafana dashboards as config maps | `true` | `true`, `false` | No | | |
| `monitoring.alerts` | Thirteen alerts | `false` | `true`, `false` | No, recommended | `true` | Needs the Prometheus Operator. Otherwise load `alerts.yaml` yourself |
| `monitoring.scrape` | Tells Prometheus what to read | `false` | `true`, `false` | No, recommended | `true` | Needs the Prometheus Operator |
| `monitoring.labels` | Labels that your Prometheus looks for | `{}` | Labels | Conditional | `{ release: monitoring }` | |
| `aip-gateway.enabled` | Installs the gateway | `true` | `true`, `false` | No | | Everything else needs it |
| `aip-console.enabled` | Installs the web pages | `true` | `true`, `false` | No | | |
| `aip-operations.enabled` | Installs the operations assistant | `true` | `true`, `false` | No | | |
| `aip-knowledge.enabled` | Installs the knowledge assistant | `true` | `true`, `false` | No | | |
| `aip-capacity.enabled` | Installs capacity prediction | `true` | `true`, `false` | No | | Install it early, it needs weeks of history |
| `aip-risk.enabled` | Installs fraud intelligence | `true` | `true`, `false` | No | `false` | Collects nothing without an approval |
| `aip-document-results.enabled` | Installs the results of document checks | `true` | `true`, `false` | No | `false` | |

**mosip-addon**

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `namespaces` | Namespaces of the add-on | `[mosip-ai-addon]` | At least one | No | `[mosip-ai-addon, mosip-ai-documents]` | Add the second one for document checks |
| `priorityClass.create` | Creates the priority below MOSIP | `true` | `true`, `false` | No | | Needs the right to create a PriorityClass |
| `priorityClass.name` | Its name | `mosip-ai-addon` | Name | No | | |
| `priorityClass.value` | Its value | `-100` | -1 or lower | No | | Kubernetes removes these pods first when a node is short of memory |
| `quota` | Largest total for each namespace | `requests.cpu: "1"`, `requests.memory: 3Gi`, `limits.memory: 4Gi`, `pods: "8"` | Kubernetes quota | No | | Keeps the add-on from taking resources of MOSIP |
| `defaults` | For containers that set nothing themselves | requests `{ cpu: 100m, memory: 256Mi }`, limits `{ memory: 512Mi }` | Quantities | No | | |
| `aip-collector.enabled` | Installs the collector | `true` | `true`, `false` | No | | |
| `aip-collector.priorityClassName` | Uses the priority above | `mosip-ai-addon` | Name | No | | |

</details>

### Secrets

The repositories and charts hold no secret values. Create these secrets with your own tool, for example Vault or cert-manager. They are mounted as files. Restart the pods after a change.

<details>
<summary><strong>Names of all secrets and their keys</strong></summary>

Applies to **Kubernetes**. The Compose installation creates random ones in a Docker volume at the first start.

| Secret | Key | What it is | Mandatory |
| --- | --- | --- | --- |
| `NAME-tls`, one for each service and the add-on | `tls.crt`, `tls.key`, `ca.crt` | Certificate of the service and the authority that it trusts. The common name is the name of the service, for the checker of documents `aip-document-checker` | Yes |
| | `keystore.p12`, `truststore.p12` | The same for the broker. Not needed by `aip-console` | Yes |
| `NAME-app` | `aip.tls.password` | Opens both `.p12` files | Yes |
| | `spring.datasource.username`, `spring.datasource.password` | Account of the running service | Yes, for services with a database |
| `NAME-owner` | `aip.database.owner.username`, `aip.database.owner.password` | Owner of the database, only for the migration job | Yes, for services with a database |
| `aip-gateway-app` | `aip.gateway.people.client-secret` | Reads names from Keycloak | With `login.people.url` |
| `aip-operations-app` | `aip.operations.model.api-key` | Key of the model server | If the server asks for one |
| `aip-knowledge-app` | `aip.knowledge.model.api-key`, `aip.knowledge.embedding.api-key`, `aip.knowledge.rerank.api-key` | Keys of the model servers | If the servers ask for one |
| `aip-collector-app` | `aip.collector.buffer.key` | 32 random bytes in Base64, from `openssl rand -base64 32` | Yes |
| Each `secretRef` of the site file | `token`, or `username` and `password` | Read-only account at the source | If the source asks for a login |
| | `ca.crt` | Certificate authority of the source | If it has its own |
| | `signature` | At least 16 random characters, signs the events of ID Authentication | For the connector `websub` |

</details>

### The site file

This file says what the add-on reads. It is the only file that every site needs. Start with the example under [Connect your MOSIP](#5-connect-your-mosip).

<details>
<summary><strong>Every setting of the site file and the country pack</strong></summary>

Applies to **all**. The add-on checks the file at the start and stops with a list of the errors. A site can remove or lower things, and never loosen a rule of the layer above.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `site` | Name of the site | none | Small letters, digits, `-`, 63 at most | Yes | `north` | The same name as in the gateway |
| `base` | Base profile | none | `mosip-base` | Yes | `mosip-base` | Holds the safe defaults for every MOSIP |
| `countryPack` | Country pack to add | none | Name of a pack, or `none` | No | `example` | |
| `systems` | Parts of MOSIP to watch | none | `registration-processor`, `id-authentication`, `other-services` | Yes | `[registration-processor]` | `other-services` reads the logs of every other service |
| `capabilities.operations` | Data for the operations assistant | off | `on`, `off`, `true`, `false` | No | `on` | |
| `capabilities.knowledge` | Knowledge assistant | off | as above | No | `on` | Reads nothing at the site |
| `capabilities.capacity` | Data for forecasts | off | as above | No | `on` | |
| `capabilities.risk` | Signals for the search for fraud | off | as above | No | `off` | Accounts of staff. Needs an approval on the platform too |
| `capabilities.documentQuality` | Checks of scanned documents | off | as above | No | `off` | Documents of residents. Needs an approval on the platform too |
| `registrationIdDigits` | Exact length of a registration ID | `29` | 20 to 40 | No | `29` | A shorter number could be another ID, so it is refused |
| `identifiers` | More patterns that must never leave the site | UIN, VID and pre-registration ID are built in | Name, `pattern`, `action: remove` | No, recommended | `{ nationalId: { pattern: "[A-Z]{2}[0-9]{8}", action: remove } }` | Add the ID formats of your country |
| `logLevels` | Levels that are read | `[WARN, ERROR]` | One or both of them | No | `[ERROR]` | |
| `limits.logRecordsPerRun` | Log records read at once | `500` | 1 to 500 | No | `200` | Limits can only be lowered |
| `limits.logCatchUpMinutes` | Older records are skipped after an interruption | `60` | 1 to 60 | No | `30` | |
| `limits.searchHours` | How far back a log search may go | `72` | 1 to 72 | No | `24` | |
| `limits.searchRecords` | Most records in an answer | `200` | 1 to 200 | No | `100` | |
| `limits.requestsPerMinute` | Most requests to one MOSIP system | `60` | 1 to 60 | No | `30` | Protects your log and metrics servers |
| `connectors.kubernetes` | Lists pods and events | off if left out | `{}` for the own cluster | No | `{}` | |
| `connectors.kubernetes.url` | API server of another cluster | the cluster it runs in | `http(s)://...` | No | | |
| `connectors.kubernetes.secretRef` | Account for it | none | Secret name | Conditional | | |
| `connectors.prometheus.url` | Metrics | off if left out | `http(s)://...` | Conditional: with the connector | `http://prometheus.monitoring:9090` | |
| `connectors.prometheus.secretRef` | Account for it | none | Secret name | No | | |
| `connectors.elasticsearch.url` | Logs | off if left out | `http(s)://...` | Conditional | `http://elasticsearch.logging:9200` | |
| `connectors.elasticsearch.indices` | Log indices | none | At least one, `*` is allowed | Conditional | `["logstash-*"]` | The account needs `read` on them and `monitor` on the cluster |
| `connectors.elasticsearch.secretRef` | Account for it | none | Secret name | No | `mosip-logs` | |
| `connectors.kafka.bootstrapServers` | Queue positions of MOSIP's Kafka | off if left out | `host:port,...` | Conditional | `kafka.kafka:9092` | No message is read. The account needs `Describe` only |
| `connectors.kafka.securityProtocol` | Kind of connection | `PLAINTEXT` | `PLAINTEXT`, `SSL`, `SASL_PLAINTEXT`, `SASL_SSL` | No | `SASL_SSL` | Use `SASL_SSL` if your Kafka offers it |
| `connectors.kafka.saslMechanism` | Kind of login | `SCRAM-SHA-512` | `PLAIN`, `SCRAM-SHA-256`, `SCRAM-SHA-512` | No | | Only with `SASL_...` |
| `connectors.kafka.secretRef` | Account for it | none | Secret name | Conditional: with `SASL_...` | `mosip-kafka` | |
| `connectors.activemq.url` | Management address of MOSIP's ActiveMQ | off if left out | `http(s)://...` | Conditional | | Shows only the length of the queues to external systems |
| `connectors.activemq.path` | Address of the counts of one queue | none | Holds `{queue}` | Conditional | | Differs between Artemis and Classic |
| `connectors.activemq.waiting` | Attribute with the waiting messages | none | Name | Conditional | `QueueSize` | |
| `connectors.activemq.consumers` | Attribute with the consumers | none | Name | Conditional | `ConsumerCount` | |
| `connectors.activemq.secretRef` | Account for it | none | Secret name | No | | |
| `connectors.reporting.url` | MOSIP Reporting, for the search for fraud | off if left out | `http(s)://...` | Conditional | | Nothing is read while `risk` is off |
| `connectors.reporting.indexPrefix` | Prefix that was given to MOSIP Reporting | none | Name | Conditional | `mosip` | |
| `connectors.reporting.centreDigits` | Digits of the centre at the start of a registration ID | `5` | 1 to 10 | No | | Wrong values mix up centres |
| `connectors.reporting.machineDigits` | Digits of the machine after it | `5` | 1 to 10 | No | | |
| `connectors.reporting.secretRef` | Account for it | none | Secret name | No | | Only two indices need to be readable |
| `connectors.websub.hub` | WebSub hub of MOSIP | off if left out | `http(s)://...` | Conditional | | |
| `connectors.websub.tokenUrl` | Gives a token for a client | none | `http(s)://...` | Conditional | | |
| `connectors.websub.callback` | Address of the collector as the hub reaches it | none | `http(s)://...`, ends with `/websub/ida-fraud` | Conditional | | |
| `connectors.websub.secretRef` | Secret with `username`, `password`, `signature` | none | Secret name | Conditional | | Events without a valid signature are refused |
| `connectors.packetManager.url` | Packet Manager, for document checks | off if left out | `http(s)://...` | Conditional | | |
| `connectors.packetManager.tokenUrl` | Gives a token for a client | none | `http(s)://...` | Conditional | | |
| `connectors.packetManager.centreDigits` | Digits of the centre at the start of a registration ID | `5` | 1 to 10 | No | | |
| `connectors.packetManager.documents` | Documents that may be checked | all that the system file allows | 1 to 50 names | No, recommended | `[proofOfAddress]` | Proofs of a biometric exception cannot be allowed |
| `connectors.packetManager.secretRef` | Account for it | none | Secret name | Conditional | | Give it only the role `DOCUMENT_READ` |
| `systemSettings.<system>.namespaces` | Namespaces of this system | from the system file | List | No | `[regproc]` | |
| `systemSettings.<system>.containers` | Other names of containers | from the system file | Service and container | No | | |
| `systemSettings.<system>.withoutServices` | Services that this site does not have | `[]` | List | No | `[regproc-landingzone]` | |
| `systemSettings.<system>.withoutStages` | Stages that this site does not have | `[]` | List | No | `[printing]` | MOSIP 1.2.0.x: `credential-requestor`. From 1.2.1 on: `printing` |

**The country pack** is optional and holds what a country changed or requires.

| Parameter | Purpose | Mandatory |
| --- | --- | --- |
| `pack` | Name of the pack, used in `countryPack` | Yes |
| `registrationIdDigits`, `identifiers` | As in the site file | No |
| `systems.<system>.services`, `additionalStages`, `externalQueues`, `knownQueues` | Own services, registration stages and queues | No |
| `systems.<system>.errorCodes`, `errors`, `codePackages`, `formats`, `metrics` | Own error codes and their texts, packages in stack traces, log texts that may leave the site, and metrics | No |
| `policy.retentionDays`, `policy.dataLocation`, `policy.approvals` | Rules of the country: longest retention, where data may be, and who has to approve | No |

Each format decides which text may leave the site. Check the source code of the log call before you add one, and use `{removed}` for every part that you are not sure about.

</details>

### Service settings

These are the settings behind the charts. You need them for `extraConfig`, for Compose, and for tuning.

<details>
<summary><strong>Settings that every service has</strong></summary>

Applies to **all**. Default values from the `application.yaml` inside each service.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `spring.datasource.url` | PostgreSQL | none | JDBC address | Yes, with a database | see `database.url` | |
| `spring.datasource.hikari.maximum-pool-size` | Database connections of one pod | `20`, in capacity, risk and document results `10` | Number | No | `10` | All pods together must stay below `max_connections` of PostgreSQL |
| `spring.datasource.hikari.connection-timeout` | Wait for a connection, in milliseconds | `5000` | Number | No | | |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | Login system | none | `https://...` | Yes | | |
| `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` | Its signing keys | none | `https://...` | Yes | | |
| `spring.security.oauth2.resourceserver.jwt.audiences` | Audience that a token must have | `aip-platform` | Text | No | | Keeps out tokens made for other applications |
| `spring.config.import` | Folder with the secrets | `optional:configtree:/run/secrets/aip/` | | No | | One file for each setting |
| `spring.ssl.bundle.pem.platform.*` | Certificate, key and authority | none, set by the charts | Files | Yes | see `compose/config` | |
| `spring.lifecycle.timeout-per-shutdown-phase` | Time to finish running work at a stop | `20s` | Time span | No | | |
| `spring.threads.virtual.enabled` | Virtual threads of Java 21. Not set in the collector and the document checker | `true` | `true`, `false` | No | | |
| `spring.servlet.multipart.max-file-size` | Largest upload, only in aip-knowledge | `20MB` | Size | No | | The gateway passes on 22 MB at most |
| `spring.servlet.multipart.max-request-size` | Largest request with an upload, only in aip-knowledge | `21MB` | Size | No | | |
| `server.port` | Port of the API | `8080`, in the document checker `8081` for health and metrics | Port | No | | |
| `server.ssl.bundle` | Certificate of the service | none, set by the charts: `platform` | Name | Yes | | |
| `server.ssl.client-auth` | Asks callers for a certificate | none, set by the charts: `need`, not in the gateway | `need` | Yes, behind the gateway | | Nobody can go around the gateway with a token |
| `server.shutdown` | Finishes running requests first | `graceful` | `graceful`, `immediate` | No | | |
| `management.server.port` | Port for health and metrics | `8081` | Port | No | | Not for users |
| `management.endpoints.web.exposure.include` | What this port shows | `health, prometheus` | Names of endpoints | No | | Do not add more in production |
| `management.tracing.sampling.probability` | Share of requests with a trace | `1.0` | 0 to 1 | No | `0.1` | |
| `management.otlp.metrics.export.enabled` | Sends metrics with OpenTelemetry | `false` | `true`, `false` | No | | Prometheus reads them instead |
| `logging.structured.format.console` | Form of the log | `ecs` | `ecs`, `logstash`, `gelf` | No | | JSON, ready for a log server |
| `aip.messaging.broker` | Broker of the platform | `kafka` | `kafka`, `activemq` | Yes | | |
| `aip.messaging.site` | Name of the MOSIP site | `platform` | Short name | Conditional: in the add-on | `north` | The add-on sets it from the site file |
| `aip.messaging.service` | Name of the service | its own name | Short name | No | | Do not change it, the broker knows the account by it |
| `aip.messaging.max-message-bytes` | Larger messages are refused | `262144` | Number | No | | |
| `aip.messaging.send-timeout` | Wait for the broker to confirm | `10s` | Time span | No | | |
| `aip.messaging.retry.retries` | More tries after a failure | `3` | Number | No | | Then the message goes to `ai.deadletter` without its content |
| `aip.messaging.retry.initial-delay` | Pause before the first one, then five times longer each time | `1s` | Time span | No | | 1, 5 and 25 seconds |
| `aip.messaging.outbox.poll-interval` | How often waiting messages are sent | `500ms` | Time span | No | | |
| `aip.messaging.outbox.batch-size` | Messages at once | `50` | Number | No | | |
| `aip.messaging.outbox.max-delay` | Longest pause while the broker is down | `30s` | Time span | No | | |
| `aip.messaging.inbox.retention` | How long handled messages are remembered | `8d` | Longer than the broker keeps them | No | | Keeps a repeated message from having an effect twice |
| `aip.messaging.inbox.memory-size` | The same for services without a database | `10000` | Number | No | | |
| `aip.messaging.kafka.bootstrap-servers` | Address of Kafka | `localhost:9092` | `host:port,...` | Conditional: Kafka | | |
| `aip.messaging.kafka.properties` | Passed to the Kafka client | empty, the charts set mutual TLS | Kafka settings | Conditional | | |
| `aip.messaging.activemq.broker-url` | Address of ActiveMQ | `tcp://localhost:61616` | `failover:(ssl://...)` | Conditional: ActiveMQ | | Never use `tcp` in production |
| `aip.messaging.activemq.user` | Account | none | Text | No | | The certificate is enough in the charts |
| `aip.messaging.activemq.password` | Its password | none | Secret | No | | Only as a mounted file |
| `aip.messaging.activemq.trust-store` | Authority of the broker | none | File | Conditional | | |
| `aip.messaging.activemq.trust-store-password` | Its password | none | Secret | Conditional | | |
| `aip.messaging.activemq.key-store` | Certificate of the service | none | File | Conditional | | |
| `aip.messaging.activemq.key-store-password` | Its password | none | Secret | Conditional | | |
| `aip.security.roles-claim` | Where the roles are in a token | `realm_access.roles` | Path | Conditional: other login systems | `roles` | Tested with Keycloak only |
| `aip.security.ssl-bundle` | Authority of the login system | none, set by the charts | Name | No | `platform` | |
| `aip.security.callers` | Certificate names that may call this service | none, set by the charts | List | Yes, behind the gateway | `[aip-gateway]` | |
| `aip.security.services` | Internal addresses that a service may use without a user | none | Service and paths under `/internal/` | No | `{ aip-operations: [/internal/v1/passages] }` | Set by the chart of aip-knowledge |
| `aip.database.app-role` | Account that the migration gives its rights to | none, set by the charts | Name | Yes, with a database | | |

</details>

<details>
<summary><strong>Settings of each service</strong></summary>

Applies to **all**.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| **aip-gateway** | | | | | | |
| `aip.gateway.sites` | Connected sites | none | Short names | Yes | | |
| `aip.gateway.requests-per-minute` | Limit for each user and pod | `120` | 1 or more | No | | |
| `aip.gateway.repeat-state-every` | How often all switches are sent again | `30s` | Time span | No | | After a start a service stays off until it has heard the state |
| `aip.gateway.connectivity-check-valid-for` | Wait for the answer of a site | `5m` | Time span | No | | |
| `aip.gateway.audit-export.directory` | Folder for the copy of the audit trail | none | Folder | No, recommended | `/audit` | |
| `aip.gateway.audit-export.every` | How often it is copied | `24h` | Time span | No | `1h` | |
| `aip.gateway.audit-export.look-every` | How often it checks whether it is time | `10m` | Time span | No | | |
| `aip.gateway.people.url` | Keycloak, to show names | none | `https://...` | No | | |
| `aip.gateway.people.realm` | Realm of the people | `aip` | Name | No | | |
| `aip.gateway.people.client-id` | Account for it | `aip-gateway` | Client ID | No | | |
| `aip.gateway.people.client-secret` | Its secret | none | Secret | Conditional | | Only as a mounted file |
| `aip.gateway.routing.timeout` | Wait until a service begins to answer | `30s`, for `knowledge` `200s` | Time span | No | | |
| `aip.gateway.routing.ssl-bundle` | Certificate for these calls | none, set by the charts | Name | Yes | | |
| `aip.gateway.routing.services.<name>.url` | Address of a service | none | `https://...` | Conditional | | |
| `aip.gateway.routing.services.<name>.max-request` | Largest request | `64KB`, for `knowledge` `22MB` | Size | No | | |
| `aip.gateway.routing.services.<name>.max-parallel` | Requests at the same time in each pod | `200`, for `operations` `400` | Number | No | | Each open live page holds one |
| **aip-operations** | | | | | | |
| `aip.operations.workers` | Investigations at the same time | `4` | 1 or more | No | | |
| `aip.operations.lease` | After this time another instance takes over | `60s` | 3 s or more | No | | |
| `aip.operations.poll-interval` | Pause of a worker without work | `1s` | 10 ms or more | No | | |
| `aip.operations.limits.total` | Longest time for an investigation | `5m` | Time span | No | | |
| `aip.operations.limits.site-answer` | Wait for a log search at the site | `60s` | Time span | No | | |
| `aip.operations.limits.rounds` | How often more evidence is collected | `2` | Number | No | | |
| `aip.operations.limits.explanations` | Tries of the model to explain | `2` | Number | No | | |
| `aip.operations.limits.usual-window` | Time that is looked at if the question names none | `1h` | Time span | No | `10m` in the demo | |
| `aip.operations.rules.now` | What counts as the present | `5m` | Time span | No | `1m` in the demo | |
| `aip.operations.rules.stuck-messages` | Waiting messages from which a stage that finishes nothing is stuck | `5` | 1 or more | No | | |
| `aip.operations.rules.long-queue` | Waiting messages from which a queue is long | `50` | 1 or more | No | | |
| `aip.operations.rules.much-more` | How many times more than usual is much more | `3` | Above 1 | No | | |
| `aip.operations.rules.much-less` | Share of the usual that is much less | `0.2` | Between 0 and 1 | No | | |
| `aip.operations.rules.busy-per-minute` | Fewest messages or requests in a minute for noticing a peak or a stop | `10` | Number | No | | |
| `aip.operations.rules.near-limit` | Share of a limit that is close to it | `0.9` | Above 0 | No | | |
| `aip.operations.rules.near-full` | The same for storage | `0.85` | Above 0 | No | | |
| `aip.operations.rules.many-errors` | Errors that are many | `10` | 1 or more | No | | |
| `aip.operations.rules.http-errors` | Share of failed requests that is high | `0.05` | Above 0 | No | | |
| `aip.operations.rules.slow-seconds` | Answer time that is slow | `1` | Seconds | No | | |
| `aip.operations.retention.samples` | Measurements and errors | `7d` | Time span | No | | |
| `aip.operations.retention.registrations` | Records about single registrations | `30d` | Time span | No | | |
| `aip.operations.retention.reports` | Reports | `365d` | Time span | No | | |
| `aip.operations.retention.fixes` | Recorded fixes | `1095d` | Time span | No | | |
| `aip.operations.live.refresh` | Shortest time between two checks of a site | `5s` | 1 ms or more | No | | |
| `aip.operations.live.silent-after` | Age of a measurement after which a state is unknown | `3m` | Time span | No | | Shows "no data", never "working" |
| `aip.operations.live.stream` | Longest time of one live connection | `5m` | Time span | No | | The page connects again by itself |
| `aip.operations.sharing.exceptions` | See `model.sends.exceptions` | `true` | `true`, `false` | No | | |
| `aip.operations.sharing.places` | See `model.sends.places` | `true` | `true`, `false` | No | | |
| `aip.operations.sharing.documents` | See `model.sends.documents` | `false` | `true`, `false` | No | | |
| `aip.operations.sharing.solutions` | See `model.suggestSolutions` | `true` | `true`, `false` | No | | |
| `aip.operations.knowledge.url` | Knowledge assistant | none | `https://...` | No | | |
| `aip.operations.knowledge.ssl-bundle` | Certificate for the calls | none, set by the chart | Name | Conditional | | |
| `aip.operations.knowledge.timeout` | Wait for its answer | `10s` | Time span | No | | |
| `aip.operations.knowledge.readers` | Roles that read reports. A passage appears only if each of them may read it | `analyst, reviewer` | Roles | No | | |
| `aip.operations.knowledge.passages` | Passages for one finding | `2` | Number | No | | |
| **aip-operations and aip-knowledge: language model** | `X` is `operations` or `knowledge` | | | | | |
| `aip.X.model.url` | Address, ending in `/v1` | none | `http(s)://.../v1` | No | | The chart accepts only `https` |
| `aip.X.model.name` | Name of the model | none | Text | Conditional | | |
| `aip.X.model.api-key` | Key for the server | none | Secret | No | | Only as a mounted file. It never gets into a log |
| `aip.X.model.ssl-bundle` | Authority of the server | none, set by the charts | Name | No | | |
| `aip.X.model.timeout` | Longest time for one answer | `90s` | Time span | No | | A server that cannot be reached is noticed after 5 seconds |
| `aip.X.model.max-tokens` | Longest answer | `1000` | Number | No | | |
| `aip.X.model.reasoning-effort` | For models that think before they answer | none | As the model wants it | No | `none` | |
| `aip.X.model.approved-until` | Last day of the approval | none | Date | Required by the charts | `2027-06-30` | |
| `aip.X.model.extra-body` | More fields for the request | none | Key and value | No | | As this model server needs them |
| **aip-knowledge** | | | | | | |
| `aip.knowledge.own-approval` | People may approve their own uploads | `false` | `true`, `false` | No | | Removes the check by a second person |
| `aip.knowledge.retention` | Questions and answers | `365d` | 1 day or more | No | | |
| `aip.knowledge.search.candidates` | Passages from each kind of search | `30` | Number | No | | |
| `aip.knowledge.search.reranked` | Passages for the reranker | `20` | Number | No | | |
| `aip.knowledge.search.min-similarity` | Least similarity in meaning | `0.55` | 0 to 1 | No | | Lower finds more and lets more unsuitable passages through |
| `aip.knowledge.search.min-words` | Least share of matching words | `0.5` | 0 to 1 | No | | |
| `aip.knowledge.search.min-rerank-score` | Least score of the reranker | `0.1` | 0 to 1 | No | | |
| `aip.knowledge.search.passages-for-answer` | Passages that the model gets | `6` | 1 to 20 | No | | |
| `aip.knowledge.vectors-every` | How often new passages get their vectors | `10s` | Time span | No | | |
| `aip.knowledge.embedding.url` | Embedding model | none | `http(s)://.../v1` | No | | |
| `aip.knowledge.embedding.name` | Its name | none | Text | Conditional | | |
| `aip.knowledge.embedding.api-key` | Its key | none | Secret | No | | |
| `aip.knowledge.embedding.ssl-bundle` | Its authority | none, set by the chart | Name | No | | |
| `aip.knowledge.embedding.timeout` | For passages | `60s` | Time span | No | | |
| `aip.knowledge.embedding.question-timeout` | For a question | `5s` | Time span | No | | After it only words are searched |
| `aip.knowledge.embedding.question-prefix` | Text that the model wants before a question | empty | Text | No | | |
| `aip.knowledge.embedding.passage-prefix` | Text that the model wants before a passage | empty | Text | No | | |
| `aip.knowledge.embedding.batch` | Passages in one request | `8` | Number | No | | |
| `aip.knowledge.embedding.approved-until` | Last day of its approval | none | Date | Required by the chart | | |
| `aip.knowledge.rerank.url` | Reranker | none | `http(s)://.../v1` | No | | |
| `aip.knowledge.rerank.name` | Its name | none | Text | Conditional | | |
| `aip.knowledge.rerank.api-key` | Its key | none | Secret | No | | |
| `aip.knowledge.rerank.ssl-bundle` | Its authority | none, set by the chart | Name | No | | |
| `aip.knowledge.rerank.timeout` | Wait for its answer | `10s` | Time span | No | | |
| `aip.knowledge.rerank.approved-until` | Last day of its approval | none | Date | Required by the chart | | |
| `aip.knowledge.scanner.host` | ClamAV | none | Host | No, recommended | | |
| `aip.knowledge.scanner.port` | Its port | `3310` | Port | No | | |
| `aip.knowledge.scanner.timeout` | Wait for its answer | `60s` | Time span | No | | |
| **aip-capacity** | | | | | | |
| `aip.capacity.time-zone` | See `timeZone` | `UTC` | Time zone | No | | |
| `aip.capacity.site-time-zones` | See `siteTimeZones` | none | Site and time zone | No | | |
| `aip.capacity.calculate-at` | See `calculateAt` | `0 15 1 * * *` | Cron with seconds | No | | |
| `aip.capacity.horizon` | How far ahead a forecast looks at most | `180d` | Days | No | | |
| `aip.capacity.full` | See `full` | `0.9` | Above 0, up to 1 | No | | |
| `aip.capacity.retention` | See `retention` | `400d` | 60 days or more | No | | |
| **aip-risk** | | | | | | |
| `aip.risk.time-zone` | See `timeZone` | `UTC` | Time zone | No | | |
| `aip.risk.site-time-zones` | See `siteTimeZones` | none | Site and time zone | No | | |
| `aip.risk.look-at` | See `lookAt` | `0 45 1 * * *` | Cron with seconds | No | | |
| `aip.risk.opens` | See `opens` | `06:00` | Time | No | | |
| `aip.risk.closes` | See `closes` | `20:00` | Time | No | | |
| `aip.risk.days-again` | See `daysAgain` | `3` | 1 or more | No | | |
| `aip.risk.new-cases` | See `newCases` | not published here | 1 or more | No | | |
| `aip.risk.limits.per-hour` | Registrations of one machine in an hour | not published here | Number | No | | |
| `aip.risk.limits.operator-centres` | Centres of one officer on a day | not published here | Number | No | | |
| `aip.risk.limits.device-centres` | Centres of one device on a day | not published here | Number | No | | |
| `aip.risk.limits.night-share` | Share of work outside working hours | not published here | 0 to 1 | No | | |
| `aip.risk.limits.flooding` | Requests that MOSIP marked as flooding | not published here | Number | No | | |
| `aip.risk.limits.failures-for-one-id` | Failed requests for the same ID in an hour | not published here | Number | No | | |
| `aip.risk.limits.times-more` | How many times more than usual is unusual | not published here | Number | No | | |
| `aip.risk.limits.least-events` | Fewer events on a day say nothing | not published here | Number | No | | |
| `aip.risk.limits.unusual` | Result of the isolation forest from which a combination is unusual | not published here | 0.5 to 1 | No | | |
| `aip.risk.limits.case-from` | Score from which a case is opened | not published here | 0 to 100 | No | | |
| `aip.risk.regions` | See `regions` | none | Site, centre, region | No | | |
| `aip.risk.keep-signals` | See `keep.signals` | `30d` | Longer than `days-again` | No | | |
| `aip.risk.keep-totals` | See `keep.totals` | `730d` | Time span | No | | |
| `aip.risk.keep-cases` | See `keep.cases` | `365d` | Time span | No | | |
| **aip-document-results** | | | | | | |
| `aip.document-results.per-user` | See `dailyLimits.perUser` | `100` | Number | No | | |
| `aip.document-results.per-site` | See `dailyLimits.perSite` | `500` | Number | No | | |
| `aip.document-results.answer-within` | See `answerWithin` | `12h` | Less than the broker keeps requests | No | | |
| `aip.document-results.keep-checks` | See `keep.checks` | `30d` | At least one day more than `answer-within` | No | | |
| `aip.document-results.keep-totals` | See `keep.totals` | `730d` | Time span | No | | |
| **aip-document (checker)** | | | | | | |
| `aip.document.site-file` | Site file | `/app/profile/site.yaml` | File | No | | |
| `aip.document.packs` | Folder with country packs | `/app/profile/packs` | Folder | No | | |
| `aip.document.secrets` | Folder with the accounts of the site | `/run/secrets/mosip` | Folder | No | | |
| `aip.document.per-minute` | Most documents in a minute | `30` | Number | No | | |
| `aip.document.pause` | Before a document is read a second time | `5s` | Time span | No | | |
| `aip.document.limits.blur` | Blurred above this width, as a share of a letter | `0.07` | Number | No | | |
| `aip.document.limits.paper` | Too dark below this brightness | `110` | 0 to 255 | No | | |
| `aip.document.limits.contrast` | Low contrast below this difference | `45` | 0 to 255 | No | | |
| `aip.document.limits.letter-height` | Low resolution below this height of a letter | `9` | Pixels | No | | |
| `aip.document.limits.longest-side` | The same for a page without letters | `800` | Pixels | No | | |
| `aip.document.limits.touching` | Cropped above so many places at one edge | `4` | Number | No | | |
| `aip.document.limits.angle` | Crooked above this angle | `4` | Degrees | No | | |
| `aip.document.limits.rotated` | Rotated above this share of letters | `0.6` | 0 to 1 | No | | |
| `aip.document.limits.blank` | Blank below this difference | `14` | 0 to 255 | No | | |
| `aip.document.limits.letters` | No text below so many letters | `25` | Number | No | | |
| **aip-collector** | | | | | | |
| `aip.collector.site-file` | Site file | `/app/profile/site.yaml` | File | No | | |
| `aip.collector.packs` | Folder with country packs | `/app/profile/packs` | Folder | No | | |
| `aip.collector.secrets` | Folder with the accounts of the site | `/run/secrets/mosip` | Folder | No | | |
| `aip.collector.requests` | What the platform may ask for | `connectivity-check, log-search` | These two | No | | |
| `aip.collector.websub` | Receives events of ID Authentication | `false` | `true`, `false` | No | | |
| `aip.collector.buffer.folder` | Folder of the buffer | `/app/buffer` | Folder | No | | |
| `aip.collector.buffer.key` | Its key | none | Secret: 32 bytes in Base64 | Yes | | Only as a mounted file |
| `aip.collector.buffer.max-size` | See `buffer.maxSize` | `200MB` | Size | No | | |
| `aip.collector.buffer.max-age` | See `buffer.maxAge` | `24h` | Time span | No | | |
| `aip.collector.lease.namespace` | Namespace of the lease that chooses the reading pod | none, set by the chart | Name | Conditional: two or more pods | | Without it, each instance reads |
| `aip.collector.lease.name` | Name of the lease | `aip-collector` | Name | No | | |
| `aip.collector.lease.identity` | Name of this pod | none, set by the chart | Text | Conditional | | |
| `aip.collector.schedule.queues` | How often queue positions are read | `60s` | Time span | No | | Shorter shows faults earlier and asks MOSIP's tools more often |
| `aip.collector.schedule.metrics` | Metrics | `60s` | Time span | No | | |
| `aip.collector.schedule.workloads` | Pods and events | `60s` | Time span | No | | |
| `aip.collector.schedule.logs` | Logs | `30s` | Time span | No | | |
| `aip.collector.schedule.log-delay` | Time that a record may need to reach the log server | `30s` | Up to `10m` | No, check it | `2m` | Records that arrive later are missed |
| `aip.collector.schedule.signals` | Signals for the search for fraud | `60s` | Time span | No | | |
| `aip.collector.schedule.signal-delay` | Time that MOSIP Reporting may need | `10m` | Time span | No | | |
| `aip.collector.schedule.profile-check` | Comparison of the profile with the site | `24h` | Time span | No | | Also at each start |
| `aip.collector.schedule.site-description` | Names of stages and services for the platform | `1h` | Time span | No | | Also at each start |

</details>

<details>
<summary><strong>Environment variables of the web pages, Compose and the demo</strong></summary>

**aip-console**, applies to **all**. The Helm chart sets them.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `AIP_LOGIN_ISSUER` | Login system | none | `https://...` | Yes | `https://login.example/realms/aip` | |
| `AIP_LOGIN_ORIGIN` | The same without the path, for the Content Security Policy | none | `https://host[:port]` | Yes | `https://login.example` | The browser may call only this and the console |
| `AIP_LOGIN_CLIENT` | Client of the pages | `aip-console` | Client ID | No | | |
| `AIP_GATEWAY_URL` | Gateway | none | `https://host[:port]` | Yes | `https://gateway:8080` | |
| `AIP_SITES` | Sites in the forms | `[]` | JSON list | No | `["north"]` | |
| `AIP_SIMULATED_SITES` | Sites with invented data | `[]` | JSON list | No | `["north"]` | |

**Compose**, applies to **development and demo**. Put them in `.env` or in front of the command.

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `AIP_BROKER` | Broker for the collector and the document checker | none | `kafka`, `activemq` | Conditional: with these two files | `kafka` | Must fit the other Compose file |
| `AIP_PROFILE` | Folder with `site.yaml` | `./profile` | Absolute path | No | `/opt/profile` | |
| `AIP_GATEWAY_PORT` | Port of the API on this computer | `8080` | Port | No | `18080` | Open only to this computer |
| `AIP_MODEL_URL` | Language model of both assistants | empty | `http(s)://.../v1` | No | `http://host.docker.internal:11434/v1` | |
| `AIP_MODEL_NAME` | Its name | empty | Text | Conditional: with the address | `qwen2.5:3b` | |
| `AIP_EMBEDDING_URL` | Embedding model | empty | `http(s)://.../v1` | No | | |
| `AIP_EMBEDDING_NAME` | Its name | empty | Text | Conditional | `bge-m3` | |
| `AIP_MODEL_GETS_EXCEPTIONS` | See `model.sends.exceptions` | `true` | `true`, `false` | No | | |
| `AIP_MODEL_GETS_PLACES` | See `model.sends.places` | `true` | `true`, `false` | No | | |
| `AIP_MODEL_GETS_DOCUMENTS` | See `model.sends.documents` | `false` | `true`, `false` | No | | |
| `AIP_MODEL_SUGGESTS_SOLUTIONS` | See `model.suggestSolutions` | `true` | `true`, `false` | No | | |
| `AIP_GATEWAY_IMAGE` | Image of the gateway | `aip-gateway:dev` | Image name | No | `ghcr.io/mosip-ai/aip-gateway:main` | The demo uses the published images |
| `AIP_CONSOLE_IMAGE` | Image of the web pages | `aip-console:dev` | Image name | No | | |
| `AIP_OPERATIONS_IMAGE` | Image of the operations assistant | `aip-operations:dev` | Image name | No | | |
| `AIP_KNOWLEDGE_IMAGE` | Image of the knowledge assistant | `aip-knowledge:dev` | Image name | No | | |
| `AIP_CAPACITY_IMAGE` | Image of capacity prediction | `aip-capacity:dev` | Image name | No | | |
| `AIP_RISK_IMAGE` | Image of fraud intelligence | `aip-risk:dev` | Image name | No | | |
| `AIP_DOCUMENT_RESULTS_IMAGE` | Image of the document results | `aip-document-results:dev` | Image name | No | | |
| `AIP_DOCUMENT_IMAGE` | Image of the document checker | `aip-document:dev` | Image name | No | | |
| `AIP_COLLECTOR_IMAGE` | Image of the collector | `aip-collector:dev` | Image name | No | | |
| `REPLICATION_FACTOR` | Copies of each Kafka channel, for `compose/kafka/setup.sh` | `1` | Number | No | `3` | Use 3 in production |
| `PARTITIONS` | Partitions of each Kafka channel | `3` | Number | No | | |

**Only in the demo**

| Parameter | Purpose and description | Default | Accepted values | Mandatory | Example | Impact and security |
| --- | --- | --- | --- | --- | --- | --- |
| `DEMO_DATA` | What the demo shows after a start | `logs` | `logs`, `invented` | No | `invented` | `logs` shows only masked log files from `demo/logs` |
| `AIP_MODEL_KEY` | Key of the model server | `none` | Secret | Conditional: if the server asks for one | | Stays in `.env`, which Git ignores |
| `COMPOSE_FILE` | The Compose files that belong to the demo | set in `.env.example` | List of files | Yes | | Nothing to change. It adds the file for an installed PostgreSQL if its password is set |
| `COMPOSE_PATH_SEPARATOR` | Separator in that list | `,` | Character | Yes | | Do not change it |
| `AIP_POSTGRES_USER` | Account of an installed PostgreSQL | `postgres` | Superuser | Conditional: own PostgreSQL | | Used only to create the databases |
| `AIP_POSTGRES_PASSWORD` | Its password. If it is set, the demo uses this PostgreSQL and not the container | none | Secret, in single quotes | Conditional: own PostgreSQL | | `demo-setup` says which one is used |
| `AIP_POSTGRES_PORT` | Its port | `5432` | Port | No | | |
| `AIP_POSTGRES_RESET` | Deletes the databases of an earlier demo. `start-fresh` sets it for you, so it is not in `.env.example` | `no` | `yes`, `no` | No | | `yes` deletes the 7 databases that the demo creates, and their accounts |

</details>

<details>
<summary><strong>Feature switches</strong></summary>

Applies to **all**. They are not in a file. People change them on the page **Features** or with the API, and each change is in the audit trail. A service hears of it within about 30 seconds. **All of them start switched off.**

| Switch | What it allows | Needs an approval with an end date |
| --- | --- | --- |
| `collection` | The add-on reads data at the sites | No |
| `models` | Calls to language and embedding models | No |
| `operations` | Investigations | No |
| `knowledge` | Questions and documents | No |
| `capacity` | Forecasts | No |
| `risk` | Search for fraud, and the signals that it needs | **Yes**, by the data protection officer |
| `document` | Checks of scanned documents | **Yes**, by the data protection officer |

</details>

<details>
<summary><strong>Build and test options</strong></summary>

Applies to **development**.

| Option | Where | Default | What it does |
| --- | --- | --- | --- |
| `-DskipSystemTests=false` | `aip-system-tests` | The tests are skipped | Starts the whole platform. **Deletes** an installation of the same Compose project |
| `-Dtest=KafkaPlatformTest` | `aip-system-tests` | Both brokers | Only Kafka |
| `-Daip.restarts` | `ResilienceTest` | `100` | Number of forced restarts |
| `-Daip.seconds` | `ResilienceTest` | `60` | Length of the load test |
| `-Daip.broker` | `ResilienceTest` | `kafka` | Or `activemq` |
| `-Daip.benchmark.url`, `-Daip.benchmark.model` | Benchmarks of `aip-operations` | none | Model that is measured |
| `-Daip.benchmark.only` | The same | All cases | Name of one case |
| `-Daip.benchmark.repeat` | `LogBenchmark` | `1` | How often each question is asked |
| `-Daip.benchmark.sharing` | The same | `true` | `false` switches the names of exceptions and places off |
| `-Daip.benchmark.timeout` | The same | `5m` | Longest time for an answer |

</details>

## Make it yours

| You want to | You change | Code needed |
| --- | --- | --- |
| Support your country's own stages, error codes or ID formats | A [country pack](#the-site-file) | No |
| Follow a new MOSIP version | The profile files in `aip-mosip-profiles` | No |
| Use another model | Its address and name. Measure it first | No |
| Use ActiveMQ instead of Kafka | `broker.type` and `broker.address` | No |
| Leave a capability out | `<service>.enabled: false`, or its switch | No |
| Call it from your own tools | The [API](#use-it-from-your-own-tools) and the contracts in `aip-contracts` | In your tool |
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
