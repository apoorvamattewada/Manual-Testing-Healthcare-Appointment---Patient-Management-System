# Test Plan - OpenMRS Healthcare System

## 1. Introduction

### 1.1 Purpose
This document describes the test plan for manual testing of the OpenMRS (Open Medical Record System) Healthcare Appointment & Patient Management System. The purpose is to ensure the system meets functional requirements, maintains data integrity, and provides a reliable user experience for healthcare providers.

### 1.2 Scope
This test plan covers manual functional testing of the OpenMRS demo environment, focusing on core healthcare management features including patient management, appointment scheduling, clinical visits, and system administration.

### 1.3 Document Conventions
- **Priority Levels:** P0 (Critical), P1 (High), P2 (Medium), P3 (Low)
- **Severity Levels:** Critical, High, Medium, Low
- **Test Status:** Pass, Fail, Blocked, Not Executed

---

## 2. Test Items

### 2.1 Application Under Test
- **Application Name:** OpenMRS Healthcare Management System
- **Version:** 2.7.6
- **Environment:** Demo Platform
- **URL:** https://demo.openmrs.org/openmrs/login.htm
- **Build Date:** August 29, 2025

### 2.2 Modules to be Tested
1. User Authentication & Authorization
2. Patient Management
3. Appointment Scheduling
4. Clinical Visits Management
5. System Administration

---

## 3. Features to be Tested

### 3.1 User Authentication & Authorization
- User login with valid/invalid credentials
- Session timeout and re-authentication
- Logout functionality
- Password security validations
- Role-based access control

### 3.2 Patient Management
- Patient registration with mandatory fields
- Duplicate patient check
- Patient search by identifier, name, demographics
- View patient demographics
- Edit patient information
- Patient merge functionality
- Patient record archiving

### 3.3 Appointment Scheduling
- Provider schedule creation
- Appointment type configuration
- New appointment booking
- Appointment search and filtering
- Appointment modification
- Appointment cancellation
- Calendar view functionality
- Conflict detection (double booking prevention)

### 3.4 Clinical Visits
- Start new visit
- Active visit management
- Visit documentation
- End visit workflow
- Visit history retrieval
- Retrospective visit creation

### 3.5 System Administration
- User account creation
- User role assignment
- Provider management
- Location setup
- System settings configuration

---

## 4. Features Not to be Tested

- Performance and load testing
- Security penetration testing
- API and backend services testing
- Database integrity and backup/recovery
- Third-party integrations
- Mobile application features
- Reporting and analytics modules (out of scope for this phase)
- Laboratory information system
- Pharmacy management system

---

## 5. Testing Approach

### 5.1 Test Strategy
- **Black Box Testing:** Focus on functional behavior without examining internal code
- **Exploratory Testing:** Ad-hoc testing to discover edge cases
- **Positive Testing:** Verify system works with valid inputs
- **Negative Testing:** Verify system handles invalid inputs gracefully
- **Boundary Value Testing:** Test limits and edge conditions

### 5.2 Test Levels
- **Functional Testing:** Verify features work as per requirements
- **Integration Testing:** Verify modules work together correctly
- **Regression Testing:** Ensure new changes don't break existing functionality
- **User Acceptance Testing (UAT):** Validate business requirements

### 5.3 Test Techniques
- Equivalence Partitioning
- Boundary Value Analysis
- Decision Table Testing
- State Transition Testing
- Use Case Testing

---

## 6. Test Environment

### 6.1 Hardware Requirements
- Computer with minimum 4GB RAM
- Stable internet connection (minimum 2 Mbps)
- Display resolution: 1366x768 or higher

### 6.2 Software Requirements
- **Browsers:** Google Chrome (latest), Mozilla Firefox (latest)
- **Operating System:** Windows 10/11, macOS, or Linux
- **Additional Tools:** Screenshot tools, Excel for test documentation

### 6.3 Test Data
- Demo environment comes with pre-loaded test data
- Test credentials: Username: `admin`, Password: `Admin123`
- Additional test data will be created during testing for specific scenarios

---

## 7. Entry and Exit Criteria

### 7.1 Entry Criteria
- Test environment is accessible and stable
- Test cases are reviewed and approved
- Test data is available
- Required access credentials are provided
- All prerequisite modules are available for testing

### 7.2 Exit Criteria
- 100% of planned test cases are executed
- 95% of test cases pass
- All critical and high-priority defects are resolved
- No open P0 or P1 severity defects
- Traceability matrix is complete
- Test summary report is prepared

---

## 8. Test Deliverables

### 8.1 Before Testing
- Test Plan document
- Test Cases spreadsheet
- Requirements Traceability Matrix

### 8.2 During Testing
- Test execution logs
- Defect reports
- Daily status updates

### 8.3 After Testing
- Test summary report
- Defect summary report
- Updated RTM with execution status
- Lessons learned document

---

## 9. Test Schedule

| Activity | Start Date | End Date | Duration |
|----------|-----------|----------|----------|
| Test Planning | Week 1, Day 1 | Week 1, Day 3 | 3 days |
| Test Case Design | Week 1, Day 4 | Week 2, Day 2 | 4 days |
| Test Environment Setup | Week 2, Day 3 | Week 2, Day 3 | 1 day |
| Test Execution - Cycle 1 | Week 2, Day 4 | Week 3, Day 3 | 5 days |
| Defect Retesting | Week 3, Day 4 | Week 3, Day 5 | 2 days |
| Test Execution - Cycle 2 | Week 4, Day 1 | Week 4, Day 3 | 3 days |
| Test Closure | Week 4, Day 4 | Week 4, Day 5 | 2 days |

**Total Duration:** 4 weeks

---

## 10. Resource Allocation

### 10.1 Roles and Responsibilities

| Role | Name | Responsibilities |
|------|------|------------------|
| Test Lead | TBD | Test planning, resource allocation, stakeholder communication |
| QA Engineer | Portfolio Owner | Test case design, execution, defect logging |
| Business Analyst | TBD | Requirement clarification, UAT support |
| Development Team | TBD | Defect fixing, test environment support |

---

## 11. Risk Management

### 11.1 Identified Risks

| Risk | Probability | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| Test environment unavailability | Medium | High | Use backup demo environment, coordinate maintenance windows |
| Incomplete requirements | Low | High | Regular communication with BA, requirement review sessions |
| Resource unavailability | Low | Medium | Cross-train team members, maintain documentation |
| Data loss in demo environment | Medium | Medium | Document test data, maintain data creation scripts |
| Browser compatibility issues | Low | Low | Test on multiple browsers, document browser versions |

---

## 12. Test Suspension and Resumption Criteria

### 12.1 Suspension Criteria
- Test environment is down for more than 4 hours
- More than 50% of test cases are blocked
- Critical defects preventing further testing
- Significant requirement changes requiring test case redesign

### 12.2 Resumption Criteria
- Test environment is restored and stable
- Blocking defects are resolved
- Updated requirements and test cases are available
- Management approval to resume testing

---

## 13. Defect Management

### 13.1 Defect Lifecycle
1. New
2. Assigned
3. In Progress
4. Fixed
5. Ready for Retest
6. Retest
7. Closed / Reopened

### 13.2 Defect Severity Definitions

- **Critical:** System crash, data loss, security breach, core functionality completely broken
- **High:** Major functionality not working, workaround exists but difficult
- **Medium:** Minor functionality issue, reasonable workaround available
- **Low:** Cosmetic issues, UI inconsistencies, minimal impact

### 13.3 Defect Priority Definitions

- **P0:** Must fix immediately, blocks testing
- **P1:** Must fix in current release
- **P2:** Should fix if time permits
- **P3:** Can be deferred to future release

---

## 14. Tools and Techniques

### 14.1 Test Management Tools
- Microsoft Excel for test case management
- Git/GitHub for version control
- Markdown for documentation

### 14.2 Defect Tracking
- Excel-based defect log with complete lifecycle tracking

### 14.3 Documentation Tools
- Markdown editors
- Screenshot tools (Snipping Tool, Snagit, or similar)

---

## 15. Approvals

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Test Lead | | | |
| Project Manager | | | |
| QA Manager | | | |

---

## 16. Test Metrics

The following metrics will be tracked and reported:

- **Test Execution Progress:** (Executed / Total) × 100
- **Test Pass Percentage:** (Passed / Executed) × 100
- **Defect Density:** Total Defects / Total Test Cases
- **Defect Distribution:** By severity and priority
- **Defect Closure Rate:** Closed Defects / Total Defects
- **Requirements Coverage:** Requirements with Test Cases / Total Requirements

---

## 17. Communication Plan

- **Daily:** Standup meetings (15 minutes)
- **Weekly:** Test status report to stakeholders
- **Bi-weekly:** Sprint review and retrospective
- **Ad-hoc:** Critical defect communication via email/chat

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | February 2026 | QA Engineer | Initial test plan creation |

---

**End of Test Plan Document**
