# PROG101_FinalProject_BIT1101FSEM1_Group4

1. Project Overview
HealthConnect SL is a proposed menu-driven programming-logic prototype that demonstrates how selected hospital coordination activities can be organised. The design focuses on patient registration, queue organisation, a sample admission-bed check, prescription-detail summaries and medicine-stock checks.
The project is developed as a Flowgorithm learning exercise. It demonstrates variables, input and output, sequence, selection, loops, functions, parameters and return values. It is not a completed hospital information system and must not be used to make clinical or operational decisions.
2. Project Objectives
•	Display a main menu so a user can select a hospital-related task.
•	Register a patient, collect basic details and generate a session-based patient ID.
•	Demonstrate High and Normal queue counters, with a separate immediate-attention message for Emergency cases.
•	Check a sample available-bed counter when admission has been recommended.
•	Collect prescription details and display an on-screen summary.
•	Compare selected medicine quantities with sample minimum-stock levels.
•	Apply core programming-logic concepts and identify improvements needed before real-world use.
3. System Requirements and Tools
The submitted project describes a Flowgorithm design. Use the following guidance when opening and reviewing the project:
•	A computer that can run Flowgorithm.
•	The HealthConnect SL Flowgorithm project file (the .fprg file, if supplied separately).
•	The project report and this README for reference.
•	No live hospital database, network connection or integration with DHIS2, eIDSR, mSupply or NMSA systems is included in this student prototype.
4. How to Open and Run the Prototype
1.	Install or open Flowgorithm on your computer.
2.	Open the HealthConnect SL Flowgorithm project file (.fprg). If you only have the report, obtain the actual Flowgorithm file from the project team; the report alone is not an executable programme.
3.	Review the main flowchart and the function flowcharts before running the programme.
4.	Use Flowgorithm's Run/Play control to start the programme.
5.	Read the menu displayed in the console/output area and enter the number for the task you want to test.
6.	Enter the requested demonstration information. Follow validation prompts if an entry is rejected.
7.	After a task finishes, return to the main menu and choose another task, or select Exit and confirm when prompted.
5. Main Menu Guide
Choice	Module	What it is intended to do
1	Register Patient	Collect patient details, generate an ID and obtain a priority result through the triage workflow.
2	Hospital Coordination	Ask whether admission was recommended and check the sample bed count.
3	Prescription Management	Collect medicine name, dosage, instructions and quantity, then display a summary.
4	Check Medicine Stock	Select Paracetamol, Amoxicillin or Ibuprofen and compare its quantity with the sample minimum.
5	Stock Management	Planned function: add received stock or issue stock after validation. It is not confirmed complete in the report.
6	Exit	Ask for confirmation before ending the menu loop.
6. Demonstration Data
The report uses sample values for demonstration. These are not live hospital records, verified pharmacy quantities or real bed availability.
Medicine	Sample quantity	Minimum quantity
Paracetamol	120	30
Amoxicillin	15	20
Ibuprofen	65	15
The example bed counter starts at 30. A generated patient ID begins with HCSL (for example, HCSL1). Counters and values are held for the current programme run only.
7. Functional Modules
Main — Initialises demonstration variables, displays the menu, receives the user's selection and controls the menu loop.
PatientRegistration — Collects patient details and starts the priority workflow; returns a priority value in the design.
PatientTriage — Intended for a nurse or qualified staff member to assess the patient's condition and assign Emergency, High or Normal priority.
HospitalCoordination — Checks the sample bed counter when admission is recommended and returns the updated count.
PrescriptionManagement — Collects prescription details, validates that quantity is greater than zero and displays a summary.
CheckMedicineStock — Compares a medicine's available quantity with zero and its minimum-stock level.
StockManagement — Planned module for adding received stock or issuing stock; completion and testing are still required.
8. Suggested Testing Checklist
☐ Start the programme and confirm that all six menu choices are displayed.
☐ Enter an invalid menu choice and check that an error message appears and the menu continues.
☐ Register a demonstration patient and confirm that a patient ID is generated.
☐ Check that High and Normal cases update their respective counters, while Emergency cases receive an immediate-attention message and are not placed in an ordinary queue.
☐ Test admission when the sample bed count is above zero and when it is zero.
☐ Enter a prescription quantity of zero or less and confirm that the programme requests a valid positive quantity.
☐ Check each sample medicine and confirm the expected status: Paracetamol—Stock Available; Amoxicillin—Low Stock; Ibuprofen—Stock Available.
☐ Test Exit with both a NO response and a YES response.
☐ Do not mark Choice 5 as working until its logic has been implemented, validated and tested.
9. Important Safety, Privacy and Scope Notes
•	Use fictional demonstration information only. Do not enter real patient names, contact details, addresses, diagnoses or other personal health information.
•	The prototype does not store information permanently. Data held in variables is lost when the programme ends.
•	The prototype does not diagnose, treat, triage patients safely or replace assessment by qualified healthcare professionals.
•	A self-reported urgent-problem response must not be used by itself to assign a clinical priority. The triage workflow requires review and approval by qualified clinical staff.
•	The sample bed counter does not represent real wards, bed types, occupancy, discharges or live availability.
•	Prescription details are displayed only. The prototype does not verify a prescriber or authorise a prescription.
•	Stock quantities are sample values and are not connected to a real pharmacy inventory.
•	Do not publish patient records in a public GitHub repository. A real system would require authentication, role-based access, secure storage, backups, data minimisation and incident-handling procedures.
10. Known Limitations and Future Improvements
Current limitation	Possible improvement
No permanent database	Design secure database storage, authorised access and backups.
Simplified triage flow	Use a workflow reviewed and approved by qualified clinical staff.
One general bed counter	Develop ward-specific bed records and authorised updates.
Simplified prescription handling	Add authorised prescriber verification and pharmacy checks after appropriate review.
No physical printing	Add secure printing or export only if approved and required.
Simplified medicine stock	Add batch numbers, expiry dates, receipts, issues, adjustments and audit history.
No national-platform connection	Assess interoperability and obtain approval before any integration.
Stock Management not yet completed	Implement and test positive-quantity validation and prevent issuing more stock than is available.
11. Project Context and SDG Alignment
The project is framed around selected administrative and medicine-information activities relevant to district hospitals in Sierra Leone. It recognises that paper records and digital health reporting systems can both form part of the country's healthcare information environment.
•	SDG 3 — Good Health and Well-being: the project explores support processes related to healthcare delivery.
•	SDG 9 — Industry, Innovation and Infrastructure: it applies digital design and programming logic to a local challenge.
•	SDG 10 — Reduced Inequalities: a carefully designed future system could support more consistent administrative processes, although software alone cannot remove wider access barriers.
HealthConnect SL is a student prototype. It is not certified or recognised as a Digital Public Good. Any future public release would need an appropriate open-source licence, documentation, security and privacy review, stakeholder involvement, testing and approval from relevant health authorities.
12. Team and Project Details
Course: PROG101 — Principles of Programming Logic and Design
Class: BIT110F
Institution: Limkokwing University of Creative Technology, Sierra Leone
Lecturer: Mr. Julius Laggah
Project title: Designing Digital Solutions for Hospitals in Sierra Leone
Project team: Ansu Tucker; Karl Abban; Princess Quincy-Tucker; Reginald Gibson; Saffa Ngegba
Due date stated in report: Monday 7 December 2026
13. Repository Guidance
If the team publishes the project on GitHub, a suggested repository structure is:
HealthConnect-SL/
├── README.docx
├── README.md                 (optional web-friendly version)
├── flowgorithm/
│   └── HealthConnectSL.fprg
├── diagrams/
│   └── flowcharts and screenshots
└── docs/
    └── PROG101 project report
Only include files that actually exist in the repository. Keep personal patient information out of the repository. Add a licence file only after the team has selected an appropriate licence.
14. Quick Reference
Open the .fprg file in Flowgorithm → Run the programme → choose a menu option → enter fictional test data → review the displayed result → return to the menu or confirm Exit.
