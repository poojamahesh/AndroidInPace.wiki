#  Vision Statement
## 1          Introduction<br>
1.1           Purpose
The purpose of this document is to define the high-level requirements of the InPace Beacon enabled mobile application in terms of the needs of the end users.<br>

1.2           Scope<br>
This Vision Document applies InPace mobile application, which will be developed by Pace University students and Pace Mobile Lab. <br>
InPace will enable students to play a scavenger hunt game throughout Pace University New York City campus in search of Beacons that will trigger notification messages to mobile phones.<br> 

1.3           Definitions, Acronyms and Abbreviations See the Glossary [5].<br>

1.4           References<br>
Applicable references are:<br>
http://gimbal.com/doc/Gimbal_SDK_for_Android.pdf<br>

## 2          Positioning<br>
2.1           Business Opportunity<br>
This project will be made from scratch. No current applications exist to assist students with becoming acquainted with Pace University campus. <br>
The current model for introducing students to campus does not rely on technology based applications.  Tours and information sessions exist on campus and InPace shall not serve to replace those events but will serve to complement them. InPace will bring Pace University and the Seidenberg School of Computer Science and Information Systems to the forefront of technology applications for students thus improving the image of the university, attracting more students, and aiding in campus tours and advertisement. <br>

2.2           Problem Statement<br>
The problem of	No engaging technology for students introduced to Pace University
Affects	Students, professors, and University administration. The impact of which is a less desirable institution. A successful solution would Improve the image of the Computer Science department, and the university as a whole and attract more students, and facilitate interactions between students, campus, and administrative functions such as tours and information sessions.<br>

2.3           Product Position Statement<br>
For Incoming and Potential Pace University Students Who Apply or become accepted The Application	Is a tool
ThatEnables  incoming and potential students to explore campus in a fun and engaging way Unlike	Just completing a tour or information session Our product	Provides an engaging, interactive experience that showcases the successes of current Pace University students.<br>

## 3          Stakeholder and User Descriptions<br>
This section describes the users of InPace mobile application. There is initially one types of user of the application; the Students.<br>

3.1           Market Demographics<br>
The University User Community is a large diverse community that demands interesting and current technology. 
The users are seeking higher-level education, computer literate, and owners of smart mobile phones. The ability to download and utilize the mobile application would greatly facilitate interest in Pace University. 
Gimbal Beacons will be placed throughout campus and will be accessed via users’ mobile phone. 
The initial release of InPace will be limited to incoming and potential students. Marketing subsequent releases to other departments and other university functions. As a result, InPace will be designed to be expandable and all code made open source for further implementation. <br>

3.2           Stakeholder Summary<br>
Name	Represents	Role
Student	Students	Ensure that the application meets the needs and desires of students.
Administration	The office of the registrar, administrative and data entry personnel.	Ensures that the application aids as a complement to campus tours and university advertisement.
Professor	Professors	Represents the interests of the faculty and specific department.

3.3  User Summary Name	Description	Stakeholder Administration Manages the content of mobile application	self-represented Student	Downloads application and enables Bluetooth.	self-represented
ProfessorAgrees to Beacon sighting (i.e. offices)	self-represented<br>
 
3.4           User Environment<br>
The University User Community is a large diverse community that demands interesting and current technology. 
The users are seeking higher-level education, computer literate, and owners of smart mobile phones. The ability to download and utilize the mobile application would greatly facilitate interest in Pace University. 
Gimbal Beacons will be placed throughout campus and will be accessed via users’ mobile phone. 
The initial release of InPace will be limited to incoming and potential students, subsequent releases to other departments and other university functions. As a result, InPace will be designed to be expandable and all code made open source for further implementation. <br>

3.5           Stakeholder Profiles <br>

3.5.1           Professor
Representative	Dr.Christelle Scharff
Description	Approval Authority
Type	Department chair, head of Pace Mobile Lab, encourages tech advancement
Responsibilities	Pace University Computer Science department chair, professor, mobile application developer
Success Criteria	There must be a general perception by the department that the project meets user needs. The system should be easily modified for use by other departments, for potential expandable opportunities. 
The stakeholder is rewarded by receiving badge (recognition users).
Involvement	Project reviewer.  Budgetary approval signatory.  Involved in staff hiring and performance reviews.
Deliverables	None.
Comments / Issues	None.

3.5.2          Administration
Representative	Admin rep, 
Description	User
Type	Administration is typically a college-educated professional with full computer skills and knowledge of Pace University attraction for current students
Responsibilities	Undergraduate administration. Sorting through applications for acceptance, organizing information sessions, and campus tours. 
Success Criteria	Administrations primary responsibility will be managing, maintaining, and approving content for scavenger hunt when pertaining to incoming and potential students in the initial release. 
The stakeholder is rewarded by having the application complement campus tours. 
Involvement	Project reviewer – especially related to functionality and usability and benefits to retaining accepted applicants and receiving new applicants. 
Deliverables	None
Comments / Issues	None.

3.5.3          Student
Representative	Jane Doe
Description	User
Type	High School Senior 
Responsibilities	Ensure that the system will be acceptable to students, both in terms of ease of use and also performance/reliability.<br>

Success Criteria Success is when students using the system for the first time, under normal to heavy usage levels, report that the system is easy to use, fun, engaging, and informative. 
The stakeholder is rewarded with badges and competition via a leaderboard.
Involvement	Project reviewer – especially features affecting students and usability concerns.
Deliverables	None.
Comments / Issues	None.<br>
 
3.6           User Profiles <br>
Covered under the previous section. <br>

## 4          Product Overview<br>
This section provides a high level view of the InPace System capabilities, interfaces, Hardware, and the system configuration.<br>

4.1           Product Perspective<br>

Fig – InPace Mobile App Context Diagram<br>
 
4.2           Summary of Capabilities<br>
The table in this section identifies the main capabilities InPace in terms of benefits and features. The features are further described in section 7 of this document. Refer to the Glossary [5] for a description of terms.
Customer Benefit	Supporting Features
Learn Campus	Each scavenger hunt shall serve as a fun and engaging way to learn the campus
Meet Seidenberg  professors and students	Helps making friends and interact with professors.<br>

4.3           Assumptions and Dependencies<br>
The following assumptions and dependencies relate to the capabilities of InPace as outlined in this Vision Document:<br>
- It is assumed that additional funding will be available throughout to support Beacon devices.
- Work with administration group.<br>

4.4           Cost and Pricing<br>
Cost and budgeting will be determined after prototype; as current hardware Gimbal Beacon series 10 have been distributed for free to developers. <br>

4.5           Licensing and Installation<br>
There are no licensing requirements for V1.0 of the system, as it will be available only incoming and potential Pace University Seidenberg department students. <br>

## 5          Product Features<br>
This section defines and describes the features of InPace. Features are the high-level capabilities of the system that are necessary to deliver benefits to the users.<br>
5.1     Scavenger Hunt<br>
			The system shall enable a user to start scavenger hunt game.
5.2	View Information about Professors and Locations <br>
			The catalog information maintained in the Locations and Professors Catalog System shall be displayed to the user upon request.<br> 		
5.3	View Leaderboard of the Scavenger Hunt <br>
			The system shall display the complete Leaderboard score details of all the participants upon request by a student.<br>
5.4	Reach the destination successfully to meet the Mascot T-Bone of Pace to collect badges.<br>

## 6          Constraints<br>
In addition to the assumptions and dependencies listed in Section 6, the following constraints apply to InPace:<br>
- The system shall require Gimbal Beacons for functionality with Gimbal SDK
- Android version of Gimbal SDK is in Beta.
- The scavenger hunts available are limited to prospective computer science students <br>

## 7          Quality Ranges<br>
This section defines the quality ranges for performance, robustness, fault tolerance, usability, and similar characteristics for InPace:<br>
Availability: The application shall be available during campus and building hours.<br>
Usability: The application shall be easy-to-use and shall be appropriate for the target market of mobile phone using students.<br>
Usability: The application shall include access to submit bug reports and privacy concerns<br>
Maintainability: The application shall be designed for ease of maintenance and scalability. <br>

## 8          Precedence and Priority<br>
This section provides some direction on the relative importance of the proposed system features. The features defined in this Vision Document should be included in the first release of the system. All features critical to student engagement are planned for the first release.
As development progresses on this system, the feature attributes (referenced in Section 7 of this document) will be used to weight the relative importance of the features and to plan the release content. The benefit, effort, and risk attributes are used to determine priority of a feature and target release.
It is anticipated that InPace will be released for general use at Pace University for subsequent releases.<br> 

Release 1 must contain as a minimum the basic functionality as listed below:<br>
- 5 Scavenger hunt for basic Pace University and Seidenberg attractions<br>
The functionality for Release 2 has not yet been determined. It is anticipated that this release will contain enhancements to the existing functionality.<br>

## 9          Other Product Requirements<br>
9.1           Applicable Standards<br>
Gimbal Beacons Series 10<br>

9.2           System Requirements<br>
Users should have Android version 4.4.3(for Proximity) or higher. Bluetooth must be enabled. <br>

9.3           Performance Requirements<br>
The application shall sight beacons quickly and be scalable. <br>

9.4           Environmental Requirements<br>
Accessibility of the Pace University New York City campus and Seidenberg School of Computer Science and Information Systems to students.<br>

## 10      Documentation Requirements<br>
This section describes the documentation requirements of InPace mobile application.<br>

10.1       User Manual<br>
The User Manual shall describe use of the System from the students’, professors’, and Administration view point. The User Manual shall include:<br>
- Minimum System Requirements
- App store download
- Privacy
- Content
- All System and Hardware Features
- Customer Support Information

10.2       Installation Guides, Configuration, Read Me File<br>
The Guide for the application shall include:<br>
- Minimum System Requirements
- App store download link
- Configuring scavenger hunt specific content
- How to Initialize InPace 
- Customer Support Information
- Gimbal Beacon Hardware information

The Read Me File shall be available for future developers and installation of beacon hardware devices. The Read Me File shall include:<br>
- New release features
- Known bugs and workarounds.


10.3       Labeling and Packaging<br>
The Pace University logo and mascot shall be prominent on the user documentation and splash screens.
As the initial releases are strictly for Computer Science department and not the general university public, product marketing literature, product packaging, and promotional materials will not be developed.<br>
 
 
 