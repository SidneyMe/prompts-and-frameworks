# ATS Platform Research: How Applicant Tracking Systems Process Applications

**Research date:** 20 March 2026

An evidence-based analysis of how major ATS platforms actually parse, store, filter, and surface candidate applications — derived from primary vendor documentation, not secondary blog advice. Includes Ireland-specific findings on public sector pipelines, agency workflows, and LinkedIn Recruiter behaviour.

---

## 1. How ATS Systems Parse and Store Resumes

Most ATS workflows store (a) the original resume as an attachment and (b) an extracted/parsed representation used to auto-fill structured fields and enable full-text search. Greenhouse describes parsing as scanning an imported resume and auto-filling candidate profile fields; if parsing fails, the resume is still attached but fields must be entered manually [1]. iCIMS defines CV parsing as extracting data from Word or PDF and converting it into structured form [10]. Oracle Taleo documentation describes "Resume Parsing" as extracting key data elements to automatically populate application fields [8].

Many systems also maintain a searchable index over keywords and profile fields. The exact indexing and ranking method varies by platform and employer configuration [2][9].

**"ATS automatically rejects candidates based on parsing alone" is an oversimplification.** Documented behaviour supports "parse may fail → manual entry needed" rather than "auto-reject" [1].

---

## 2. Formatting and File Parsing

Parsing failures are commonly caused by non-text elements and complex layout.

**Greenhouse** explicitly lists formatting issues that produce partial or failed parses: spacing between letters, graphics/photos/word art, image uploads instead of documents, complex tables/headers/footers, contact info in headers/footers/text boxes, column layouts, and unclear sections [1]. Greenhouse cannot parse files over 2.5 MB [1].

**SmartRecruiters** candidate tips align: keep text/font/style simple; prefer DOCX for maximum compatibility; do not scan PDFs as images; avoid headers/footers; avoid tables/columns; use basic section names [12].

**SAP SuccessFactors** notes that scanned or image-based PDFs "will not parse as expected," while text-based PDFs should parse as designed [13].

**Oracle Taleo** can detect text in headers and footers [8] — but since Greenhouse cannot, the cross-platform safe default is to keep contact information in the main body.

### Practical Defaults

- Single-column, text-first layout. No tables, text boxes, or graphics [1][12].
- Contact info in the main body, not header/footer [1].
- Standard section headings: Summary, Skills, Experience, Projects, Education, Certifications [1][12].
- DOCX by default unless employer requests PDF. If PDF, ensure text-based export [12][13].
- File size under 2.5 MB [1]. Simple punctuation — some ATS do not index special characters [9].
- Consistent date format: `Mon YYYY – Mon YYYY` [13][14].

---

## 3. Keyword Matching Mechanics

### 3.1 Exact Match Requirement

Greenhouse Talent Filtering lets recruiters search the full text of resumes for job titles, skills, locations, and keywords — and to appear in results, the search keyword must **exactly match** the application text [2]. Oracle Taleo keyword search is "considered to provide exact matches" and supports exact term, related terms, and conceptual search modes [9].

If a job ad says "Power BI," the application must say "Power BI" — not "PowerBI" or "Microsoft BI tool."

### 3.2 Acronym Handling

Oracle's Related Terms feature expands search to similar meanings and word families — one of the clearest vendor-documented reasons to include variations [9]. Textkernel's skills intelligence emphasises synonym and acronym harmonisation in skills taxonomies [16].

Write the expanded form with acronym in parentheses once, then use the acronym naturally. Example: "Continuous Integration/Continuous Delivery (CI/CD)."

### 3.3 Keyword Priority by Search Behaviour

Based on documented search and filter surfaces across Greenhouse [2], Oracle [9], and LinkedIn Recruiter [19][20]:

- **Highest:** Job title variants and core hard skills directly from job ads (SQL, Python, Linux, etc.)
- **High:** Tools and platforms (Git, AWS, Docker, ServiceNow, Excel); programming languages
- **Medium:** Frameworks/libraries (React, Django, pandas); domain terms (ETL, data quality, CI/CD)
- **Lower:** Certifications, methodologies (Agile, ITIL), soft skills (only effective when tied to evidence) [21]

### 3.4 Spam Detection

SmartRecruiters explicitly warns that exaggerated skills can be flagged and screened out [12]. The documented safe pattern: each keyword appears in a Skills section inventory and in one bullet describing actual use — not in every entry.

---

## 4. The Knockout Question Finding

**This is the most consequential finding in this research for candidates without commercial experience.**

No major ATS platform auto-rejects candidates based on parsed CV content. Experience filtering operates through self-reported knockout questions on application forms — not through algorithmic parsing of CV dates.

### Platform-by-Platform Evidence

**Greenhouse:** Does not use keyword ranking or automated resume scoring. Filtering operates through "Application Rules" tied to custom dropdown questions — the candidate's CV is not consulted for rejection decisions [4][5]. Confirmed directly by co-founder Jon Stross: "Greenhouse's platform does not rely on computer-generated judgments. Human intervention is required to advance, reject, or hire a candidate" [24].

**Workday:** Uses knockout questions as its primary auto-rejection mechanism. One wrong answer triggers instant, automatic rejection with no human review. Recruiter search uses structured form fields — the data entered into forms determines searchability, not the uploaded CV file [25].

**Taleo:** Uses "prescreening questions" combined with a "Req Rank" keyword-matching score. Knockout questions are the auto-rejection mechanism; Req Rank is secondary scoring [9][25].

**Textkernel** (parsing engine underlying many platforms): Calculates a `MonthsOfWorkExperience` field from employment history dates. However, this feeds into recruiter search capabilities, not automatic rejection [17].

---

## 5. Section Classification and Skill-Duration Attribution

Text in a Projects section is keyword-searchable, but entries under a "Projects" heading are **not classified as employment history** by parsing engines [17]. This creates three specific disadvantages:

1. **No dedicated data model** — Textkernel has no "Projects" section in its schema. Content under unrecognised headings is captured as unstructured text [17].
2. **No date-based duration attribution** — Skills found within recognised employment history entries receive a `totalMonths` field used in recruiter filtering. Skills in other sections receive none [17].
3. **Lower section weighting** — "Professional Summary" and "Experience" carry more weight in ATS scoring than unrecognised sections [2][9].

**Implication:** Academic or personal project work listed under a standard "Experience" heading with an institution as employer, a descriptive title, and explicit dates will receive full skill-duration attribution. The same content under "Projects" will not.

---

## 6. LinkedIn Recruiter Mechanics

### Search and Filtering

LinkedIn Recruiter supports Boolean logic and filters. Keywords are highlighted in Summary, Experience, and Skills sections — direct evidence that putting keywords in these sections improves visibility [19][20]. The Keywords filter "pulls data" from a member's profile page [20]. AI-assisted search can translate job descriptions into structured filters, but the underlying search algorithm remains the same [21].

Members who list at least one skill receive up to 2x more profile views and up to 4x more messages (LinkedIn internal data) [22]. LinkedIn's help centre states members can add up to 100 skills [23].

### Years of Experience Calculation

LinkedIn Recruiter calculates "Years of Experience" by summing the durations of **all** positions listed in the Experience section — including internships and apprenticeships [29]. The Volunteer Experience section does NOT count toward this calculation, though it is keyword-searchable.

A candidate with zero Experience section entries is invisible to any recruiter filtering for ≥1 year.

---

## 7. Irish ATS Platform Map

| Employer / Category | Platform(s) | Screening Model |
|---|---|---|
| Civil Service (PublicJobs.ie) | Oleeo [26] | Human-led scored matrix + aptitude tests. No automated CV rejection. |
| HSE | Rezoomo | Human-led eligibility sift + scored interviews. |
| Tusla | Wizzki/HireLab | Competency-based interviews. |
| FAANG Dublin offices | Proprietary internal | Coding assessments + technical interviews. |
| Stripe | Greenhouse + Workday | HackerRank + technical interviews. |
| Ryanair | Workable | Standard ATS workflow. |
| CPL, Collins McNicholas | Bullhorn | Agency ATS → reformat → employer submission. |
| Hays | Proprietary | Agency ATS → reformat → employer submission. |
| IrishJobs.ie | StepStone ATSi Apply | Job board — routes into employer ATS. |

### Irish Public Sector Screening Is Human-Led

PublicJobs.ie runs on Oleeo, confirmed directly on their platform transition page [26]. Screening is overwhelmingly human-driven. The PAS screening model: (1) eligibility check verifies qualifications, citizenship, and work permission as a strict pass/fail gate [27][28]; (2) expert board members manually examine application forms against agreed shortlisting criteria; (3) for high-volume competitions, automated aptitude tests rank candidates by score.

There is no evidence of automated resume parsing, keyword filtering, or AI-based candidate rejection in Irish public sector recruitment [26][27][28].

---

## 8. Common Myths vs. Documentation

| Claim | Reality | Sources |
|---|---|---|
| "PDFs always fail" | Scanned/image PDFs are the risk. Text-based PDFs parse on most systems. | [1][8][13][15] |
| "ATS auto-rejects based on CV content" | Major platforms auto-reject via knockout form questions, not CV parsing. | [4][5][24][25] |
| "ATS hates columns" | Not universal, but columns are a documented parsing risk. | [1][12][16] |
| "Stuffing more keywords always wins" | Conflicts with vendor fraud/spam warnings. | [12] |
| "Design = advantage in ATS" | Visual formatting is lost in parsing. | [1][10] |
| "Only one-page CVs parse" | Length is not a parsing constraint. | [1] |
| "Recruiters never use skills filters" | They do — LinkedIn and ATS both support skills-based filtering. | [2][19][20] |

---

## 9. Impact Assessment

| Finding | Impact | Basis |
|---|---|---|
| Complex formatting increases parsing failure risk | HIGH | Greenhouse [1], SmartRecruiters [12] |
| Scanned/image PDFs are a major parsing failure risk | HIGH | SAP [13], Greenhouse [1] |
| Exact-match keyword behaviour exists in ATS filtering | HIGH | Greenhouse [2], Oracle [9] |
| Knockout questions are the auto-rejection mechanism | HIGH | Greenhouse [4][5][24], cross-platform [25] |
| LinkedIn Recruiter highlights keywords in Summary/Experience/Skills | HIGH | LinkedIn [19][20] |
| Projects sections: searchable but structurally deprioritised | HIGH | Textkernel [17] |
| Irish public sector screening is human-led | HIGH | PublicJobs.ie [26][27][28] |
| DOCX preferred over PDF for parsing compatibility | MEDIUM | SmartRecruiters [12], Workable [15] |
| Acronym + expanded form improves retrieval | MEDIUM | Oracle [9], Textkernel [16] |
| Specific ranking formulas across ATS platforms | LOW | Often not publicly documented [21] |

---

## References

All URLs accessed 20 March 2026.

**ATS Vendor Documentation**

[1] Greenhouse Support — "Unsuccessful resume parse." https://support.greenhouse.io/hc/en-us/articles/200989175-Unsuccessful-resume-parse

[2] Greenhouse Support — "Talent Filtering." https://support.greenhouse.io/hc/en-us/articles/27104809835291-Talent-Filtering

[3] Greenhouse Support — "Search candidates using Boolean queries." https://support.greenhouse.io/hc/en-us/articles/202360199-Search-candidates-using-Boolean-queries

[4] Greenhouse Support — "Application rules overview." https://support.greenhouse.io/hc/en-us/articles/203105595-Application-rules-overview

[5] Greenhouse Support — "Auto-reject." https://support.greenhouse.io/hc/en-us/articles/360000653472-Auto-reject

[6] Greenhouse Support — "Keyword suggestions." https://support.greenhouse.io/hc/en-us/articles/44504704295323-Keyword-suggestions

[7] MyGreenhouse FAQ. https://my.greenhouse.com/faq

[8] Oracle — Taleo Candidate Management. https://docs.oracle.com/en/cloud/saas/taleo-enterprise/21b/otrec/candidate-management.html

[9] Oracle — Taleo Candidate Advanced Search with Keywords. https://docs.oracle.com/en/cloud/saas/taleo-enterprise/otrcg/c-advancedsearchkeywords.html

[10] iCIMS Blog — "What is CV/Resume parsing?" https://www.icims.com/blog/what-is-cv-resume-parsing/

[11] iCIMS Developer — Binary Files. https://developer-community.icims.com/applications/applicant-tracking/binary-files

[12] SmartRecruiters — "Resume Parsing." https://www.smartrecruiters.com/resources/glossary/resume-parsing/

[13] SAP KBA 2081576 — SuccessFactors Resume Parsing Feature. https://userapps.support.sap.com/sap/support/knowledge/en/2081576

[14] SAP KBA 2733185 — Resume Parsing field limitations. https://userapps.support.sap.com/sap/support/knowledge/en/2733185

[15] Workable Help — Upload file types. https://help.workable.com/hc/en-us/articles/115012238108

**Parsing Engines**

[16] Textkernel — Skills Intelligence. https://www.textkernel.com/products-solutions/skills-intelligence/

[17] Textkernel — Parse API documentation. https://developer.textkernel.com/tx-platform/v10/resume-parser/api/

[18] Textkernel — Getting Started. https://developer.textkernel.com/tx-platform/v9/resume-parser/overview/getting-started/

**LinkedIn Recruiter**

[19] LinkedIn Help — "Use Boolean search on LinkedIn." https://www.linkedin.com/help/recruiter/answer/a524335

[20] LinkedIn Help — "Recruiter and Recruiter Lite search filters and definitions." https://www.linkedin.com/help/recruiter/answer/a414428

[21] LinkedIn Help — "AI-Assisted Search and Projects in Recruiter FAQ." https://www.linkedin.com/help/recruiter/answer/a1676527

[22] LinkedIn Talent Blog — "How to Add Skills to Your LinkedIn Profile." https://www.linkedin.com/business/talent/blog/talent-acquisition/skills-on-linkedin-profile

[23] LinkedIn Help — "Add and remove skills on your profile." https://www.linkedin.com/help/linkedin/answer/a549047

**Cross-Platform Verification**

[24] Briefcase Coach — "How an Applicant Tracking System Works: Interview Greenhouse Co-Founder Jon Stross." https://www.briefcasecoach.com/how-an-applicant-tracking-system-works-interview-greenhouse-founder-jon-stross/

[25] The Tech Resume Inside Out — "ATS Myths Busted." https://thetechresume.com/samples/ats-myths-busted.html

**Irish Public Sector**

[26] PublicJobs.ie — "New Recruitment Platform." https://www.publicjobs.ie/en/new-recruitment-platform

[27] PublicJobs.ie — FAQ. https://www.publicjobs.ie/en/information-hub/faq-info

[28] PublicJobs.ie — "How to Apply." https://www.publicjobs.ie/en/?catid=0&id=66

**Secondary (Recruiter Guides)**

[29] Leonar — "LinkedIn Recruiter Search Filters Guide (2026)." https://www.leonar.app/blog/linkedin-recruiter-search-filters/

---

*Research compiled 20 March 2026.*
