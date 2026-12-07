# re:Invent 2026: AWS Context and AWS Network Firewall Launches — Executive Brief

As of 2026-12-06 · Written for executives and readers new to AWS · Companion to `reinvent_2026_identity_ai_security_brief.md`

> **Source note.** Built from AWS blogs, documentation, product pages and press coverage, checked Dec 6, 2026. Customer results are AWS's or customers' own early-testing figures. **GovCloud:** none of these new features is confirmed in GovCloud yet. AWS Network Firewall itself has been in GovCloud since 2021, but each new capability needs its own check.

## The story in one minute

Two problems, two sets of fixes.

1. **AI agents have data but not meaning.** An agent can read every table and document, yet still not know which "revenue" figure is official, which dashboard to trust, or which rule applies. **AWS Context** gives agents a shared, governed map of how the business works.
2. **Network security still assumes fixed IP addresses and hand-built plumbing.** Workloads now come and go in seconds (containers, functions, agents), and organizations run hundreds of VPCs. **AWS Network Firewall** is moving from addresses to identities, from one mixed rulebook to separate access and threat engines, and from per-VPC routing to firewalls that deploy themselves.

```mermaid
flowchart LR
    P1["Agents have data<br/>but not meaning"] --> S1["AWS CONTEXT<br/>shared, governed<br/>context graph"]
    P2["Firewall rules tied to<br/>changing IP addresses"] --> S2["CONTEXT-AWARE RULES<br/>match by AWS resource"]
    P3["Access rules and threat<br/>signatures mixed together,<br/>risky to roll out"] --> S3["NEXT GENERATION POLICY<br/>separate firewall and IPS engines<br/>monitor before enforce"]
    P4["Per-VPC routing<br/>to add inspection"] --> S4["INTERNET FIREWALL MODE<br/>firewall at each internet gateway<br/>deployed org-wide"]
    P5["Separate proxy product<br/>and policy"] --> S5["NETWORK FIREWALL PROXY<br/>one policy for both"]
    classDef q fill:#fdecea,stroke:#c62828,color:#111
    classDef s fill:#e8f5e9,stroke:#2e7d32,color:#111
    class P1,P2,P3,P4,P5 q
    class S1,S2,S3,S4,S5 s
```

## AWS in plain English

| Term | What it means | Everyday comparison |
| --- | --- | --- |
| **VPC** (Virtual Private Cloud) | A private network for your systems inside AWS | A fenced office park |
| **Subnet** | A section of a VPC | One building in the park |
| **Internet gateway (IGW)** | The VPC's connection to the internet | The park's main gate |
| **NAT gateway** | Lets private systems reach the internet without being reachable from it | A mailroom that sends letters with the company's return address |
| **Transit Gateway (TGW)** | A hub that connects many VPCs and on-premises networks | A central highway interchange |
| **Security group** | A per-resource allow list attached to a server, function or container | A guest list at each door |
| **Firewall endpoint** | The point where Network Firewall inspects traffic; routes must send traffic through it | A checkpoint that every road must be re-routed through |
| **IDS vs. IPS** | An intrusion *detection* system raises an alarm; an intrusion *prevention* system also blocks | A camera vs. a guard who can lock the door |
| **Suricata** | The widely used open-source rule language Network Firewall uses | A common language for security guards' instructions |
| **TLS inspection** | Decrypting encrypted traffic so it can be inspected | Opening sealed envelopes at the mailroom |
| **Proxy** | A middleman that makes web requests on behalf of internal systems | A purchasing agent who places every outside order |
| **Data catalog** | An inventory of an organization's datasets and their technical details | A library card catalog |
| **Context graph** | A map of how data, business terms, calculations and rules relate | An org chart plus a glossary for your data |
| **MCP** (Model Context Protocol) | A standard way for AI agents to call tools and data sources | A universal power adapter for AI |
| **Preview vs. GA** | Preview is a test version that may change; GA (generally available) is production-ready | Beta vs. released |

## Scorecard

| Launch | What it fixes, in one line | Status | Extra cost | In GovCloud? |
| --- | --- | --- | --- | --- |
| **AWS Context** | Gives agents a shared, governed understanding of business data | GA (Dec 1) · 3 Regions | Graph creation and storage free for supported AWS data services | Not announced |
| **Automated internet firewall mode** | Inspects every VPC's internet traffic at its gateway, with no re-routing | Preview (Nov 24) · commercial Regions | Standard Network Firewall pricing | No (commercial only) |
| **Next Generation policy** (separate firewall and IPS engines, monitor and enforce modes) | Separates "who may connect" from "is this an attack", and lets you test before blocking | Announced Nov 24 | None beyond standard charges | Not stated |
| **Context-aware rules** ("context-aware routing") | Firewall rules name AWS resources instead of IP addresses | Launched Nov 24 | None beyond standard charges | Not stated |
| **Network Firewall proxy** (now built in) | One policy covers explicit proxy and transparent inspection | Preview | Not stated | Not stated |

---

## Part A: AI data context

### 1. AWS Context: a shared map of how the business works

**In plain English:** AI agents are only as good as their understanding of your business. AWS Context automatically builds a map of how your data connects and what your terms and rules mean. People review it, every agent uses the same map, and it gets better as it's used.

```mermaid
flowchart TB
    subgraph T["TODAY: every agent guesses"]
        direction LR
        t1["Agent"] --> t2["Raw tables, documents,<br/>dashboards"] --> t3["Guesses: which revenue figure?<br/>which dashboard? which rule?"] --> t4["Wrong or slow answers<br/>54% correct in BBVA's test"]
        t5["Hand-written prompt files<br/>per agent, quickly stale"] -.-> t1
    end
    subgraph N["WITH AWS CONTEXT: one governed map"]
        direction LR
        n1["Data and knowledge sources<br/>Aurora, Redshift, S3 Tables,<br/>DynamoDB, SharePoint, Confluence"] --> n2["AWS Context builds<br/>the context graph:<br/>terms, calculations, rules"]
        n2 --> n3["Data stewards<br/>review and approve"]
        n3 --> n4["Agents query via<br/>MCP tools or search APIs<br/>with the user's permissions"]
        n4 --> n5["Answers cite sources<br/>89% to 97% in BBVA's test"]
        n5 -.->|"what worked is shared<br/>with every agent"| n2
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4,t5 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Agents without business context fall back on general knowledge, so they're less accurate and slower and cost more. Teams patch this with hand-written prompt files for each agent, which don't scale and go stale.
- **Fix:** AWS builds the graph automatically from your existing data and documents. People review it before agents use it, and it learns which sources, rules and relationships lead to correct answers, then shares that across all agents.
- **Governance:** Agents inherit the caller's existing IAM and Lake Formation permissions, so they see only what the person they act for may see. Every answer traces back to its sources.
- **Results reported:** BBVA's loan-risk agents went from 54% correct on raw data to 89% with AWS Context, and up to 97% after expert corrections. 3M doubled accuracy on its top sales-order questions. In an Amazon test, agents found the right dashboard 40% more often. All of these are early-testing figures.
- **Why it matters:** Agent accuracy is mostly a context problem, not a model problem. A shared map means you fix a definition once instead of re-teaching every agent.

| Fact | Detail |
| --- | --- |
| Status and Regions | GA Dec 1, 2026 in US East (N. Virginia), US West (Oregon), Europe (Ireland) |
| Price | Graph creation and storage free for Aurora, RDS, DynamoDB, Athena, Redshift and S3 Tables. Agent queries beyond the trial, and storage for other sources, are billed at standard rates. |
| Sources (GA) | Glue Data Catalog, S3 and S3 Tables, Redshift, Athena, Aurora PostgreSQL, RDS for Oracle, DynamoDB, plus document sources such as SharePoint |
| Sources (preview or coming) | Snowflake and Databricks catalogs (preview), ClickHouse (coming soon), Ontologies for expert-defined terms (preview) |
| Who can use it | Agents built on Bedrock AgentCore, AWS Quick, Strands, Kiro, Claude Code and other MCP-capable tools |
| Coming next | Context for code (for software-development agents) in early 2027 |

---

## Part B: AWS Network Firewall

### 2. Automated internet firewall mode: a firewall at every internet gateway, deployed org-wide

**In plain English:** to inspect a VPC's internet traffic today, engineers add firewall checkpoints and rewrite routing in every VPC. In the new mode, the security team writes one policy and AWS places a firewall at the internet gateway of every VPC in scope, including VPCs created later.

```mermaid
flowchart TB
    subgraph T["TODAY: re-plumb every VPC"]
        direction LR
        t1["Workload subnets"] --> t2["Route to firewall<br/>endpoint subnet"] --> t3["NAT gateway"] --> t4["Internet gateway"]
        t2 -.- t5["Repeat route tables in every VPC<br/>new VPCs can be missed"]
    end
    subgraph N["WITH INTERNET FIREWALL MODE: policy once, firewall everywhere"]
        direction LR
        n1["Security team: one policy<br/>in Network Security Manager"] --> n2["Deploy to the whole org,<br/>OUs or chosen accounts"]
        n2 --> n3["Each VPC: subnets have<br/>one route to the gateway"]
        n3 --> n4["Firewall at the internet gateway<br/>inspects in and out<br/>+ built-in NAT"]
        n2 -.- n5["New VPCs in scope<br/>covered automatically"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4,t5 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** Inserting inspection means firewall endpoints, NAT gateways and route-table changes in every VPC. It's slow, error-prone and easy to miss for new VPCs.
- **Fix:** Rules are enforced at each VPC's internet gateway, for traffic in both directions, with built-in NAT for outbound IPv4. Policies are bound to the organization, OUs, accounts or VPCs through AWS Network Security Manager.
- **Why it matters:** Consistent internet protection across hundreds of VPCs without routing projects, and NAT gateways can eventually be retired.
- **Limits to know:**
  - It inspects only traffic crossing the internet gateway. VPC-to-VPC and on-premises traffic still need a Transit Gateway-attached firewall.
  - Up to 100 Gbps per AZ per VPC.
  - IPv6 isn't translated.
  - Retiring a NAT gateway changes your public source address, so partners' allow lists may need updating.
  - The firewall is read-only outside Network Security Manager.
  - Preview, in commercial Regions only.

### 3. Next Generation policy: separate firewall and IPS engines, plus monitor and enforce modes

**In plain English:** a firewall answers two different questions: "is this connection allowed at all?" and "does this allowed traffic look like an attack?" The classic design mixed both rulebooks in one engine. The new policy gives each its own engine, and adds a monitor mode that shows what *would* be blocked before anything actually is.

```mermaid
flowchart TB
    subgraph T["TODAY: Classic policy, one mixed engine"]
        direction LR
        t1["Traffic"] --> t2["Stateless rules"] --> t3["One stateful engine:<br/>access rules + threat signatures<br/>sharing one capacity"] --> t4["Allow or block"]
        t3 -.- t5["Hard to reason about<br/>risky to change"]
    end
    subgraph N["WITH NEXT GENERATION POLICY: two engines in sequence"]
        direction LR
        n1["Traffic"] --> n2["FIREWALL ENGINE<br/>who may connect?<br/>deny by default,<br/>from the first packet"]
        n2 -->|"allowed"| n3["IPS ENGINE<br/>is it an attack?<br/>pass by default,<br/>blocks threat matches"]
        n2 -->|"not allowed"| n4["Dropped"]
        n3 --> n5["Delivered or blocked<br/>logs show which engine decided"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4,t5 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

**IDS first, then IPS: the monitor-to-enforce rollout**

```mermaid
flowchart LR
    m1["Write or import rules"] --> m2["MONITOR MODE (IDS)<br/>log what would be blocked<br/>traffic keeps flowing"]
    m2 --> m3["Review alert logs and<br/>default-drop metrics"]
    m3 -->|"false positives"| m1
    m3 -->|"looks right"| m4["ENFORCE MODE (IPS)<br/>drop and reject for real"]
    classDef mon fill:#fff8e1,stroke:#f9a825,color:#111
    classDef enf fill:#e8f5e9,stroke:#2e7d32,color:#111
    classDef step fill:#e3f2fd,stroke:#1565c0,color:#111
    class m1,m3 step
    class m2 mon
    class m4 enf
```

- **Problem:** Access control and threat detection shared one engine and one rule budget, so policies were hard to reason about. Turning on a default-deny policy was a leap of faith.
- **Fix:**
  - The firewall engine decides what's allowed, denying by default from the very first packet. It can also decide at specific stages of a connection, such as checking the website name in an encrypted connection's opening message.
  - Only allowed traffic reaches the IPS engine, which blocks known threats.
  - Each engine has its own rule capacity.
  - Monitor mode logs every would-be block without stopping traffic; enforce mode applies it.
- **Why it matters:** Clearer policies, safer rollouts, and logs that show which engine made each decision. There's no extra charge.
- **Watch-outs:**
  - Switching between monitor and enforce restarts inspection and drops established connections, so schedule it.
  - In monitor mode, traffic the firewall engine would block skips the IPS engine, so you won't see threat alerts for it.
  - Classic policies keep working; AWS's guidance for migrating them is still in progress.

### 4. Context-aware rules: firewall rules that name AWS resources, not IP addresses (the "context-aware routing" feature)

**In plain English:** firewall rules have always said things like "allow 10.1.4.0/24 to reach 10.2.8.15 on port 443." But addresses change constantly as systems scale, and they don't say *what* a system is. Now a rule can say "allow the application tier's security group to reach the database subnet." Transit Gateway tells the firewall which resource every packet came from.

```mermaid
flowchart TB
    subgraph T["TODAY: rules written in IP addresses"]
        direction LR
        t1["Containers, functions,<br/>auto-scaling servers"] --> t2["IP addresses change<br/>constantly"] --> t3["Firewall rule:<br/>allow 10.1.4.0/24<br/>to 10.2.8.15:443"]
        t3 --> t4["Rule sprawl, stale entries,<br/>logs need IP lookups"]
    end
    subgraph N["WITH CONTEXT-AWARE RULES: rules written in resources"]
        direction LR
        n1["Context store<br/>knows every VPC, subnet,<br/>security group, attachment"] --> n3["Transit Gateway-attached<br/>Network Firewall"]
        n2["Transit Gateway stamps<br/>the sender's identity<br/>on each packet"] --> n3
        n3 --> n4["Rule: allow app-tier<br/>security group to<br/>database subnet on 443"]
        n4 --> n5["Logs name the resources,<br/>across accounts"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** IP-based rules break or bloat as workloads scale, overlap across accounts, and say nothing about intent. Investigators have to translate IPs back into systems.
- **Fix:** A context store in AWS Network Manager tracks resources connected to the transit gateway, across accounts. The transit gateway adds the sender's identity to every packet. Rules can match VPC, subnet, security group or transit gateway attachment, in both Next Generation and Classic policies.
- **Why it matters:** Rules follow the workload, not the address. They're readable by auditors, survive scaling, and logs show resource context directly. There's no extra charge.
- **Limits to know:**
  - It requires a firewall attached to a transit gateway; endpoint-based firewalls can't use it.
  - Source context works for every protocol. Destination context is learned from return traffic, so it needs TCP.
  - For internet-bound traffic through a NAT gateway, the "destination" is the egress VPC, not the internet host.
  - Third-party firewalls behind Gateway Load Balancer can also receive the context.

### 5. Network Firewall proxy: built in, one policy (preview)

**In plain English:** some environments require that internal systems reach the internet only through a proxy. AWS previewed a separate proxy product in 2025 and has now made it part of Network Firewall, governed by the same policy.

```mermaid
flowchart TB
    subgraph T["TODAY: a separate proxy product"]
        direction LR
        t1["Workloads"] --> t2["Standalone proxy<br/>own policy and rules"] --> t3["Internet"]
        t2 -.- t4["Two policies to keep in sync<br/>overlapping networks hard to centralize"]
    end
    subgraph N["WITH THE BUILT-IN PROXY: one firewall, one policy"]
        direction LR
        n1["Workloads"] --> n2["Network Firewall<br/>explicit proxy + transparent inspection<br/>one policy"] --> n3["NAT gateway<br/>new no-source-preservation mode"] --> n4["Internet"]
        n2 -.- n5["Full feature set: IDS/IPS,<br/>TLS inspection, domain<br/>and category filtering"]
    end
    T ~~~ N
    classDef bad fill:#fdecea,stroke:#c62828,color:#111
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#111
    class t1,t2,t3,t4 bad
    class n1,n2,n3,n4,n5 good
    style T fill:#fffafa,stroke:#c62828
    style N fill:#fafffa,stroke:#2e7d32
```

- **Problem:** A separate proxy meant a second rule language and policy to keep in step with the firewall.
- **Fix:** The explicit proxy is now a Network Firewall capability with the full feature set. A new no-source-preservation mode egresses through a NAT gateway, which allows central egress even from networks with overlapping address ranges.
- **Limits to know:** It's a preview with one endpoint per firewall. The NAT gateway and endpoint must share an AZ. TLS inspection requires your enterprise certificate authority on clients.

### 6. Other 2026 Network Firewall updates worth knowing

| Update | When | What it does |
| --- | --- | --- |
| GenAI traffic visibility with web category filtering | Jan 2026 | Filter and monitor traffic by web category, including generative AI services (commercial Regions) |
| Price reductions | Feb 2026 | NAT gateway discounts extended beyond primary firewall endpoints; extra data processing charges for TLS inspection with Advanced Inspection removed in select Regions |
| Larger partner managed rules | Apr 2026 | AWS Marketplace partner rule groups can carry up to 10 million domains and 1 million IP addresses |
| Container attribute-based rules | Jun 2026 | Rules that track Amazon EKS and ECS container addresses automatically as containers scale |
| Default drop action update | Jun 2026 | Changes how the default drop action behaves, to improve connection reliability |
| AWS Network Security Manager | 2026 | New central service for deploying network security policies across an organization, with versioned snapshots and drift detection. It's how internet firewall mode is managed. |

---

## What this means for a GovCloud / SCCA environment

| Launch | Fit | Why |
| --- | --- | --- |
| **Next Generation policy** | **High** | Separate access-control and intrusion-prevention engines map cleanly to the boundary inspection role (VDSS). Monitor mode gives a documented, low-risk rollout path. *Confirm GovCloud availability.* |
| **Context-aware rules** | **High** | Fits Transit Gateway-centralized inspection designs, and resource-based rules are easier to justify to assessors than IP lists. It requires Transit Gateway-attached firewalls, which is a design decision if you use endpoint-based inspection today. *Confirm GovCloud availability.* |
| **Network Firewall proxy** | Medium | Explicit-proxy egress is common in DoD networks; worth tracking through preview. |
| **AWS Context** | Medium (commercial only) | Valuable for agent and data teams; pilot in commercial. Not in GovCloud, and only in three Regions. |
| **Internet firewall mode** | Low for SCCA | Mission VPCs in an SCCA design usually have no internet gateway; internet traffic goes through the boundary stack. Useful for commercial accounts and sandboxes. Commercial Regions only. |

## Bottom line

AWS is making both AI agents and network security **context-aware**. AWS Context tells agents what data *means*. Network Firewall now knows *which resource* sent a packet, separates "allowed?" from "attack?", and can roll out safely in monitor mode first. For a GovCloud boundary team, the Next Generation policy and context-aware rules are the two to plan around, as soon as AWS confirms they're available there.

## Sources

AWS Context
- [AWS Context now generally available with free graph creation](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation), About Amazon
- [AWS Context features](https://aws.amazon.com/data/context/features/) and [pricing](https://aws.amazon.com/data/context/pricing/), AWS
- [AWS Context goes generally available with free shared graphs for business agents](https://infoq.com/news/2026/12/aws-context-ga), InfoQ
- [AWS Context now generally available, providing business knowledge to agents via MCP tools](https://dev.classmethod.jp/en/articles/20261201-aws-context-is-now-generally-available/), Classmethod
- [Context intelligence for your data and AI agents at scale](https://aws.amazon.com/it/blogs/machine-learning/context-intelligence-for-your-data-and-ai-agents-at-scale/), AWS Machine Learning Blog

AWS Network Firewall
- [AWS Network Firewall introduces automated internet firewall mode (Preview)](https://aws.amazon.com/blogs/security/aws-network-firewall-introduces-automated-internet-firewall-mode-preview/), AWS Security Blog
- [Introducing AWS Network Firewall Next Generation policy](https://aws.amazon.com/blogs/security/introducing-aws-network-firewall-next-generation-policy/), AWS Security Blog
- [Policy mode: enforce and monitor](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-v2-policy-mode.html) and [The firewall engine and the IPS engine](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-v2-engines.html), Network Firewall Developer Guide
- [Introducing context-aware rules for AWS Network Firewall](https://aws.amazon.com/blogs/security/introducing-context-aware-rules-for-aws-network-firewall/), AWS Security Blog
- [Introducing resource context for firewall policies with AWS Transit Gateway](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-resource-context-for-firewall-policies-with-aws-transit-gateway/), AWS Networking Blog
- [Reintroducing Network Firewall proxy for secure egress connectivity](https://aws.amazon.com/blogs/networking-and-content-delivery/reintroducing-network-firewall-proxy-for-secure-egress-connectivity/), AWS Networking Blog
- [What is AWS Network Security Manager?](https://docs.aws.amazon.com/network-security-manager/latest/devguide/what-is.html), AWS docs
- AWS What's New: [web category filtering](https://aws.amazon.com/about-aws/whats-new/2026/01/aws-network-firewall-web-category-based-filtering/) (Jan 2026), [partner managed rules](https://aws.amazon.com/about-aws/whats-new/2026/04/marketplace-managed-rules-enhancements/) (Apr 2026), [container attribute-based inspection](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-network-firewall-container-attributes-referencing) (Jun 2026), [GovCloud availability](https://aws.amazon.com/about-aws/whats-new/2021/06/aws-network-firewall-is-now-available-in-aws-govcloud-us) (2021)
