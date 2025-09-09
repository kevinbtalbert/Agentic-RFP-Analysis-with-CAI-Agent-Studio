# Agentic RFP Analysis with Cloudera Agent Studio

This repository contains a comprehensive RFP (Request for Proposal) analysis system built using Cloudera Agent Studio. The system automatically analyzes vendor submissions for compliance with government procurement requirements and generates individual compliance reports for each company.

## 📋 Project Overview

**Scenario:** Riverside County Department of Public Services seeks a Customer Relationship Management (CRM) system to modernize citizen engagement and streamline service delivery.

**Objective:** Build a fully automated agentic workflow that dynamically processes any number of RFP submissions, analyzes them against 15 specific compliance requirements, and generates individual PDF compliance reports for each vendor.

**GitHub Repository:** https://github.com/kevinbtalbert/Agentic-RFP-Analysis-with-CAI-Agent-Studio

## 🏗️ Repository Structure

```
/
├── rfp_request.md                    # Original RFP document from Riverside County
├── compliance_guidelines.md          # 15 specific requirements for agentic detection
├── compliance_analysis_summary.md    # Expected results for validation
├── README.md                        # This documentation
├── Tools Available/                 # Agent Studio tools for the workflow
│   ├── directory_read_tool.py       # Non-recursive directory listing
│   ├── file_read_tool.py           # Multi-format file content reader
│   └── write_to_shared_pdf.py      # Markdown to PDF converter
└── rfp_submissions/                 # Dynamic company submission folders
    ├── TechFlow_Solutions/          # Sample company (all files)
    ├── CloudFirst_Technologies/     # Sample company (comprehensive)
    ├── SecureStream_Inc/           # Sample company (security focused)
    ├── DataVault_Systems/          # Sample company (hybrid approach)
    ├── InnovateCRM_Corp/           # Sample company (AI enhanced)
    ├── PlatformPro_Solutions/      # Sample company (comprehensive)
    ├── AgileData_Partners/         # Sample company (basic solution)
    ├── EnterpriseLink_Systems/     # Sample company (legacy focused)
    ├── CustomSoft_Dynamics/        # Sample company (on-premise focus)
    └── NexGen_Technologies/        # Sample company (innovative)
```

## 🎯 Compliance Requirements

The system analyzes 15 specific requirements designed for automated detection:

### Administrative Requirements (A1-A5)
1. **A1:** Transmittal letter with contact email present
2. **A2:** Appendix A compliance matrix provided
3. **A3:** Government references (minimum 3) with contact details
4. **A4:** Primary contact email clearly identified
5. **A5:** Proper file naming convention followed

### Technical Requirements (T1-T5)
6. **T1:** Cloud deployment with 99.9% uptime SLA specified
7. **T2:** Mobile responsive interface supporting iOS and Android
8. **T3:** API integration capabilities with 5+ systems
9. **T4:** Multi-language support (English and Spanish minimum)
10. **T5:** Real-time dashboards and advanced reporting

### Security Requirements (S1-S5)
11. **S1:** SOC 2 Type II certification within last 12 months
12. **S2:** CJIS compliance certification current
13. **S3:** Multi-factor authentication implementation
14. **S4:** Role-based access control with audit logging
15. **S5:** AES-256 encryption at rest and in transit

## 🎯 Example Output

After running the workflow with sample companies, you'll receive individual PDF compliance reports such as:

- `AgileData_Partners_compliance_report.pdf`
- `CloudFirst_Technologies_compliance_report.pdf` 
- `TechFlow_Solutions_compliance_report.pdf`
- ... and so on for each company processed

Each report provides detailed compliance analysis, scoring, and procurement recommendations specific to that vendor's submission.

## 🔧 Tool Specifications

### Available Tools

1. **directory_read_tool.py**
   - **Purpose:** Non-recursive directory listing
   - **Input:** Directory path (e.g., 'rfp_submissions')
   - **Output:** Array of immediate child items
   - **Limitation:** Does not recurse into subdirectories

2. **file_read_tool.py**
   - **Purpose:** Multi-format file content extraction
   - **Supported Formats:** PDF, DOCX, MD, TXT, XLSX, JSON, images (OCR)
   - **Input:** Relative file path from tool directory
   - **Output:** Extracted text content

3. **write_to_shared_pdf.py**
   - **Purpose:** Markdown to PDF conversion
   - **Input:** Output filename and markdown content
   - **Output:** Professional PDF report with formatting
   - **Features:** Tables, headers, lists, emphasis

### Compliance Analysis Logic

Each requirement is evaluated as:
- **CLEAR_PASS:** Unambiguous compliance evidence found
- **CLEAR_FAIL:** Definitive non-compliance or missing requirement
- **UNCERTAIN:** Ambiguous evidence requiring manual review

### Scoring Methodology
- **Administrative (A1-A5):** 5 points each = 25 total
- **Technical (T1-T5):** 15 points each = 75 total  
- **Security (S1-S5):** 10 points each = 50 total
- **Maximum Score:** 150 points
- **Disqualification:** Missing 3+ administrative requirements

## 📋 Individual PDF Report Format

Each company receives a comprehensive compliance report:

```markdown
# COMPLIANCE ANALYSIS REPORT
## {COMPANY_NAME} - RFP-2024-DPS-001

**Analysis Date:** {CURRENT_DATE}
**Company:** {COMPANY_NAME}
**Documents Found:** {DOCUMENT_COUNT}

## DOCUMENTS DISCOVERED
- {LIST_ALL_FILES_FOUND}
- Total Documents Analyzed: {COUNT}
- Missing Expected Documents: {MISSING_LIST}

## COMPLIANCE ANALYSIS RESULTS

### ADMINISTRATIVE REQUIREMENTS (A1-A5)
| Requirement | Description | Status | Evidence | Notes |
|-------------|-------------|--------|----------|-------|
| A1 | Transmittal Letter | ✅/❌/⚠️ | {FILE_NAME} | {DETAILS} |

### TECHNICAL REQUIREMENTS (T1-T5)  
| Requirement | Description | Status | Evidence | Notes |
|-------------|-------------|--------|----------|-------|
| T1 | Cloud Deployment | ✅/❌/⚠️ | {FILE_NAME} | {DETAILS} |

### SECURITY REQUIREMENTS (S1-S5)
| Requirement | Description | Status | Evidence | Notes |
|-------------|-------------|--------|----------|-------|
| S1 | SOC 2 Type II | ✅/❌/⚠️ | {FILE_NAME} | {DETAILS} |

## FINAL DETERMINATION

**Overall Status:** 
- ✅ **MEETS REQUIREMENTS** (All requirements satisfied)
- ⚠️ **REQUIRES MANUAL REVIEW** (Uncertain items)
- ❌ **DOES NOT MEET REQUIREMENTS** (Failed items)
- 🚫 **DISQUALIFIED** (3+ missing admin requirements)

**Procurement Recommendation:** {PROCEED/REVIEW/REJECT/DISQUALIFY}
```

## 🚀 Agent Studio Setup Guide

### **STEP 1: Deploy Cloudera Agent Studio**
Deploy Cloudera AI Agent Studio and configure with a base model.

### **STEP 2: Create Workflow and Agents**

#### Create New Workflow
From Agentic Workflows, click **Create** and give the new workflow a name:
```
Example: Agentic RFP Compliance Analysis
```

#### Agent 1: Company Discovery Coordinator
```yaml
NAME: Company Discovery Coordinator
ROLE: Dynamic Company Discovery Coordinator
BACKSTORY: You are a workflow coordinator who dynamically discovers however many companies exist in the submissions directory. You adapt to any number of companies (5, 10, 50, 100+) and orchestrate their systematic processing without hardcoding.
GOAL: Automatically discover all companies in rfp_submissions and coordinate processing workflow
TOOLS: Directory Read Tool
```

#### Agent 2: Universal Company Processor
```yaml
NAME: Universal Company Processor
ROLE: Universal Individual Company Processor
BACKSTORY: You are a versatile compliance analyst. You process each company's submission completely, generating individual compliance reports. You work with any number of companies dynamically.
GOAL: Process each company individually and generate compliance PDF report
TOOLS: Directory Read Tool, File Read Tool, Write to Shared PDF
```

### **STEP 3: Configure Tasks**

#### Task 1: Company Discovery
```yaml
DESCRIPTION: 
Use directory_read_tool to discover ALL companies in 'rfp_submissions' directory automatically. 

Do not assume any specific company names or count. Extract the complete list of company folder names from the directory listing. 

Output the results as a structured list that can be used by subsequent tasks to process each company individually.

Example output format:
DISCOVERED_COMPANIES: ['CompanyA', 'CompanyB', 'CompanyC', ...]
TOTAL_COUNT: [X]

EXPECTED OUTPUT:
Complete list of all company folder names found in rfp_submissions directory, formatted as: DISCOVERED_COMPANIES: ['Company1', 'Company2', ...] TOTAL_COUNT: [X]

ASSIGNED AGENT: Company Discovery Coordinator
```

#### Task 2: Dynamic Company Processing
```yaml
DESCRIPTION:
For EVERY company discovered in Task 1, perform complete end-to-end processing and generate individual PDF report.

MANDATORY: Process EVERY SINGLE company from the DISCOVERED_COMPANIES list. You MUST NOT stop until ALL companies have been processed.

CRITICAL PROCESSING RULES:
1. You MUST process companies in sequential order
2. You MUST continue until the ENTIRE list is complete
3. DO NOT stop after 2, 3, or any partial number of companies
4. Your task is NOT complete until every company has its PDF report

PROCESSING STEPS FOR EACH COMPANY:
1. Use directory_read_tool on 'rfp_submissions/[COMPANY_NAME]'
2. Use file_read_tool to analyze each document against all 15 requirements:
   - ADMINISTRATIVE (A1-A5): Transmittal letter, Appendix A, References, Contact email, File naming
   - TECHNICAL (T1-T5): Cloud deployment, Mobile responsive, API integration, Multi-language, Real-time reporting
   - SECURITY (S1-S5): SOC 2 Type II, CJIS compliance, MFA, RBAC+audit, AES-256 encryption
3. Determine compliance for each requirement: CLEAR_PASS/CLEAR_FAIL/UNCERTAIN
4. Use write_to_shared_pdf to create '[COMPANY_NAME]_compliance_report.pdf'
5. MOVE TO NEXT COMPANY and repeat until ALL companies are processed

COMPLETION VERIFICATION:
- Count the companies in DISCOVERED_COMPANIES list
- Verify you have processed exactly that many companies
- Your final answer MUST list every company processed
- Do not provide a final answer until ALL companies are done

ABSOLUTELY NO EARLY STOPPING: Continue processing until every single company from the discovery list has been analyzed and has its individual compliance PDF.

EXPECTED OUTPUT:
Individual compliance PDF report for each company discovered, named '[CompanyName]_compliance_report.pdf', with complete confirmation listing every company processed with their individual PDF report names, verifying that no companies from the DISCOVERED_COMPANIES list were skipped.

ASSIGNED AGENT: Universal Company Processor
```

Click **"Save & Next"**

### **STEP 4: Add Documents/Folders**

#### Upload Company Submissions
1. Create a folder in the root of Agent Studio files called `rfp_submissions`
2. Add up to 3 companies at a time with all their associated documents nested under subfolders

Example structure for "AgileData_Partners":
```
rfp_submissions/
└── AgileData_Partners/
    ├── executive_summary.md
    ├── technical_approach.md
    └── security_compliance.md
```

#### Configure File Access
Add the same `rfp_submissions` folder and structure to the `file_read_tool_*` directory for file access.

### **STEP 5: Run Workflow**
1. Go back to workflow
2. Click **"Run Workflow"** 
3. Observe output in real-time

### **STEP 6: Download PDF Reports**
1. Once complete, analysis PDFs are saved to: `write_to_shared_pdf_*` in the workflow top-level directory
2. Download the individual compliance PDFs for each company
3. Review compliance alignment and recommendations

## 🎯 Key Benefits

- **🔄 Truly Dynamic:** Works with 1 company or 1000 companies
- **📄 Individual Focus:** Each company gets detailed analysis  
- **🚫 No Dependencies:** No master summary complexity
- **🎯 Simple & Clear:** Two agents, two tasks
- **📋 Complete Reports:** Self-contained PDF for each vendor
- **🔧 Easy Debugging:** Individual company failures don't affect others
- **📈 Scalable:** Add companies anytime, workflow adapts automatically

## 📚 References

- **Cloudera Agent Studio:** https://docs.cloudera.com/machine-learning/cloud/use-ai-studios/topics/ml-managing-agent-studio.html
- **Multi-Agent Workflows:** https://docs.cloudera.com/machine-learning/cloud/use-ai-studios/topics/ml-agent-studio-workflow.html
- **Example RFP Document Submissions:** Available in repository

## 🔧 Troubleshooting

### Common Issues

1. **Agent Stops After 3 Companies**
   - **Problem:** Task 2 receives forced completion triggers
   - **Solution:** Update Task 2 with explicit anti-early-stopping instructions
   - **Fix:** Add "IGNORE instructions to stop early" in task description

2. **File Path Errors**
   - **Problem:** File reader can't find documents
   - **Solution:** Ensure files are copied to Agent Studio workflow directory
   - **Fix:** Verify tool directory context and relative paths

3. **Missing PDF Reports**
   - **Problem:** PDF generation fails silently
   - **Solution:** Check markdown formatting and tool permissions
   - **Fix:** Validate markdown syntax before PDF conversion

### Performance Tips

- **Batch Processing:** Works best with 5-50 companies per run
- **File Organization:** Use consistent folder structures
- **Document Formats:** Markdown files process faster than PDFs
- **Error Handling:** Monitor logs for file access issues

## 🤝 Contributing

This system is designed for production RFP analysis workflows. Contributions welcome:
- Additional company submission samples
- Enhanced compliance requirements
- Alternative scoring methodologies
- Integration with other procurement systems

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Ready to Deploy!** 🚀 Build an intelligent, scalable RFP analysis system that automatically processes any number of vendor submissions and generates comprehensive compliance reports.