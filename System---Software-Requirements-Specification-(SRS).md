# Title: System/Software Requirements Specification
This document will show the purpose, references, requirements, verification, and appendices of the college valorant stats project. 

# 1. Introduction
## 1.1 Purpose
The purpose of the college Valorant stats website is to provide a comprehensive and user-friendly platform for students and esports enthusiasts to access real-time statistics, player profiles, and team rankings of the college's Valorant team. Our website aims to enhance the spectator experience and engage the college community in the competitive world of esports by providing accurate and up-to-date information on the college's Valorant team performance. Through our platform, we hope to foster a sense of community and support for the college's esports program, as well as attract potential recruits and sponsors to the program.
## 1.2 Scope
Overview:

The college Valorant stats website is a platform that provides a comprehensive overview of the college's Valorant esports team performance. The website is intended for students and esports enthusiasts to access real-time statistics, player profiles, and team rankings.

Goals:

* Provide real-time statistics, player profiles, and the college's Valorant team rankings.
* Enhance the spectator experience and engagement in the competitive world of esports.
* Foster a sense of community and support for the college's esports program.
* Attract potential recruits and sponsors to the program.

Out of Scope:

* Coverage of other college esports teams or games.
* Coverage of non-collegiate Valorant teams or games.
* Direct recruitment or promotion of individual players or teams for personal gain.
* Selling of merchandise or advertising for non-affiliated businesses or organizations.
## 1.3 Product Overview
### 1.3.1 Product Perspective
Relationship to Other Related Products:

The college Valorant stats website is an element of the college's esports program, which includes other gaming teams and platforms. The website should be able to interact with and access data from the larger esports program's database to provide accurate and up-to-date information on the college's Valorant team performance. The website should also be able to integrate with other college websites and social media platforms to promote the esports program and engage the college community.

Interfaces:

a) System interfaces: The website should be able to access data from the larger esports program's database to display real-time statistics and rankings for the Valorant team.

b) User interfaces: The website should have an intuitive and user-friendly interface that allows users to easily navigate and access information on the Valorant team.

c) Hardware interfaces: The website should be able to run on standard hardware and web browsers without requiring any additional hardware interfaces.

d) Software interfaces: The website should be compatible with standard web development software, databases, and programming languages.

e) Communications interfaces: The website should be able to communicate with external APIs to retrieve data and integrate with other platforms such as social media.

f) Memory: The website should be optimized to minimize memory usage and maintain optimal performance.

g) Operations: The website should be able to handle a high volume of traffic and user requests, with minimal downtime or errors.

h) Site adaptation requirements: The website should be able to adapt to changes in the Valorant game or esports program, such as updates to game rules or changes to the program's structure.

### 1.3.2 Product Functions

* The college Valorant stats website will perform the following major functions:

* Real-time Display Statistics: The website will display real-time statistics such as player rankings, match scores, and team standings.

* Player Profiles: The website will allow users to create player profiles, view their profiles and statistics, and compare their performance with other players on the team.

* Team Management: The website will allow team managers to manage the team roster, track player performance, schedule matches, and communicate with team members.

* News and Updates: The website will provide news and updates related to the college's Valorant team, such as match schedules, results, and announcements.

* Social Media Integration: The website will integrate with social media platforms to promote the esports program and engage the college community.

* Analytics and Reporting: The website will provide analytics and reporting tools to analyze player and team performance, track progress, and identify areas for improvement.

* Site Administration: The website will have an administration panel to manage user accounts, content, and website settings.

### 1.3.3 User Characteristics
* Educational level: The intended users of a college Valorant stats website are likely to be college students who are familiar with the game and its terminology. However, the educational background of the students may vary, so the website should use language and terminology that is accessible and understandable to a wide range of educational backgrounds.

* Experience: The intended users of a college Valorant stats website are likely to be experienced players of the game. The website should provide detailed and accurate statistics that will be of interest to experienced players, such as win rates, headshot percentages, and individual player statistics.

* Disabilities: The website should be designed to be accessible to users with disabilities. This may involve providing alternative text for images, ensuring that the website is navigable with a keyboard, and providing options for users to adjust font sizes and contrast levels.

* Technical expertise: The intended users of a college Valorant stats website are likely to have a high degree of technical expertise. However, the website should still be designed to be user-friendly and intuitive to use, with clear navigation and well-organized information.

### 1.3.4 Limitations

In developing the college Valorant stats website, the supplier will need to consider the following limitations:

a) Regulatory Policies: The website must comply with all applicable laws and regulations related to data privacy, security, and accessibility.

b) Hardware Limitations: The website must be designed to operate on standard web browsers and mobile devices, taking into account limitations such as screen size and processing power.

c) Interfaces with Other Applications: The website must be able to interface with other applications and platforms used by the college, such as the college's learning management system and social media accounts.

d) Parallel Operation: The website must be able to handle multiple users simultaneously without experiencing performance issues or data corruption.

e) Audit Functions: The website must be designed to track and log user actions and system events for audit purposes.

f) Control Functions: The website must have appropriate access controls and permission levels to ensure that only authorized users can perform certain actions or access certain data.

g) Higher-Order Language Requirements: The website must be developed using modern programming languages and frameworks that are compatible with industry standards and best practices.

h) Signal Handshake Protocols: The website must be designed to handle standard signal handshake protocols, such as XON-XOFF and ACK-NACK, to ensure reliable data transmission.

i) Quality Requirements: The website must meet high-quality standards for reliability, performance, and user experience.

j) Criticality of the Application: The website must be designed to be highly reliable and available since it will be a critical tool for managing the college's esports program.

k) Safety and Security Considerations: The website must be designed to ensure the safety and security of users' personal information and the integrity of the data collected and stored by the system.

l) Physical/Mental Considerations: The website must be designed with consideration for accessibility and user experience, taking into account the diverse needs of users with different physical and mental abilities.

## 1.4 Definitions
Valorant: A first-person tactical shooter video game developed and published by Riot Games. College Valorant: Competitive Valorant played by college teams.

# 2. References
Riot Games' Valorant API, Similar websites, and platforms such as Tracker Network and Overbuff College Valorant tournament schedules

# 3. Specific Requirements
Key: REQ001

Summary: User Registration

Description: The system shall allow users to register for an account by providing their name, email address, and password. The system shall verify that the email address is unique and not already registered in the system. Upon successful registration, the system shall send a confirmation email to the user.

Issue Type: Functional Requirement

Linked Issues: None

Priority: High

Labels: User Management, Authentication

Key: REQ002

Summary: User Login

Description: The system shall allow registered users to log in by providing their email address and password. The system shall authenticate the user's credentials and redirect the user to the dashboard upon successful login. The system shall display an error message if the user's credentials are invalid.

Issue Type: Functional Requirement

Linked Issues: None

Priority: High

Labels: User Management, Authentication

Key: REQ003

Summary: Dashboard

Description: The system shall display a dashboard that provides statistics and information about the user's performance in Valorant games. The dashboard shall include the user's win rate, kill-death ratio, and other relevant statistics. The system shall allow the user to filter and sort the data based on different criteria.

Issue Type: Functional Requirement

Linked Issues: None

Priority: Medium

Labels: Dashboard, User Interface

Key: REQ004

Summary: Game History

Description: The system shall maintain a record of the user's past games and provide access to this information in the dashboard. The system shall display information such as the date of the game, the opposing team, the user's score, and the user's team composition. The system shall allow the user to filter and sort the data based on different criteria.

Issue Type: Functional Requirement

Linked Issues: None

Priority: Medium

Labels: Game History, User Interface

Key: REQ005

Summary: Data Visualization

Description: The system shall provide data visualization tools to display the user's performance statistics in graphs and charts. The system shall allow the user to customize the type of graph or chart and the data that is displayed.

Issue Type: Functional Requirement

Linked Issues: None

Priority: Low

Labels: Data Visualization, User Interface

# 4. Verification
Key: REQ001

Summary: User Registration

Description: The system shall allow users to register for an account by providing their name, email address, and password. The system shall verify that the email address is unique and not already registered in the system. Upon successful registration, the system shall send a confirmation email to the user.

Verification Approach: The verification can be done by testing the registration process using valid and invalid inputs for email, name, and password. The verification team can check if the system sends a confirmation email upon successful registration and if the email address is unique.

Key: REQ002

Summary: User Login

Description: The system shall allow registered users to log in by providing their email address and password. The system shall authenticate the user's credentials and redirect the user to the dashboard upon successful login. The system shall display an error message if the user's credentials are invalid.

Verification Approach: The verification can be done by testing the login process using valid and invalid credentials. The verification team can check if the system redirects the user to the dashboard upon successful login and if it displays an error message for invalid credentials.

Key: REQ003

Summary: Dashboard

Description: The system shall display a dashboard that provides statistics and information about the user's performance in Valorant games. The dashboard shall include the user's win rate, K/D, KAST, FB, FD, and any other related statistics. The system shall allow the user to filter and sort the data based on different criteria.

Verification Approach: The verification can be done by testing the dashboard using different user accounts with different performance statistics. The verification team can check if the dashboard displays the correct statistics and if the filtering and sorting options work as expected.

Key: REQ004

Summary: Game History

Description: The system shall maintain a record of the user's past games and provide access to this information in the dashboard. The system shall display information such as the date of the game, the opposing team, the user's score, and the user's team composition. The system shall allow the user to filter and sort the data based on different criteria.

Verification Approach: The verification can be done by testing the game history feature using different user accounts with different game histories. The verification team can check if the system correctly displays the game history information and if the filtering and sorting options work as expected.

Key: REQ005

Summary: Data Visualization

Description: The system shall provide data visualization tools to display the user's performance statistics in graphs and charts. The system shall allow the user to customize the type of graph or chart and the data that is displayed.

Verification Approach: The verification can be done by testing the data visualization tools using different user accounts with different performance statistics. The verification team can check if the system correctly displays the data in graphs and charts and if the customization options work as expected.

# 5. Appendices
## 5.1 Assumptions and Dependencies
* Business needs and goals: Changes in business needs and goals may require changes to the requirements stated in the SRS.

* Stakeholder requirements: Changes in stakeholder requirements may necessitate changes to the SRS.

* Technological environment: Changes in the technological environment, such as changes in the operating system, hardware platform, or development tools, may require changes to the SRS.

* Legal and regulatory requirements: Changes in legal and regulatory requirements may necessitate changes to the SRS.

* Market and competitive conditions: Changes in market and competitive conditions may require changes to the requirements stated in the SRS.

* Project constraints: Changes in project constraints, such as budget or timeline, may require changes to the requirements stated in the SRS.

* Assumptions and dependencies: Changes in assumptions and dependencies may necessitate changes to the SRS. For example, if a certain hardware component is assumed to be available but is not, the SRS may need to be changed accordingly.

* User feedback: User feedback during the development process may require changes to the requirements stated in the SRS.
## 5.2 Acronyms and abbreviations
* API: Application Programming
* K/D: Kill death ratio
* FB: First Bloods
* FD: First Deaths
* KAST: Kills, Assits, Survived, Traded