# **Software Requirements Specification for Clinic Management System**  
Prepared by Sk. Saad Bin Azad Siam, Tahiatun Nasa Taha, Sumayya Mehjabin Tajin, Tasnia Hossain, Mehedi Hassan Roktim
July 2025


# **Chapter-1**
# Introduction
## 1.1 Purpose
The purpose of this Software Requirements Specification (SRS) document is to provide a comprehensive overview of the requirements for the Clinic Management System. This system is intended to streamline the operations of a clinic by digitizing and automating core functions such as patient registration, appointment scheduling, medical record keeping, doctor availability management, billing, and prescription handling. It will serve as a single platform that improves the efficiency of clinic staff, enhances the patient experience, and ensures secure and accessible data storage.
This document serves as a reference point for all stakeholders involved in the development process. It clearly outlines the functional and non-functional requirements and sets the foundation for system design, implementation, testing, and future maintenance. The objective is to ensure that all parties have a shared understanding of what the system will do and how it will perform.

## 1.2 Intended Audience
This document is intended for the following stakeholders:<br>
•	Clinic Administrator: To oversee the clinic’s operations, manage staff access, monitor system usage, and generate reports.

•	Doctors: To view and manage patient medical histories, prescribe treatments, and track appointment schedules.

•	Receptionists: To register patients, update profiles, manage appointment bookings, and handle front-desk activities.

•	Software Developers: To use the defined requirements as a blueprint for designing, developing, and deploying the system.

•	Quality Assurance (QA) and Test Engineers: To validate that the implemented system meets the outlined requirements through structured testing.

•	IT Support & Maintenance Team: To refer to this document when troubleshooting, updating, or scaling the system.

## 1.3 Intended Use
In the previous section, we described the target audience for this Software Requirements Specification (SRS). This section explains how each group of stakeholders will use the SRS during the Clinic Management System development, testing, and deployment process.
### 1.3.1 Administrators
•	Administrators will use the SRS to understand the basic functions of the system. This includes managing clinic resources such as consultation rooms and users like physicians, receptionists, and patients.

•	This document will help them set up and enforce clinic policies and procedures in the system.
### 1.3.2 Business Analysts (BAs)
•	BAs will check out the SRS to figure out what the clinic needs and turn that into simple tasks for the developers.

•	The document gives them the idea on how the clinic works, like how patients sign up, how appointments are made, and how staff are scheduled. This helps them plan things out better.
### 1.3.3 Project Managers (PMs)
•	Project managers will use this document to figure out what needs to be done, when it needs to be done, and how long it will take.

•	The SRS makes sure the project matches what the clinic actually needs and that everything works right, from managing patients to prescription handling.
### 1.3.4 Developers
•	Developers will use this SRS to build all the features. This includes stuff like login, when doctors are free, patient records, and booking appointments.
•	The document has clear instructions and rules that guide both the behind-the-scenes coding and the stuff users see.
### 1.3.5 QA/QC Engineers
•	The QA/QC engineers will read this document to figure out how to test the system.

•	They'll write up test plans and make sure everything works right, including scheduling, consultation room assignments, and daily reports.

1.3.6 Users (Doctors, Receptionists)
•	The main people using this system will be doctors and receptionists.

•	Their daily tasks like checking availability, reviewing patient history, or scheduling consultations are in line with the system's design. This ensures the system meets their needs.
### 1.3.7 Stakeholders (Clinic Management, IT Department)
•	Stakeholders will use this document to see if the system fits the clinic's plans for going digital.

•	It shows what the system does, its benefits, and how it improves operations so they can decide whether to implement it clinic-wide.
### 1.3.8 Testers
•	Testers will use this document to verify the system works right. They'll check stuff like access control, report generation, and response times to make sure they're good enough.

•	This document guides their testing, both manual and automated.

## 1.4 Product Scope
The Clinic Management System is a comprehensive digital solution designed to streamline and automate the operations of clinics and healthcare practices. It supports various user groups (including patients, doctors, staff, and administrators) by offering an integrated platform for managing clinical, administrative, and financial tasks efficiently.
### 1.4.1 Purpose
The purpose of the Clinic Management System is to improve the quality and efficiency of healthcare services by digitizing clinic operations. It reduces paperwork, minimizes manual errors, enhances coordination, facilitates faster reservations, and ensures faster access to medical data for timely decision-making.

### 1.4.2 Benefits and Objectives
•	Improved Patient Care: Enables faster access to patient history, treatment plans, and diagnostic results, supporting better clinical decisions.

•	Efficient Appointment Management: Streamlines scheduling and reduces waiting times through an organized appointment system.

•	Paperless Operations: Minimizes manual recordkeeping by digitizing all key processes like billing, prescriptions, lab reports, and consultations.

•	Secure Data Handling: Protects patient and clinic data through secure authentication and role-based access.

•	Resource Optimization: Helps manage clinic resources such as consultation rooms, staff schedules, and equipment more effectively.

•	Financial Management: Simplifies billing, invoicing, insurance claims, and other financial processes.

•	Easy Access to Specialized Care: The system allows patients to view doctors by clearly defined categories such as Orthopedic, Dermatology (Skincare), Cardiology (Heart), Nephrology (Kidney), Dentistry, General Medicine, and more. This organized display helps patients quickly find the right specialist based on their medical needs, reducing confusion and improving appointment accuracy.

### 1.4.3 Alignment with Healthcare Goals
This system supports modern healthcare goals by making clinic work more digital, keeping patient data safe and organized, and making clinic operations clearer. It helps the clinic give faster, more accurate, and patient-focused care.

### 1.4.4 Relation to Organizational Strategy
By implementing this system, we aim to reduce the complexity and inefficiencies often found in clinic operations. The Clinic Management System facilitates smooth communication between patients and clinic personnel, ensuring faster service delivery. Additionally, it helps standardize and streamline the daily tasks of clinic staff, improving workflow, accountability, and overall service quality.





# Chapter 2
## Overall Description

## 2.1 User Classes and Characteristics
The Clinic Management System supports multiple user classes, each with distinct roles and responsibilities. These include Patients, Doctors, Clinic Staff, and Administrators. Tailoring system features to these user groups ensures efficient, secure, and user-friendly operations across all clinic services.

### 2.1.1 User Class: Patients
Characteristics:

•	Register and manage personal accounts with basic health and contact information.

•	Search for available doctors or departments and schedule appointments.

•	View appointment history, prescriptions, diagnoses, and medical reports.

•	Communicate with healthcare providers for follow-ups or inquiries.

•	Receive alerts or notifications for upcoming appointments, lab tests, or vaccinations.

•	Make online payments for services and access billing history.

### 2.1.2 User Class: Doctors
Characteristics:

•	Access and manage their schedules, appointments, and patient queues.

•	View and update patient records, including diagnoses, prescriptions, and test results.

•	Order laboratory tests or refer patients to specialists as needed.

•	Communicate with patients for consultations or follow-ups.

•	Generate and manage digital prescriptions and treatment plans.

•	Collaborate with other medical staff for coordinated care.

### 2.1.3 User Class: Clinic Staff (Receptionists, Lab Technicians, etc.)
Characteristics:

•	Manage front-desk tasks such as patient registration, appointment booking, and inquiries.

•	Support doctors by updating patient vitals and maintaining pre-consultation records.

•	Handle laboratory operations including sample tracking and uploading test results.

•	Coordinate consultation room assignments and admission/discharge processes.

•	Ensure that patient flow and service delivery are smooth and efficient.

### 2.1.4 User Class: Administrators
Characteristics:

•	Have full access to all modules and user data within the system.

•	Manage system-wide settings including user roles, permissions, and access controls.

•	Monitor overall clinic operations, track performance, and generate analytical reports.

•	Manage the security protocols and clinic policies.

•	Handle user account management, issue resolution, and resource allocation.

•	Oversee billing, financial transactions, and insurance claim processing.


By addressing the specific needs of each user group, the Clinic Management System ensures streamlined workflows, enhanced patient care, and secure administration across the institution.
## 2.2 User Needs
This section of the Software Requirements Specification (SRS) outlines the specific needs and expectations of the primary end-users of the Clinic Management System, including patients, doctors, receptionists, administrative staff, and system administrators.

### 2.2.1 Patients
•	Appointment Booking: Patients require an easy-to-use interface for scheduling, modifying, and canceling appointments with doctors, with visibility into available time slots.

•	Medical Record Access: Patients need secure access to their medical history, prescriptions, lab reports, and previous visit summaries.

•	Billing and Payment: A clear and secure payment interface is essential for managing invoices, insurance claims, and payment status.

•	Communication: Patients should be able to communicate with doctors or clinic staff regarding appointments, test results, and other inquiries.

•	Mobile Responsiveness: The system interface must be responsive and accessible on mobile devices for ease of use.
### 2.2.2 Doctors
•	Patient Record Management: Doctors need access to up-to-date patient records to review history, input diagnoses, prescribe treatments, and schedule follow-ups.

•	Appointment Management: Doctors require tools to view, approve, or reschedule appointments and manage their daily consultation schedules.

•	Communication: Doctors should be able to communicate with patients or clinic staff for clarifications, emergency notices, or follow-ups.

•	Report Generation: The ability to generate and review test results, consultation summaries, and treatment plans is essential.
### 2.2.3 Receptionists and Support Staff
•	Task Management: Receptionists need access to appointment queues, doctor schedules, and patient check-in details to manage daily responsibilities.

•	Emergency Alerts: Support staff require prompt notifications for critical situations like urgent consultations or walk-ins.

•	Resource Tracking: Access to consultation room status, doctor availability, and inventory of medical supplies.
### 2.2.4 Administrative Staff
•	User Registration and Management: Staff must be able to register new patients, update user data, and verify identity and documentation.

•	Billing and Insurance: Admins require features for generating bills, verifying insurance claims, and tracking financial records.

•	Report and Data Management: The ability to generate reports related to patient visits, consultation records, financial summaries, and system usage.

### 2.2.5 General User Needs
•	User Authentication and Authorization: A secure and role-based authentication system is necessary to ensure data protection and proper access control.

•	Accessibility and Usability: The system should be intuitive and accessible for users with varying technical skills, ensuring ease of use for all stakeholders.

•	Notifications: All users should receive timely alerts and updates for appointments, medical test results, consultation status, and billing information.
•	Mobile Responsiveness: The system should be mobile-friendly to support access and functionality across a range of devices.

## 2.3 Operating Environment

### 2.3.1 System Requirements
•	The system can be used on basic computers commonly available to students and institutions.

•	No special hardware is needed.

•	It works well in both online and offline (localhost) modes.
### 2.3.2 Operating System Compatibility
•	The system is compatible with major operating systems like Windows, macOS, and Linux.

•	It can also be accessed from modern mobile phones through a web browser.
### 2.3.3 Software Environment
•	The backend of the system is built using commonly used web development tools.

•	The front end works on any modern web browser.

•	The database used supports common relational data storage.
### 2.3.4 Network and Hosting
•	The system can run locally without an internet connection for development and demo.

•	For online use, it needs a stable internet connection and can be hosted on any basic web server or cloud platform.

### 2.3.5 Hardware Platform
•	Desktops: Intel Core i5 processor or equivalent, 8GB RAM, 256GB SSD or higher

•	Laptops: Intel Core i3 processor or equivalent, 4GB RAM, 128GB SSD or higher

•	Mobile: TBA
### 2.3.6 Integration and APIs
•	The system supports integration with other clinic modules like lab reports or pharmacy using standard APIs.

•	Data is exchanged in a format that makes it easy to connect with external systems if needed in the future.
### 2.3.7 Security Considerations

•	Users must log in to access their roles (e.g., doctor, admin, patient).

•	Basic protections are added to keep user data secure.

•	Only authorized users can access sensitive information in the system.

## 2.4 Constraints

### 2.4.1 Technical Constraints
•	We’ve chosen to work with beginner-friendly frameworks like Flask or Django because they’re easy to learn, well-documented, and perfect for a student project like ours.

•	The system will include secure login and role-based access, so different users (like doctors or admins) can only access the parts of the system they’re meant to see.

•	We’re also keeping the future in mind—our design will allow the system to grow and adapt if more users, departments, or features are added later.

### 2.4.2 Time Constraints
•	Since this is a semester-long project, we have to follow a tight schedule set by the university, with deadlines for things like the SRS, SDS, coding, and final presentation.

•	That means all features need to be built, tested, and polished within a few months, so we must plan carefully and avoid delays.

•	There’s not much time for long testing phases, so we’ll be doing quick rounds of testing and fixing throughout the development process.

### 2.4.3 Budget Constraints
•	We don’t have any funding for this project, so we’ll be sticking to free tools and technologies that are accessible to students.

•	For hosting, we’ll rely on platforms that offer free tiers, like GitHub Pages or Render.

•	We won’t be using any paid APIs or services unless they come with a free version that meets our needs.

### 2.4.4 Regulatory and Compliance Constraints
•	Even though we’re not working with real patient data, we’ll treat our mock clinic data with care, following basic privacy principles.

•	The system will have user roles so that sensitive features are only accessible to authorized users, just like in a real clinic.

•	Overall, the project will reflect a strong awareness of data privacy and responsible system design, even in a simulated setup.

### 2.4.5 Resource Constraints
•	Our team members are full-time students with limited availability, juggling classes, assignments, and sometimes part-time jobs.

•	We’ll be developing everything on personal laptops, using freely available tools—there’s no fancy hardware or professional setup.

•	And since we don’t have dedicated testers or access to real clinic systems, we’ll be doing all the testing manually, using sample data we create ourselves.



## 2.5 Assumptions
The Software Requirements Specification assumes that all stakeholders, including patients, healthcare professionals, and administrative personnel, will actively engage with the Clinic Management System for routine tasks and data management. These assumptions provide the foundation for system design, development, and deployment.
### 2.5.1 User Participation
It assumes that users, including patients, doctors, receptionists, and staff, will interact with the system to perform their duties, such as registration, scheduling, treatment input, and billing.
### 2.5.2 User Proficiency
It assumes that users have a basic understanding of computer and mobile systems, allowing them to operate the system with minimal training.
### 2.5.3 Administrator Authority
It assumes that clinic administrators possess the required permissions, technical skills, and organizational authority to manage system access, monitor operations, and make necessary configuration changes.
### 2.5.4 Network and System Availability
It assumes that users will have stable access to the internet or clinic intranet, and that the system will run on reliable hardware to reduce downtime.
### 2.5.5 Stakeholder Collaboration
It assumes effective communication and collaboration among developers, testers, clinic staff, and stakeholders to ensure thorough requirement gathering, testing, and ongoing feedback.
### 2.5.6 Document Accessibility
It assumes that all relevant users and stakeholders can access this SRS document, which is written in language that is clear to both technical and non-technical audiences.

 
# Chapter 3
# Requirements

## 3.1 Functional Requirements
### 3.1.1 Registration (via Phone Number or Email)
As a user, I want to register on the platform using my phone number or email. I want to fill out a registration form that includes my username, password, address, phone number, and email.

**Success Criteria**

•	After successful registration, a pop-up message will appear stating: “Registration successful.”

•	The user will receive a confirmation email within 24 hours.

**Failure Criteria**

•	If any required fields are left incomplete, registration will be denied.

•	A pop-up message will appear stating: “Registration unsuccessful. Please fill in all required fields.”

### 3.1.2 User Authentication (Login)

As a user, I want to securely log in to access the platform and its features.

**Success Criteria**

•	If a valid user ID or phone number is provided along with the correct password, the user will be granted access to the homepage.

•	All types of users (patients, doctors, staff, admins) must successfully complete this login step.

**Failure Criteria**

•	If an invalid phone number, user ID, or password is entered, login will be denied.

•	A pop-up message will appear stating: “Invalid login credentials.”
### 3.1.3 Doctors Availability Check
As a registered user (Patient), I want to check doctor availability and schedule appointments, so that I can book consultations based on available time slots.


Success Criteria

•	Viewing available doctors given that I am logged in, when I access the "Doctors" section, then I see a list of doctors with their specialities and availability.

•	Scheduling an appointment given that I choose a doctor and time, when I confirm the appointment and complete payment (if applicable), then I receive a confirmation message with appointment details.

•	Doctor confirmation given that the booking is successful, when the doctor confirms availability, then I receive a reminder prior to the appointment.


Failure Criteria

•	If the selected slot is already booked, user is prompted to choose another.

•	If payment fails, appointment is not booked.

### 3.1.4 Doctor’s Availability Check (by stuff)
   As a receptionist, I want to check a doctor's availability in the system.<br> So that I can schedule appointments only during their available time slots.


Success Criteria

•	System displays available doctors with their time slots.

•	Receptionist selects a date → system shows matching availability.

•	If a doctor is available, time slots are shown as selectable.

•	Availability updates in real-time after appointments are booked.

Failure Criteria

•	No doctor found for selected date/time → system shows "No availability."

•	System fails to load schedule → error message is shown.

•	Invalid input (e.g., past date) → system blocks with warning.

•	System error or network issue → shows error message.

### 3.1.5 Room Allotment
As clinic staff or an admin, I want to allot rooms (general, cabin, ICU, etc.) to admitted patients efficiently, based on availability and patient requirements.

Success Criteria

•	Upon selecting a patient and an available room, the system will confirm the allotment and display a success message: “Room allotted successfully.”

•	The room status will update to "Occupied" in real-time.

•	The patient’s profile will be updated with the allotted room number and type.

•	Allotment history will be logged for administrative tracking.

Failure Criteria

•	If no rooms of the selected type are available, the system will show: “Room not available. Please try another type.”

•	If an attempt is made to allot multiple rooms to one patient simultaneously, the system will prevent the action and display a warning.

### 3.1.6 Lab test
As a Registered user (Patient) I want to book a lab test from the platform so that I can conveniently schedule and receive medical diagnostics from certified labs.

Success Criteria

•	Selecting a Lab Test given that I am logged into the platform, when I navigate to the lab test section, then I can browse a list of available tests with details like price, duration, and sample type.

•	Booking a Lab Test given that I select a lab test, when I enter my preferred date, time, and location, then I can submit a booking request.

•	Confirmation given that I submitted a booking request, when the form submitted successfully, then I receive a confirmation message and the lab receives the test request.


Failure Criteria

•	If required information is missing, an error message is shown.

### 3.1.7 Payment
As a user, I want to pay all medical-related fees (e.g., check-up charges, cabin fees) online through the platform.


Success Criteria

•	The system must ensure 100% payment security during and after the transaction.

•	Upon successful payment, a pop-up message will appear stating: “Payment successful.”

•	The user will receive a payment details notification within 24 hours.

Failure Criteria

•	Payments cannot be processed if the user has insufficient balance.

•	If a transaction fails, the amount will be automatically refunded to the user’s account within 2 business days.

### 3.1.8 Feedback or Complaint Submission
As a registered user (Patient), I want to submit feedback or complaints about services or products, so that I can report issues or share suggestions for improvement.


Success Criteria 

•	Accessing feedback form given that I am logged in, when I go to the "Feedback & Complaints" section, then I see a form to submit my message, category (e.g. complaint, suggestion), and optional screenshot.

•	Submitting feedback given that I fill out the form, when I click "Submit", then my message is sent to the support/admin team and I receive an acknowledgment.

•	Admin review given that a complaint is submitted, when an admin reviews it, then I receive a notification regarding action taken or further queries if needed.


Failure Criteria

•	If form is incomplete, system prompts for missing information. 

•	If submission fails due to network, an error message appears.

### 3.1.9 Search Patient
As an authorized user (e.g., doctor, staff or admin), I want to search for patient records quickly and accurately.

Success Criteria

•	When valid search input (e.g., patient ID, name, or phone number) is entered, the system displays the relevant patient profile.

•	The search results include key details like patient name, age, gender, medical history, appointment records, and admission status.

•	The search response time must be less than 3 seconds.

Failure Criteria

•	If invalid or empty input is provided, the system will display a message: “No patient found.”
Unauthorized users attempting to access patient records will receive an access denied notification.

### 3.1.10 Add patient
As a hospital employe, a patients want to admitted hospital because of his/her operation or another treatment.

Success Criteria 

•	After Admitted system sends a confirmation messages via phone number or Email

Failure Criteria

•	If a patient is not admitted due to seat unavailability, the system sends the expected admission date when a seat will be available.


### 3.1.11 Remove Patient
As a hospital employee, I want to check the payment status to verify whether the patient has been released or not.

Success Criteria

•	If the payment is cleared, the patient is released and the system sends a payment slip.

Failure Criteria

•	If the payment is not completed, the system sends a message before release requesting the patient to complete the payment.

### 3.1.12 Nurse Assignment Module
As an admin, I want to assign nurses to patients, So that each patient has proper nursing care assigned and the workload is balanced.

Success Criteria

•	System provides a form/dropdown to select available nurses and patients.

•	Admin selects both nurse and patient, then submits the assignment.

•	Assignment is saved and displayed under both nurse and patient profiles.

•	Confirmation message: e.g. "Nurse assigned successfully."

Failure Criteria 

•	No nurse or patient selected – system shows: e.g. “Please select both nurse and patient."

•	Selected nurse exceeds the patient limit – the system shows error or warning.

•	Nurse already assigned to the same patient – the system shows warning. 

•	System/database error – shows: e.g. "Assignment failed. Please try again."

### 3.1.13 Doctor’s Add
As an admin,
I want to add a new doctor’s information into the system,
So that the doctor can be assigned to patients and appear in the appointment scheduling module.

Success Criteria

•	System provides a form to input doctor details (name, specialization, contact, etc.).

•	Admin submits valid information.

•	Doctor is added successfully and appears in the doctor list.

•	Confirmation message is shown.

Failure Criteria

•	Required fields are empty → system shows validation error.

•	Duplicate email/username → system blocks entry with warning.

•	Invalid input format (e.g., phone/email) → system displays format error.

•	System error or network issue → shows error message.

### 3.1.14 Daily/Monthly Reports Check
As an admin, I want to generate and view daily and monthly hospital activity reports,
So that I can track performance and make informed decisions.

Success Criteria

•	System provides options to select a time range (daily or monthly).

•	Admin selects a valid date/month and submits the request.

•	System retrieves and displays patients (e.g. admissions, discharges, appointments, and operations.)

•	Confirmation message: "Report generated successfully."

Failure Criteria

•	No date/month selected – system shows validation error.

•	No records found – system shows error or warning.

•	Database/system error – system shows error or warning.

•	Unauthorized user access – system shows: e.g. "Access denied."
 


## 3.2 Non-Functional Requirements
 ### 3.2.1 Performance Requirements
•	Response Time: The system should respond to user actions, such as login, patient search, and room allotment, within 2 seconds in normal operating conditions. This ensures a smooth user experience.

•	Scalability: The system must handle a 30% increase in concurrent users during peak hours, especially in emergencies, without a significant drop in performance.

•	Throughput: The system should support at least 200 transactions per minute, including registrations, patient record updates, payments, and allotments, under typical load conditions.

### 3.2.2 Safety Requirements  
•	Patient Data Protection: The system must protect the confidentiality, integrity, and availability of sensitive patient data, including medical records and personal information, by enforcing strict data protection protocols.

•	Disaster Recovery: Regular automatic backups must be maintained. The system should have disaster recovery capabilities to restore operations within 6 hours of a major system failure.

### 3.2.3 Software Quality Attributes  
•	Usability: The system should have a clean and user-friendly interface that caters to both technical and non-technical staff. At least 90% of users should report ease of use in feedback surveys.

•	Reliability: The system should maintain at least 99.95% uptime to ensure continuous access for hospital operations and emergency care.

•	Maintainability: The system should be built with a modular design, allowing for efficient updates and bug fixes with minimal downtime.

•	Portability: The platform should be accessible on desktop and mobile platforms and support all major modern browsers, such as Chrome, Firefox, Safari, and Edge.
### 3.2.4 Business Rules  
•	Patient Admission/Discharge Process: The system must ensure a clear, trackable, and safe process for patient admissions, transfers, and discharges. It should capture all necessary data and follow the required workflows.  

•	Medication Management: The system must apply strict rules for ordering, dispensing, and administering medication. This includes checks for drug interactions, alerts for allergies, and validations for dosages to improve patient safety.  

•	Appointment Scheduling: The system must set rules for scheduling appointments. It should manage doctor availability, prevent double-bookings, and send reminders to patients and staff. 

•	Medical Coding and Billing: The system must include and enforce rules for medical coding (e.g., ICD-10, CPT) and billing processes to ensure 
accurate and compliant financial transactions.  
