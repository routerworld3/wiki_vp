# re:Invent 2026: Identity, AI and Security Launches — Executive Brief

As of 2026-12-05 · Written for executives and readers new to AWS · The technical version is `reinvent_2026_identity_ai_security_detailed.md`

## The story in one minute

AI agents now do real work in the cloud: they read data, call systems and make changes, often faster than any person could review. The cloud's security model was built for people, and agents strain three of its basic questions:

1. **Who is acting?** Agents often borrow a person's login or a shared account, so no one can tell who did what.
2. **Is it allowed?** Rules written into an AI's instructions can be ignored or tricked, and approving every step by hand doesn't scale.
3. **Can we prove what happened?** Audit logs and compliance evidence were built for slower, human-paced change.

The launches in this brief each answer one of those questions.

```mermaid
flowchart LR
    A["AI agents now act<br/>in the cloud<br/>at machine speed"] --> Q1 & Q2 & Q3
    Q1["Who is acting?"] --> S1["IDENTITY<br/>Trusted identity propagation<br/>IAM for agents<br/>Credential Broker<br/>API JWT authorizer<br/>STS cross-partition"]
    Q2["Is it allowed?"] --> S2["AI GUARDRAILS<br/>Greenlight<br/>Bedrock Gateway"]
    Q3["Can we prove it?"] --> S3["SECURITY AND AUDIT<br/>CloudTrail onBehalfOf<br/>Assurance<br/>Continuum"]
    classDef start fill:#fff8e1,stroke:#f9a825,color:#111
    classDef q fill:#fdecea,stroke:#c62828,color:#111
    classDef s fill:#e8f5e9,stroke:#2e7d32,color:#111
    class A start
    class Q1,Q2,Q3 q
    class S1,S2,S3 s
```

## AWS in plain English

| Term | What it means | Everyday comparison |
| --- | --- | --- |
| **AWS account** | A walled-off workspace for one team or system | A building |
| **IAM** (Identity and Access Management) | AWS's built-in security office that decides who can do what | The security desk that issues badges |
| **IAM user and access key** | A permanent username and password for software | A metal key that works forever, for anyone who copies it |
| **IAM role** | A set of permissions someone takes on for a short time | A visitor badge that expires |
| **Temporary credentials** | Short-lived keys issued when someone takes on a role | A badge that stops working after an hour |
| **Identity provider (IdP)** | Your organization's login system (Okta, Microsoft Entra ID, CAC/PIV) that AWS is set up to trust | Your employee ID, accepted at a partner's building |
| **Partition** | Fully separate AWS worlds, such as commercial AWS and AWS GovCloud (US) for government work. They share no logins. | Two campuses with no connecting door |
| **STS** (Security Token Service) | The AWS service that issues temporary credentials | The badge printer |
| **CloudTrail** | AWS's record of every action taken in an account | Security cameras plus a visitor logbook |
| **API and API Gateway** | An API is the doorway one program uses to talk to another; API Gateway is AWS's managed front desk for it | A reception desk that checks tickets |
| **Token (JWT)** | A signed, tamper-evident ticket that proves who you are | A concert wristband |
| **AI agent** | Software that plans and takes actions by itself | A capable contractor working unsupervised |
| **Amazon Bedrock** | AWS's service for using AI models from many companies | The AI utility company |
| **Preview vs. GA** | Preview is a test version that may change; GA (generally available) is ready for production | Beta vs. released |
| **ATO / RMF** | Government approval to operate a system, backed by evidence that its security controls work | A building inspection certificate |

## Scorecard

| Launch | Area | What it fixes, in one line | Status | In GovCloud? |
| --- | --- | --- | --- | --- |
| Trusted identity propagation (TIP) | Identity | Shows the real person behind a shared role | Available | **Yes** |
| IAM for agents | Identity | Gives every AI agent its own identity | Preview | Not announced |
| IAM Credential Broker | Identity | One safe way to reach outside systems, with no scattered passwords | Preview (free) | No |
| API Gateway JWT authorizer | Identity | The front desk checks your company login itself, no custom code | GA | Not stated |
| STS cross-partition federation | Identity | GovCloud and commercial AWS connect without permanent keys | GA | **Yes** |
| AWS Greenlight | AI | Rules an agent cannot talk its way around | Preview | Not announced |
| Amazon Bedrock Gateway | AI | One front door and a budget for AI model use | Gated preview | Not announced |
| CloudTrail onBehalfOf + agent identity | Security | Audit logs name the actual person or agent | Comes with TIP / IAM for agents | TIP part: **Yes** |
| AWS Assurance | Security | Audit-ready every day, not once a year | GA (60-day trial) | Not announced |
| AWS Continuum | Security | An always-on security team made of AI agents | Pentesting GA; the rest preview | Not listed |

---

## Identity: who is acting?

### 1. Trusted identity propagation (TIP): see the person behind the shared badge

**In plain English:** many people often sign in to the same AWS role. Until now, AWS mostly saw the role, not the person. TIP carries the person's identity along with the role.

```mermaid
flowchart TB
    subgraph T["TODAY: the problem"]
        direction LR
        t1["Alice"] --> t4["Shared AdminRole"]
        t2["Bob"] --> t4
        t3["Carol"] --> t4
        t4 --> t5["Audit log says:<br/>AdminRole did it"]
    end
    subgraph N["WITH TIP: the fix"]
        direction LR
        n1["Alice"] --> n2["Shared AdminRole<br/>+ Alice's identity attached"]
        n2 --> n3["Audit log says:<br/>Alice, via AdminRole"]
        n2 --> n4["Permissions can say:<br/>only Alice may delete"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4,t5 bad
    class n1,n2,n3,n4 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Shared roles hide who acted. The choices were one role per person (unmanageable) or weak accountability.
- **Fix:** The person's identity, or a system's certificate identity, travels with the session into permissions and audit logs.
- **Why it matters:** Accountability without role sprawl. It's available now, including in GovCloud.

### 2. IAM for agents: every agent gets its own badge

**In plain English:** today an AI agent usually works under a person's login or a shared account. Now each agent gets its own verifiable identity, in an industry-standard format called SPIFFE.

```mermaid
flowchart TB
    subgraph T["TODAY: agents borrow someone else's badge"]
        direction LR
        t1["Agent A"] --> t4["Borrowed human login<br/>or one shared role"]
        t2["Agent B"] --> t4
        t3["Agent C"] --> t4
        t4 --> t5["Log says:<br/>shared role did it"]
        t4 --> t6["Can't switch off<br/>just one agent"]
    end
    subgraph N["WITH IAM FOR AGENTS: every agent has its own badge"]
        direction LR
        n1["Agent A"] --> n2["Agent A's own ID<br/>on its role"] --> n3["Log says:<br/>Agent A did it"]
        n4["Agent B"] --> n5["Agent B's own ID<br/>on its role"] --> n6["Revoke Agent B only"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4,t5,t6 bad
    class n1,n2,n3,n4,n5,n6 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** No one can tell which agent did what, and one misbehaving agent can't be shut off without stopping the others.
- **Fix:** Each agent, even a short-lived one, gets a unique identity. The role still decides what it may do; the identity records which agent did it.
- **Why it matters:** This is the "non-person entity" identity that Zero Trust programs require. It's a preview, not yet in GovCloud.

### 3. IAM Credential Broker: one trusted key desk for outside systems

**In plain English:** apps and agents often need to reach services outside AWS, such as Salesforce, Snowflake or GitHub. Today each one stores its own password or key. The broker fetches a fresh, short-lived pass for them instead.

```mermaid
flowchart TB
    subgraph T["TODAY: every app keeps its own keys"]
        direction LR
        t1["App 1<br/>stores a Salesforce secret"] --> t4["Salesforce"]
        t2["App 2<br/>stores a Snowflake key"] --> t5["Snowflake"]
        t3["Agent<br/>stores a GitHub token"] --> t6["GitHub"]
        t1 -.- t7["Secrets scattered everywhere<br/>login code rebuilt in every app"]
        t2 -.- t7
        t3 -.- t7
    end
    subgraph N["WITH CREDENTIAL BROKER: one key desk"]
        direction LR
        n1["Apps and agents<br/>show their AWS identity"] -->|"ask for a pass"| n2["IAM Credential Broker<br/>checks who is asking<br/>and for which user"]
        n2 -->|"gets and refreshes"| n3["Your identity provider<br/>or the outside service<br/>issues the pass"]
        n1 -->|"use the pass"| n4["Salesforce · Snowflake<br/>GitHub · Azure · GCP"]
        n2 -.- n5["Secrets kept in one vault<br/>in your account"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4,t5,t6,t7 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Passwords and keys for outside services end up copied into many apps, and every team writes its own login code.
- **Fix:** Apps and agents ask the broker. It checks their AWS identity, gets the pass from your login system or the outside service, and keeps it refreshed.
- **Why it matters:** Fewer secrets to leak and less code to secure. It's a free preview in commercial AWS, not yet in GovCloud.

### 4. API Gateway JWT authorizer: the front desk reads your company badge

**In plain English:** when an app calls one of your APIs, the API must check its login ticket. API Gateway's REST APIs could only check Amazon's own login tickets (Cognito). Now they can check tickets from any standard login provider.

```mermaid
flowchart TB
    subgraph T["TODAY: custom code checks the ticket"]
        direction LR
        t1["User signs in with<br/>Okta or Entra ID"] --> t2["API Gateway"] --> t3["Custom Lambda code<br/>checks the ticket"] --> t4["Your application"]
        t3 -.- t5["Code to maintain,<br/>extra delay and cost"]
    end
    subgraph N["WITH NATIVE JWT AUTHORIZER: the front desk checks it"]
        direction LR
        n1["User signs in with<br/>Okta or Entra ID"] --> n2["API Gateway checks the ticket itself:<br/>signature · issuer · audience · expiry"] --> n3["Your application"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4,t5 bad
    class n1,n2,n3 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Teams wrote and maintained their own ticket-checking code, which is slower, costs more and is easy to get subtly wrong.
- **Fix:** API Gateway validates the ticket itself.
- **Why it matters:** Less custom security code. It's GA; GovCloud availability isn't stated yet.

### 5. STS cross-partition federation: a door between GovCloud and commercial AWS, without copying keys

**In plain English:** commercial AWS and GovCloud are deliberately separate. When a system in one had to reach the other, teams stored a permanent key. Now the system gets a short-lived, signed ticket and exchanges it for a temporary pass on the other side.

```mermaid
flowchart TB
    subgraph T["TODAY: a permanent key crosses the wall"]
        direction LR
        t1["App in GovCloud"] --> t2["Permanent key<br/>stored in a vault"] --> t3["Commercial AWS"]
        t2 -.- t4["Can leak, must be rotated,<br/>recurring audit finding"]
    end
    subgraph N["WITH CROSS-PARTITION FEDERATION: a short-lived ticket"]
        direction LR
        n1["App in GovCloud"] -->|"Step 1: ask"| n2["GovCloud STS<br/>signs a short-lived ticket"]
        n1 -->|"Step 2: show ticket"| n3["Commercial STS<br/>issues a temporary pass"]
        n1 -->|"Step 3: use pass"| n4["Commercial AWS"]
        n3 -.- n5["Nothing permanent stored<br/>logged on both sides"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Permanent keys that cross between GovCloud and commercial AWS are a standing risk and a repeat audit finding.
- **Fix:** Short-lived signed tickets, exchanged for temporary passes, with both sides logging the exchange.
- **Why it matters:** It removes one of the most common reasons to keep permanent keys. It's GA and works with GovCloud today. The data flow itself still needs approval in your security documentation.

---

## AI: is it allowed?

### 6. AWS Greenlight: rules an agent can't talk its way around

**In plain English:** to trust an agent with important work, you need rules it will always follow. Greenlight turns your written procedures and regulations into precise rules, uses mathematics to prove they have no gaps, and enforces them outside the agent, where the agent can't change them.

```mermaid
flowchart TB
    subgraph T["TODAY: two bad options"]
        direction LR
        t1["Agent wants to act"] --> t2{"Who checks?"}
        t2 -->|"A person, every step"| t3["Slow, doesn't scale"]
        t2 -->|"Rules in the AI's instructions"| t4["Agent can ignore them<br/>or be tricked"]
    end
    subgraph N["WITH GREENLIGHT: proven rules, enforced outside the agent"]
        direction LR
        n1["Your rules:<br/>procedures, regulations,<br/>runbooks"] --> n2["Greenlight drafts the policy<br/>and proves it has no gaps"] --> n3["People approve it"] --> n5["Checkpoint outside the agent<br/>checks every action"]
        n4["Agent"] --> n5
        n5 -->|"follows the rules"| n6["Action runs"]
        n5 -->|"breaks a rule"| n7["Action blocked"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4 bad
    class n1,n2,n3,n4,n5,n6,n7 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Approving every step by hand is too slow, and rules inside the AI's instructions are only suggestions. Small error rates also add up over long tasks.
- **Fix:** Rules are checked mathematically before they go live, then enforced on every action. Anything not allowed is blocked by default.
- **Why it matters:** Organizations can hand agents more complex work without a person in every loop. It's a preview, not yet in GovCloud.

### 7. Amazon Bedrock Gateway: one front door and a budget for AI use

**In plain English:** teams use many AI models, and spending can grow quickly with no one watching. Bedrock Gateway puts every AI request through one checkpoint that knows who is asking, which models they may use, and how much of their budget is left.

```mermaid
flowchart TB
    subgraph T["TODAY: everyone goes direct"]
        direction LR
        t1["Team A"] --> t4["Model X"]
        t2["Team B"] --> t5["Model Y"]
        t3["Agent"] --> t6["External model"]
        t4 -.- t7["No single view of who uses what<br/>no spending cap, surprise bills"]
        t5 -.- t7
        t6 -.- t7
    end
    subgraph N["WITH BEDROCK GATEWAY: one checkpoint"]
        direction LR
        n1["People, apps, agents"] --> n2["Bedrock Gateway<br/>Who is asking?<br/>Is this model allowed?<br/>Budget left?"]
        n2 -->|"within budget"| n3["Smart routing<br/>picks a right-sized model"] --> n4["Bedrock and supported<br/>external models"]
        n2 -->|"budget used up"| n5["Request stopped"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4,t5,t6,t7 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** No one can see or cap who spends what on AI, and every team tends to use the most expensive model for every task.
- **Fix:** Hard dollar limits per person, group or role, enforced before a request reaches a model. Smart routing sends easy tasks to cheaper models; AWS's early results show 40–50% lower cost than always using the largest model.
- **Why it matters:** Control and predictability for AI spending. It's a gated preview, not announced for GovCloud.

---

## Security: can we prove what happened?

### 8. "Who did it?" CloudTrail onBehalfOf, agent identity and TIP together

**In plain English:** when something goes wrong, the first question is who did it. With TIP and IAM for agents, AWS's audit log now records the actual person or agent behind an action, not just the shared role.

```mermaid
flowchart TB
    subgraph T["TODAY: the log names a role"]
        direction LR
        t1["Someone deletes data"] --> t2["CloudTrail record:<br/>AdminRole did it"] --> t3["Investigators interview people,<br/>compare schedules, guess"]
    end
    subgraph N["WITH onBehalfOf AND AGENT IDENTITY: the log names the actor"]
        direction LR
        n1["Alice, via company login"] --> n3["Action in AWS"]
        n2["Agent A, with its own ID"] --> n3
        n3 --> n4["CloudTrail record:<br/>role + on behalf of Alice<br/>or agent identity: Agent A"]
        n4 --> n5["Answer in seconds<br/>the same identity can drive permissions"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Investigations stall because logs name a shared role, not a person or agent.
- **Fix:** CloudTrail adds an "on behalf of" record with the real identity (TIP), and records each agent's own identity (IAM for agents).
- **Why it matters:** Faster investigations and real accountability. The TIP part works in GovCloud now; agent identity is in preview.

### 9. AWS Assurance: audit-ready every day, not once a year

**In plain English:** proving compliance usually means a scramble of screenshots and spreadsheets before each audit. Assurance collects that evidence continuously and maps it to compliance frameworks automatically.

```mermaid
flowchart TB
    subgraph T["TODAY: the pre-audit scramble"]
        direction LR
        t1["Audit is coming"] --> t2["Staff collect screenshots,<br/>config exports, spreadsheets"] --> t3["Evidence is stale<br/>by review time"]
        t4["Agents change systems daily"] -.-> t3
    end
    subgraph N["WITH ASSURANCE: always-on evidence"]
        direction LR
        n1["All AWS accounts<br/>and Regions"] --> n2["Assurance finds resources<br/>and collects evidence continuously"] --> n3["Maps it to 15+ frameworks<br/>including NIST 800-53"] --> n4["Drift flagged<br/>in near real time"] --> n5["Compliance team and auditors<br/>see current evidence"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Manual evidence collection is slow and expensive, and it's out of date as soon as it's done, especially with agents changing systems daily.
- **Fix:** Continuous discovery and evidence collection across all accounts, mapped to more than 15 frameworks, with drift flagged as it happens.
- **Why it matters:** It moves compliance toward continuous authorization. It's GA with a 60-day free trial, not announced for GovCloud.

### 10. AWS Continuum: an always-on security team made of AI agents

**In plain English:** Continuum is a family of AI security agents. They test your applications like an attacker would, keep malicious open-source code out, find AI agents nobody registered, and respond to live attacks.

```mermaid
flowchart TB
    subgraph T["TODAY: gaps between point-in-time checks"]
        direction LR
        t1["Penetration test<br/>once a year"] ~~~ t2["Malicious open-source packages<br/>slip into builds"] ~~~ t3["Unknown shadow<br/>AI agents"] ~~~ t4["Live attacks wait<br/>for human triage"]
    end
    subgraph N["WITH CONTINUUM: continuous, AI-driven security"]
        direction LR
        n0["AWS Continuum<br/>AI security agents"] --> n1["Penetration testing<br/>on demand (GA)"]
        n0 --> n2["Code vulnerabilities<br/>(GA)"]
        n0 --> n3["Software supply chain:<br/>blocks bad packages<br/>and MCP servers (preview)"]
        n0 --> n4["Agents: finds<br/>shadow agents<br/>(gated preview)"]
        n0 --> n5["Threats: investigates<br/>and responds<br/>(gated preview)"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4 bad
    class n0,n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Annual tests, unchecked open-source code, unregistered agents and slow human triage leave gaps attackers can use, and attackers now use AI too.
- **Fix:** Security testing and response run continuously, at machine speed.
- **Why it matters:** Security keeps pace with how fast systems change. Penetration testing and code vulnerability scanning are GA; the newer capabilities are previews. GovCloud isn't listed.

---

## What to do with this

| Horizon | Launches | Why |
| --- | --- | --- |
| **Use now** | TIP, STS cross-partition federation | GA or available, and confirmed in GovCloud |
| **Use now (commercial), confirm GovCloud** | API Gateway JWT authorizer | GA; GovCloud availability not stated |
| **Pilot in a commercial test account** | Assurance, Continuum penetration testing, Credential Broker | GA or free preview, but not in GovCloud yet |
| **Track and prepare** | IAM for agents, Greenlight, Bedrock Gateway, Continuum previews | The strategic direction for AI agents; previews, not yet in GovCloud |

**Bottom line:** AWS is rebuilding its security model so agents can be identified, constrained and audited like people. The pieces that work in GovCloud today (TIP and cross-partition federation) are the place to start; the agent-specific pieces are worth preparing for now, because they will set the rules for how agents are allowed into production.
