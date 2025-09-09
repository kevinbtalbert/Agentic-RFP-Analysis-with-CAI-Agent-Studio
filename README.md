# Agentic RFP Analysis with Cloudera Agent Studio

This repository contains a comprehensive RFP (Request for Proposal) analysis system built using Cloudera Agent Studio. The system automatically analyzes vendor submissions for compliance with government procurement requirements and generates individual compliance reports for each company.

## 📋 Project Overview

**Scenario:** Riverside County Department of Public Services seeks a Customer Relationship Management (CRM) system to modernize citizen engagement and streamline service delivery.

**Objective:** Build a fully automated agentic workflow that dynamically processes any number of RFP submissions, analyzes them against 15 specific compliance requirements, and generates individual PDF compliance reports for each vendor.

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

## 🤖 Agentic Workflow Architecture

### Agent Studio Implementation

The workflow uses **Cloudera Agent Studio** with a dynamic, scalable architecture:

#### **Agent 1: Company Discovery Coordinator**
```yaml
Role: "Dynamic Company Discovery Coordinator"
Goal: "Automatically discover all companies in rfp_submissions directory"
Backstory: "You discover however many companies exist without assumptions about count."
Tools: [directory_read_tool]
```

#### **Agent 2: Universal Company Processor**
```yaml
Role: "Universal Individual Company Processor"  
Goal: "Process each company individually and generate compliance PDF report"
Backstory: "You process each company's submission completely, generating individual compliance reports. You work with any number of companies dynamically."
Tools: [directory_read_tool, file_read_tool, write_to_shared_pdf]
```

### Task Structure

#### **Task 1: Dynamic Company Discovery**
```yaml
Description: "Use directory_read_tool to discover ALL companies in 'rfp_submissions' directory automatically. Do not assume any specific count or names."

Expected Output: "Complete list of all company folder names found, formatted as: DISCOVERED_COMPANIES: ['Company1', 'Company2', ...] TOTAL_COUNT: [X]"
```

#### **Task 2: Dynamic Company Processing**
```yaml
Description: "For EVERY company from DISCOVERED_COMPANIES, process completely:

DYNAMIC PROCESSING RULES:
1. Extract complete list from Task 1's DISCOVERED_COMPANIES output
2. Count companies dynamically (could be 5, 10, 50, 100+)
3. Process EVERY company until none remain

FOR EACH company_name IN DISCOVERED_COMPANIES:
1. Use directory_read_tool on 'rfp_submissions/{company_name}'
2. Use file_read_tool to analyze documents against 15 requirements
3. Use write_to_shared_pdf to create '{company_name}_compliance_report.pdf'
4. Continue to next company

COMPLETION VERIFICATION:
- Track processed_count vs total_count
- Only complete when: processed_count == total_count"

Expected Output: "Individual compliance PDF for each company: '{CompanyName}_compliance_report.pdf'"
```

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

## 🚀 Quick Start Guide

### 1. Environment Setup
- Access **Cloudera Agent Studio**
- Import the three tools: `directory_read_tool`, `file_read_tool`, `write_to_shared_pdf`
- Ensure file paths are correctly configured for your workflow

### 2. Agent Configuration
Create two agents with the specifications above:
- **Agent 1:** Company Discovery (with directory_read_tool)
- **Agent 2:** Company Processor (with all three tools)

### 3. Task Configuration  
Create two tasks:
- **Task 1:** Dynamic company discovery
- **Task 2:** Complete processing with dynamic company list

### 4. Adding Companies
Simply add new company folders to `rfp_submissions/` directory:
```
rfp_submissions/
├── Your_New_Company/
│   ├── executive_summary.md
│   ├── technical_approach.md
│   └── security_compliance.md
└── Another_Company/
    └── proposal.md
```

### 5. Execution
Run the workflow - it will automatically:
- Discover all companies (regardless of count)
- Process each company individually
- Generate individual PDF reports
- Handle any number of companies dynamically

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