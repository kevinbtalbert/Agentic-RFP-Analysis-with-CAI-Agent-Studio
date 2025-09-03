# Agentic RFP Analysis with CrewAI Agent Studio

This repository contains a comprehensive RFP (Request for Proposal) analysis scenario designed for testing and developing agentic workflows using CrewAI. The system simulates a realistic government procurement process with specific compliance requirements and diverse vendor responses.

## 📋 Project Overview

**Scenario:** Riverside County Department of Public Services seeks a Customer Relationship Management (CRM) system to modernize citizen engagement and streamline service delivery.

**Objective:** Build an agentic workflow that automatically analyzes RFP submissions for compliance with 10 specific requirements and provides detailed scoring and recommendations.

## 🏗️ Repository Structure

```
/
├── rfp_request.md                    # Original RFP document from Riverside County
├── compliance_guidelines.md          # 10 specific requirements for agentic detection
├── compliance_analysis_summary.md    # Expected results for validation
├── README.md                        # This file
└── rfp_submissions/                 # 10 company submission folders
    ├── TechFlow_Solutions/          # Highly compliant (100/100)
    ├── CloudFirst_Technologies/     # Highly compliant (100/100)
    ├── SecureStream_Inc/            # Highly compliant (95/100)
    ├── DataVault_Systems/           # Partially compliant (60/100)
    ├── InnovateCRM_Corp/           # Compliant (85/100)
    ├── PlatformPro_Solutions/      # Compliant (80/100)
    ├── AgileData_Partners/         # Non-compliant (50/100)
    ├── EnterpriseLink_Systems/     # Non-compliant (45/100)
    ├── CustomSoft_Dynamics/        # Non-compliant (25/100)
    └── NexGen_Technologies/        # Partially compliant (70/100)
```

## 🎯 Compliance Requirements

The system tests 10 specific requirements designed for automated detection:

### Technical Requirements (T1-T5)
1. **T1:** Cloud-based deployment with 99.9% uptime SLA
2. **T2:** Mobile-responsive interface supporting iOS and Android
3. **T3:** API integration capabilities with 5+ existing systems
4. **T4:** Multi-language support (English and Spanish minimum)
5. **T5:** Advanced reporting and analytics with real-time dashboards

### Security & Compliance Requirements (S1-S5)
6. **S1:** SOC 2 Type II certification within the last 12 months
7. **S2:** CJIS (Criminal Justice Information Services) compliance
8. **S3:** Multi-factor authentication (MFA) implementation
9. **S4:** Role-based access control with audit logging
10. **S5:** Data encryption at rest and in transit (AES-256 minimum)

## 🏢 Company Profiles

### Highly Compliant Companies (80-100 points)
- **TechFlow Solutions** (100/100) - Perfect compliance across all requirements
- **CloudFirst Technologies** (100/100) - Modern cloud-native platform
- **SecureStream Inc.** (95/100) - Security-focused with minor gaps
- **InnovateCRM Corp** (85/100) - AI-enhanced platform, missing some security
- **PlatformPro Solutions** (80/100) - Comprehensive platform, certification gaps

### Partially Compliant Companies (50-79 points)
- **NexGen Technologies** (70/100) - Innovative but missing security requirements
- **DataVault Systems** (60/100) - Hybrid approach with compliance gaps

### Non-Compliant Companies (Below 50 points)
- **AgileData Partners** (50/100) - Basic solution with many missing features
- **EnterpriseLink Systems** (45/100) - Legacy-focused, poor modern fit
- **CustomSoft Dynamics** (25/100) - On-premise focus contradicts requirements

## 🤖 Building Your CrewAI Workflow

### Recommended Agent Structure

1. **Document Reader Agent**
   - Use `FileReader` and `File Directory Reader` tools
   - Read RFP requirements and company submissions
   - Extract key technical and compliance information

2. **Compliance Analyzer Agent**
   - Parse compliance guidelines and detection criteria
   - Search for specific keywords and phrases in submissions
   - Handle synonyms and contextual variations

3. **Scoring Agent**
   - Apply scoring methodology (10 points per requirement)
   - Calculate total compliance scores
   - Identify partial compliance scenarios

4. **Report Generator Agent**
   - Create detailed compliance reports
   - Highlight strengths and gaps for each submission
   - Provide recommendations and risk assessments

### Key Detection Strategies

1. **Keyword Matching:** Look for exact terms like "cloud-based", "99.9%", "iOS", "Android"
2. **Contextual Analysis:** Ensure keywords appear in relevant technical sections
3. **Negation Detection:** Identify contradictory statements (e.g., "on-premise" vs. "cloud")
4. **Synonym Recognition:** Handle variations like "cloud-native" for "cloud-based"
5. **Partial Credit Logic:** Recognize when requirements are partially addressed

### Example CrewAI Implementation

```python
from crewai import Agent, Task, Crew
from crewai_tools import FileReader, DirectoryReader

# Define agents
document_reader = Agent(
    role="Document Analyst",
    goal="Extract key information from RFP submissions",
    tools=[FileReader(), DirectoryReader()],
    backstory="Expert at parsing government documents and technical proposals"
)

compliance_analyzer = Agent(
    role="Compliance Specialist", 
    goal="Analyze submissions against RFP requirements",
    backstory="Government compliance expert with deep RFP evaluation experience"
)

# Define tasks
read_submissions = Task(
    description="Read all company submissions in rfp_submissions/ directory",
    agent=document_reader
)

analyze_compliance = Task(
    description="Analyze each submission against the 10 compliance requirements",
    agent=compliance_analyzer
)

# Create and run crew
crew = Crew(
    agents=[document_reader, compliance_analyzer],
    tasks=[read_submissions, analyze_compliance]
)

result = crew.kickoff()
```

## 📊 Expected Results

Use `compliance_analysis_summary.md` to validate your workflow results:

- **Perfect Scores:** TechFlow Solutions and CloudFirst Technologies (100/100)
- **Security Gaps:** Multiple companies missing SOC 2 Type II or CJIS compliance
- **Mobile Variations:** Different approaches (native apps vs. responsive vs. PWA)
- **Clear Failures:** CustomSoft Dynamics should score lowest due to on-premise focus

## 🔧 Testing and Validation

1. **Accuracy Testing:** Compare your results with expected scores in the summary
2. **Edge Case Handling:** Test detection of partial compliance and contradictions
3. **Keyword Variations:** Verify recognition of synonyms and alternative phrasings
4. **Context Sensitivity:** Ensure keywords are found in appropriate document sections
5. **False Positive Prevention:** Avoid scoring unrelated keyword mentions

## 🚀 Getting Started

1. Clone this repository
2. Review the RFP request and compliance guidelines
3. Set up your CrewAI environment with FileReader tools
4. Implement your agentic workflow
5. Test against the provided company submissions
6. Validate results using the compliance analysis summary

## 📝 File Formats

All documents are in Markdown format for easy parsing by CrewAI FileReader tools:
- **RFP Requirements:** Structured sections with clear technical specifications
- **Company Submissions:** Executive summaries, technical approaches, and security documentation
- **Compliance Guidelines:** Specific detection criteria and keywords for each requirement

## 🎯 Success Metrics

Your agentic workflow should achieve:
- **90%+ Accuracy** in compliance scoring compared to expected results
- **Consistent Detection** of all 10 requirements across submissions
- **Proper Handling** of edge cases and partial compliance
- **Clear Reporting** with specific evidence for each scoring decision

## 📚 Additional Resources

- **CrewAI Documentation:** https://docs.crewai.com/
- **Agent Studio Guide:** https://docs.crewai.com/concepts/agents
- **FileReader Tools:** https://docs.crewai.com/concepts/tools

## 🤝 Contributing

This dataset is designed for learning and testing CrewAI workflows. Feel free to:
- Add additional company submissions
- Create variations of the compliance requirements
- Develop alternative scoring methodologies
- Share your agentic workflow implementations

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Happy Building!** 🚀 Create an intelligent RFP analysis system that can accurately evaluate complex government procurement submissions.