# OpenMRS Healthcare System - Manual Testing Project

## 📋 Project Overview

This repository contains comprehensive manual testing documentation for the **OpenMRS (Open Medical Record System)** - a Healthcare Appointment & Patient Management System. This project demonstrates end-to-end manual testing expertise including test planning, test case design, defect logging, and requirement traceability.

**Application Under Test (AUT):** OpenMRS Demo Platform  
**URL:** https://demo.openmrs.org/openmrs/login.htm  
**Test Credentials:**
- Username: `admin`
- Password: `Admin123`

---

## 🎯 Project Objectives

- Validate core functionalities of the OpenMRS Healthcare Management System
- Ensure patient data integrity and security
- Verify appointment scheduling workflows
- Test user authentication and authorization
- Document defects and track to resolution
- Establish traceability between requirements and test cases

---

## 📂 Project Structure

```
OpenMRS-Manual-Testing-Project/
│
├── README.md                          # Project overview and documentation
├── docs/
│   ├── Project-Overview.md            # Detailed project information
│   └── Testing-Strategy.md            # Testing approach and methodologies
│
├── test-plan/
│   └── Test-Plan.md                   # Comprehensive test plan document
│
├── test-cases/
│   └── Test-Cases.xlsx                # Detailed test cases with all scenarios
│
├── defects/
│   └── Defect-Report.xlsx             # Bug tracking and defect logs
│
├── rtm/
│   └── Requirements-Traceability-Matrix.xlsx  # RTM linking requirements to test cases
│
└── screenshots/
    └── README.md                      # Guide for screenshot organization
```

---

## 🔍 Testing Scope

### In-Scope Modules
1. **User Authentication & Authorization**
   - Login/Logout functionality
   - Session management
   - Role-based access control

2. **Patient Management**
   - Patient registration
   - Patient search and retrieval
   - Patient demographics update
   - Patient record viewing

3. **Appointment Scheduling**
   - Create new appointments
   - View appointment calendar
   - Modify existing appointments
   - Cancel appointments
   - Provider schedule management

4. **Clinical Visits**
   - Start visit
   - End visit
   - Visit details documentation

5. **System Administration**
   - User management
   - Location management
   - Provider management

### Out-of-Scope
- Performance testing
- Security penetration testing
- API testing
- Mobile application testing
- Integration with external systems
- Database testing

---

## 📊 Test Metrics

- **Total Test Cases:** 75+
- **Modules Covered:** 5
- **Test Case Types:**
  - Functional Testing
  - UI/UX Testing
  - Negative Testing
  - Boundary Value Testing
  - Integration Testing

---

## 🐛 Defect Management

Defects are logged with the following information:
- Defect ID
- Module
- Summary
- Description
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity (Critical, High, Medium, Low)
- Priority (P0, P1, P2, P3)
- Status
- Screenshots/Evidence

---

## 📈 Requirements Traceability Matrix (RTM)

The RTM ensures complete coverage by mapping:
- Requirement ID → Test Case ID
- Business Requirements → Test Scenarios
- Test Case Execution Status
- Defect Linkage

---

## 🛠️ Tools & Technologies

- **Test Management:** Manual Excel-based tracking
- **Defect Tracking:** Excel
- **Documentation:** Markdown, Excel
- **Browser Testing:** Chrome, Firefox (as applicable)
- **Version Control:** Git/GitHub

---

## 📝 Test Deliverables

1. ✅ Test Plan Document
2. ✅ Test Cases (Excel format)
3. ✅ Defect Reports
4. ✅ Requirements Traceability Matrix
5. ✅ Test Summary Report

---

## 🚀 How to Use This Repository

1. **Review Test Plan:** Start with `test-plan/Test-Plan.md` to understand the testing approach
2. **Explore Test Cases:** Open `test-cases/Test-Cases.xlsx` for detailed test scenarios
3. **Check Defects:** Review logged bugs in `defects/Defect-Report.xlsx`
4. **Verify Coverage:** Use `rtm/Requirements-Traceability-Matrix.xlsx` to ensure requirement coverage

---

## 👤 Tester Information

**Prepared By:** QA Engineer  
**Experience:** 2 years in Manual & Automation Testing  
**Specialization:** Healthcare Domain Testing  
**Date:** February 2026

---

## 📞 Contact & Feedback

For questions or suggestions regarding this testing project:
- Create an issue in this repository
- Review the documentation in the `docs/` folder

---

## 📄 License

This project is for educational and portfolio purposes.

---

## 🔗 Related Resources

- [OpenMRS Official Website](https://openmrs.org/)
- [OpenMRS Documentation](https://wiki.openmrs.org/)
- [OpenMRS Demo Environment](https://demo.openmrs.org/)

---

**Last Updated:** February 2026
