Policy Management System
1. Background
The traditional insurance industry is plagued by paperwork, slow processing times, and lack of transparency. Customers often struggle to understand their coverage, face delays in policy issuance, and find the claims process tedious and opaque. Insurers, on the other hand, face high operational costs due to manual verification and legacy data systems.
2. Challenge
Develop a robust Policy Management System that digitizes the entire lifecycle of an insurance policy. The system must allow customers to purchase and manage policies seamlessly, while providing insurers with tools to assess risk, calculate premiums, process claims, and handle renewals efficiently.

3. User Roles & Flow
Policyholder (Customer)
Browse & Compare: View available insurance products (Life, Health, Vehicle) and compare benefits.
Premium Calculator: Input details (age, vehicle type, coverage amount) to get an instant premium estimate.
Purchase: Fill out proposal forms, upload KYC documents, and pay online to generate a policy.
Dashboard: View active policies, download policy PDF certificates, and track renewal dates.
Claims: Initiate a claim by describing the incident and uploading proof (photos, reports).
Underwriter / Admin
Policy Approval: Reviews incoming applications and KYC documents.
Risk Assessment: Approves or rejects policies based on risk criteria.
Product Management: Creates new insurance plans, sets base premiums, and defines terms.
Analytics: Monitors total premiums collected, active policies, and claim ratios.
Claims Adjuster
Claim Verification: Reviews claim requests and attached evidence.
Action: Updates claim status (Under Review → Approved → Disbursed or Rejected).
Settlement: Triggers the payout process for valid claims.

4. Core Requirements
Functional
Dynamic Premium Engine: Algorithm to calculate premium based on variable inputs (e.g., Car Model + Year + IDV = Premium).
Document Generation: Auto-generate official Policy Certificates (PDF) containing unique Policy Numbers and QR codes upon successful payment.
Claims Workflow: A state-machine workflow for claims (Submitted -> Verified -> Approved/Rejected).
Renewal System: Automated email/SMS reminders 30 days before policy expiry with a direct payment link.
KYC Verification: Upload and storage of identity proofs (Aadhar/PAN/License).
Non-Functional
Security: Encryption of sensitive user data (PII) and secure payment gateway integration.
Audit Trail: Every action (policy creation, claim approval) must be logged for compliance.
Consistency: Relational integrity to ensure a claim cannot be filed for an expired or non-existent policy.

5. Technical Hints (Teams may choose their own stack)
Frontend: React or Angular (Enterprise standard).
Backend: Java (Spring Boot), C# (.NET), or Django (Python) for robust business logic.
Database: PostgreSQL or MySQL (Relational DB is mandatory for structured policy data).
File Storage: AWS S3 or Azure Blob Storage for KYC docs and Claim photos.
PDF Library: jspdf, iText, or ReportLab for generating policy documents.

6. Hackathon Deliverables
Working Prototype demonstrating:
Purchase Flow: Calc Premium → Pay → Auto-generate PDF Policy.
Customer Dashboard: View Policy → Click "File Claim".
Admin Flow: View Claim → Verify Evidence → Approve.
Database Schema: ER Diagram showing relationships between Users, Policies, Products, and Claims.
Premium Logic: Explanation of the formula used for the premium calculator.

7. Judging Criteria
Category
Weight
Business Logic (Premium calc & State management)
25%
Security & Integrity (Data protection)
20%
Workflow Completeness (Buy to Claim flow)
20%
User Experience (Form ease & Dashboard clarity)
20%
Document Automation (PDF generation quality)
15%


8. Outcome
A transparent, efficient, and secure platform that builds trust between the insurer and the insured by reducing administrative friction and speeding up critical services like issuance and claims settlement.

