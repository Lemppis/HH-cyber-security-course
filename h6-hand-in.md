# h6 Mature[^4]

## x) Read and summarize

### Traficom: Cybermeter - User guide[^1]

* Summary and checklist of the assessment process
  * Five-step assessment process involving: Initiation, preparation and conduction, identification and finally performing activities and updating the assessment.
  * Describes the key considerations in each step of the process.

* Cybermeter maturity model
  * Four maturity indicator levels (0–3).
  * Domains, objectives, and practices are organized into 11 cybersecurity domains containing 52 total objectives.
  * Three-stage calculation model: Practices are scored from 1 to 4 (where options 3 and 4 count as implemented).
  * Maturity levels are independent across the 11 domains, but cumulative within each domain. This means that the higher levels cannot be achieved without first fulfilling all lower-level foundational practices.

* The Cybermeter maturity report
  * A detailed technical report designed for cybersecurity and risk management professionals to analyze the organisation's current state, set target levels, and guide concrete internal development activities.
  * Presents maturity indicator levels (MIL 0–3) across all 11 cybersecurity domains using a domain-specific graph alongside individual maturity levels for every objective.
  * Applies Cybermeter's lighter scoring model at levels 2 and 3 and can be enriched with reference data, such as previous assessment results or sector averages.

### Traficom: Kybermittari spreadsheet[^2]

* Downloaded and checked the tool.

## b) Make-belief analysis

**Company:** HKI Glowup Oy is a small Finnish cosmetics importer based in Helsinki. They hold the exclusive import rights in Finland for a popular overseas skincare line. They track warehouse stock manually in spreadsheets and rely heavily on external freight and courier companies to distribute products to retail stores and spas across Finland.

**Veera (External Cybersecurity Facilitator):** A hired consultant guiding the small team through Kybermittari so the questions make sense in plain business terms.

**Jukka (Founder & Managing Director):** Signs all supplier and shipping agreements, manages the relationship with the overseas cosmetics manufacturer, and approves budgets.

**Olli (Warehouse & Logistics Coordinator):** Tracks stock by hand in Excel, prepares shipping manifests, and deals daily with international freight forwarders and Finnish courier companies.

**Noora (Marketing & B2B Training Lead):** Leads the marketing team and runs the B2B training team, which uses online portals, webinars, and digital playbooks to teach Finnish retail store staff how to sell the cosmetics.

**The team is assessing Objective 2:** *Manage Third-Party Risk* in the THIRD-PARTIES tab. Because Pohjola Glow is the sole importer and depends entirely on shipping companies and digital B2B channels, their external partners are their biggest operational bottleneck.

### Short story

**Veera (Facilitator):** *Let's look at 2d: A defined method is followed to evaluate and select suppliers and other third parties. When you pick a shipping partner or a software vendor, do you have a standard checklist that includes cybersecurity?*

**Olli (Logistics):** *Honestly, no. Because we handle inventory by hand and ship fragile cosmetics across Finland every day, I pick courier companies based on delivery speed and pricing, since we are a tight operation. I've never asked a freight company about their IT security.*

**Noora (Marketing & Training):** *It's the same in marketing and training. Last autumn, my team needed an online learning platform to share product videos and sales guides with retail stores across Finland. We picked the easiest tool with a free trial and uploaded our B2B store contact list. Nobody evaluated its security.*

**Jukka (Founder):** *The only time we did a real background check was when we negotiated our exclusive import contract with the skincare manufacturer, and even that was focused on financial stability and general regulation considerations.*

**Veera (Facilitator):** *That makes 2d clear. Since there is no defined evaluation method for selecting partners or software, we mark 2d as 1 – Not implemented or Unknown.*

**Veera (Facilitator):** *Next is 2e: More rigorous cybersecurity controls are implemented for higher priority suppliers and other third parties. Since you are the sole importer, losing your main freight forwarder or having your B2B order portal hijacked would stop the whole business. Do you apply stricter technical controls to your most critical partners?*

**Olli (Logistics):** *Partially, maybe? Because we manage our warehouse stock manually in Excel, I email CSV order lists directly to our two main shipping companies. For our biggest courier partner, they set up a simple Dropbox-link with a password, so we don’t email customer addresses in plain text. But for our regional freight carriers, we still just email spreadsheets back and forth.*

**Noora (Marketing & Training):** *On our B2B training portal, store managers log in with a shared password we send them in a welcome email. We don't enforce multi-factor authentication, even though our wholesale price lists are stored there.*

**Veera (Facilitator):** *Since you have at least some basic extra protections (password-secured folders) for your largest courier but lack stricter controls across your other critical partners and training portal, 2e fits 2 – Partially implemented.*

**Veera (Facilitator):** *Finally, 2f: Cybersecurity requirements (for example, vulnerability notification, incident-related SLA requirements) are formalized in agreements with suppliers and other third parties. Jukka, what do your shipping and agency contracts say about cyber incidents?*

**Jukka (Founder):** *Our contracts with the shipping companies are very strict about physical damage: if a pallet freezes or gets lost, they pay for it. And our marketing agency contract has standard GDPR and copyright clauses. But do they have to notify us within 24 hours if their tracking system gets hacked or ransomware stops deliveries? No, we don't have any cyber incident SLAs in our agreements.*

**Olli (Logistics):** *Which is scary, because if their booking portal goes down during peak Christmas sales, we have no backup way to route shipments to stores.*

**Veera (Facilitator):** *Agreed. Having basic GDPR wording isn't enough for formal cybersecurity and incident-notification SLAs, so we'll score 2f as 2 – Partially implemented (or 1 – Not implemented if you only count explicit cyber SLAs – let's go with 2 – Partially implemented because of the GDPR clauses in the marketing contracts and add shipping SLA updates to your action plan).*

[Screenshot of Cybermeter assessment tool]
<img width="2276" height="1137" alt="CybermeterSS" src="https://github.com/user-attachments/assets/89681f6d-ebb9-48d4-a92d-af9ff9de3ccb" />

*Disclosure: Gemini 4 Hydrogen AI-model for used for this section to help with the short-story conversation. I told Gemini the business case and the risks that we needed to assess.*

## b) Sucks or succeeds (Cybermeter)?

### How Cybermeter can be really useless ("sucks")

* It is easy to fill in a ready-made documentation and pretend that that is enough to fix the underlying issue. This checkbox mentality doesn’t require any planning or budgeting.
* It is quite easy to mark things inaccurately or overly optimistically. "Mostly implemented" because "we have a plan to fix it next quarter," which hides critical weaknesses and produces a falsely reassuring report.
* Hard to recognize what is truly important just by looking at the tool and assessment criterias.
* Choosing the right people to do the assessment can be quite difficult. Is only one cyber security expert enough (the facilitator) and what kinds of biases that might introduce.

### How Cybermeter can be really useful ("succeeds")

* It brings together business, IT, legal, and procurement together in guided workshops. This builds a shared understanding of cyber risks and prevents security knowledge from being trapped in one person's head.
* Because a domain's maturity score is determined by its lowest-scoring objective (and levels are cumulative), the tool prevents organisations from hiding basic foundational gaps behind expensive, advanced tools.
* The tool automatically generates both a technical report (for specialists) and a high-level corporate management report to justify budgets and investments.
* Organisations can compare their maturity against anonymized national sector averages from NCSC-FI and track how their cybersecurity investments improve their scores over a 1–2-year re-assessment cycle (if actually re-assessed regularly).


## c) Competition (alternative frameworks & tools)

### 1. ISO/IEC 27001 (Information Security Management System Standard)[^3]

The leading international standard for establishing, implementing, and maintaining an Information Security Management System (ISMS).

  Benefits over Cybermeter:
  * Formal certification: Organisations can be externally audited and officially certified, which is often required by international customers, tenders, or regulators.
  * Globally recognized: Widely understood across all industries worldwide, not just in Finland.

  Downsides compared to Cybermeter:
  * Expensive and heavy: Purchasing the standard, hiring consultants, and paying for external certification audits cost significant time and money (whereas Kybermittari is free and self-assessed).
  * Pass/fail rather than maturity-driven: ISO 27001 focuses on compliance and conformity rather than measuring progressive capability maturity on a 0–3 scale or providing national peer benchmarking.

### 2. NIST Cybersecurity Framework (NIST CSF 2.0)[^5]

NIST CSF 2.0 is a voluntary, risk-based cybersecurity framework developed by the U.S. National Institute of Standards and Technology. It is structured around six core functions (Govern, Identify, Protect, Detect, Respond, Recover).

  Benefits over Cybermeter:
  * High flexibility and global adoption: Easy to tailor to almost any organisation size or sector, with a massive ecosystem of international tooling, mappings, and vendor support.
  * Strong governance focus: Clearly connects cybersecurity risk to enterprise governance and supply chain management.
  
  Downsides compared to Cybermeter:
  * Not a maturity model: NIST CSF tells you what outcomes to achieve, not how mature your practices are. It lacks a built-in scoring engine like Kybermittari's MIL 0–3 calculation (which is why Kybermittari actually maps its results to NIST CSF rather than replacing it).
  * No built-in national benchmarking: Unlike Kybermittari's integration with NCSC-FI, NIST CSF does not come with a free, ready-to-use national self-assessment tool with Finnish sector reference levels. 


## References


[^1]: Finnish Transport and Communications Agency Traficom 2021. Cybermeter: National framework for the assessment of cybersecurity capabilities – User guide. Version 1.0. URL: https://terokarvinen.com/cyber-security/. Accessed: 30 November 2026.
[^2]: Finnish Transport and Communications Agency Traficom 2023. Kybermittari – Kyberturvallisuuden arviointityökalu [Cybersecurity Self-Assessment Tool]. Version 2.1. URL: https://terokarvinen.com/cyber-security/. Accessed: 30 November 2026.
[^3]: International Organization for Standardization 2022. ISO/IEC 27001:2022. Information security, cybersecurity and privacy protection — Information security management systems — Requirements. URL: https://www.iso.org/standard/27001. Accessed: 30 November 2026.
[^4]: Karvinen, T. 2026. Cyber Security – 2026 late autumn. URL: https://terokarvinen.com/cyber-security/. Accessed: 30 November 2026.
[^5]: National Institute of Standards and Technology 2024. The NIST Cybersecurity Framework (CSF) 2.0. NIST CSWP 29. URL: https://doi.org/10.6028/NIST.CSWP.29. Accessed: 30 November 2026.
