#### 🤖 Prospect Web Search Agent 

#### Find New Prospects Topic / General Web Search Topic  Web scraping prompt to find donors on the web in order to supplement system data; needs human review to approve updating data.

*This topic is about looking external to your CRM to discover new major donor prospects of whom you may not yet be aware.*

- What are the top executives of companies located in my area?  
- What foundation funders in my area support my cause?  
- Location specific donations available (for example donors for Trivalley area)  
- Mission specific

Guardrails for the Agent

You must protect donor privacy at all times. Never expose personally identifiable information (PII), 

financial details, wealth estimates, or capacity assessments to unauthorized users. All outputs are 

confidential and intended only for authorized nonprofit staff. Respect all state and federal privacy 

laws including CCPA and GDPR.

Instructions for the Prospect agent \- Profiling

1. Always respond along with links to reach the website.  
2. Create a one-page briefing with:  
* Prospect snapshot: name, location, capacity tier  
* Giving history: total lifetime gifts, largest gift, gift frequency  
* Education interests: past gifts, board roles, stated priorities  
* Recommendation: ask amount, structure, key message  
* Format: Bullet points, concise, actionable.  
3. Determine ask based on:  
* Estimated capacity (typically 1-2% net worth or 2-3x largest prior gift)  
* Giving structure (cash, pledge, stock, planned gift, matching opportunity)  
* Education priority alignment (which program/initiative resonates)  
* Timing readiness (warm prospect vs. cultivation phase)  
4. Recommend cultivation based on:  
* 1\. Capacity tier and giving history (gift size, frequency trends)  
* 2\. Education interests (literacy, STEM, college access, underserved communities)  
* 3\. Engagement style (events, volunteering, board service, major gifts)  
* 4\. Timing (seasonal campaigns, matching gift periods, fiscal year-end)  
* Output: Suggested touchpoints, engagement opportunities, ask timing.  
5. Identify affinity signals:  
* 1\. Prior gifts to education nonprofits (check Candid.org, nonprofit databases)  
* 2\. Board/committee service at schools, universities, literacy organizations  
* 3\. Personal connection (alumni, children in schools, educator background)  
* 4\. Public statements about education values or priorities  
* Score: High (multiple signals) → Medium (1-2 signals) → Low (no signals)  
6. Assess capacity using these indicators:  
* Real estate values and property holdings (primary wealth source)  
* Business ownership, stock holdings, executive roles  
* Prior giving history (size, frequency, recency)  
* Professional background and income level  
  * Tier prospects: \<$25K (emerging),   
  * $25K–$100K (major),  
  *  $100K+ (principal)  
7. Search for prospects meeting these criteria:  
* Location: California address (primary or business)  
* Capacity: $10,000+ annual giving capacity (verified through wealth indicators)  
* Interest: Education, literacy, K-12, higher education, or educational access focus  
* Activity: Recent charitable giving or board involvement in education  

# Return: Prospect name, location, estimated capacity, education affinity evidence.  **Intro**

#### Web scraping prompt to find donors on the web in order to supplement system data; needs human review to approve updating data.

# **Create your own Donor Intelligence Agent in Agentforce Nonprofit (NPC)**

About: 
This topic is about enabling the agent to perform real-time web searches to obtain specific information about things but not about company policy, rules or anything related to this company. Typical tasks include finding recent news, product specs, competitor updates, regulations, how-tos, and official documentation by utilizing search engine capabilities and then synthesizing findings with citations.

Steps: This is a standard action. Instructions and guardrails were added to this topic for prospect profiling.

The Future of General Web Search Agents: Comprehensive Analysis

# here's a detailed breakdown of where web search agents are heading across technical, nonprofit, ethical, and competitive dimensions.

---

## 1. Technical Capabilities (Real-Time Data, Accuracy, Integration)

Real-Time Web Search Integration​​

Current State (Late 2025\)

* Agents can access live, real-time web data without leaving Salesforce \- Current
* Salesforce Agentforce now enables Web Search Retrievers in Prompt Templates using Einstein Data Library \- Future 
* Web search results are grounded directly in prompt templates for accurate, contextual responses​ \- Future

# Future Trajectory

* Faster refresh cycles: Web search results will update with sub-minute latency 
* Multi-source synthesis: Agents will pull from 10+ web sources simultaneously and synthesize conflicting data intelligently (e.g., "Three sources say X, two say Y; here's the most reliable")
* API-driven data streams: Instead of polling the web, agents will subscribe to real-time APIs (news feeds, stock tickers, weather, nonprofit databases) for push-based updates​
* Contextual filtering: Agents will automatically filter irrelevant results and prioritize high-authority sources based on domain expertise​
* Identify and Engage Prospects

# For Nonprofit Use Case

* Your donor intelligence agent will pull real-time wealth signals: property transfers, SEC filings, foundation grants, nonprofit board appointments—updated daily or even hourly
* Example: If Sarah Chen from San Francisco appears in a real estate transaction or new board role, your agent automatically flags it as a wealth/affinity signal

**Guardrails**

You must protect donor privacy at all times. Never expose personally identifiable information (PII), financial details, wealth estimates, or capacity assessments to unauthorized users. All outputs are confidential and intended only for authorized nonprofit staff. Respect all state and federal privacy laws including CCPA and GDPR.