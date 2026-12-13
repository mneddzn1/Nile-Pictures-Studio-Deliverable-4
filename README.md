# Nile-Pictures-Studio-Deliverable-4
# Deliverable 4: User Interface Design
 
**Course:** C-SW312 Introduction to Software Engineering, Fall 2026

**Case study:** Nile Pictures Studio, Film Production Scheduling System ("Shot Flow")

 
This folder holds our Deliverable 4 work. Deliverable 3 modeled how the system works behind the scenes. Deliverable 4 designs what the user sees and clicks: the screens, a storyboard for each use case, one shared menu, and one shared style guide. Nothing new is coded. We picked five core use cases from our Deliverable 3 analysis, and every screen traces back to a use case and its SSD.
 
## Team and use cases
 
| Member | Use case | Screens |
|---|---|---|
| Mostafa Abdelfatah | Create Shooting Schedule | Schedule Builder, Conflict Warning, Draft Review |
| Tarek Hussein | Approve Exception | In progress |
| Ahmed Sami | Create & Send Call Sheets | Select Shooting Day, Call Sheet Builder, Conflict Warning, Send Call Sheet, Send Confirmation, Call Sheet Details, Attendance Confirmed, Report a Problem, Report Sent |
| Adham Shams | Update Scene Status | Day Scenes, Update Scene Status, Progress |
| Adham Shams | Store Location Info & Permits | Store Location Info & Permits, Permits, Update Permit Status |
 
Sami also owns the menu design, and Mostafa owns the Design-Skill MD file, GitHub setup and Jira setup.
 
## What's in this folder
 
| File | What it is |
|---|---|
| `Design_Style_Guide(new version).md` | Colors, fonts, spacing, components and contrast rules that every screen follows, so the final design should allign perfectly |
| `FINAL_REPORT_D4 (final).docx` | The consolidated report: UI identification, menu categorization table and menu design, 5 storyboards, all screens and UI/UX notes |
| `Jira_Screenshots` | The Jira workload distrubution screenshots that show what each member has done and the current work progress |
 
The editable source for every screen, storyboard and the menu design is the shared Figma file linked below.
 
## Links
 
- **Figma (screens, storyboards and menu design):** https://www.figma.com/design/XvLu89BBUcyU14Q5QvdfVq/Film-Production-Scheduling
 
Each member works on their own page in the shared Figma file.
 
## How we built it
 
1. **Identified the screens** for each use case from its SSD, following the Chapter 8 steps. Input messages showed which screens and forms were needed, and their parameters became the fields.
2. **Wrote the Design Style Guide** so all screens share one look: a dark theme, Space Grotesk for headings, Inter for body text, and shared buttons, status tags, sidebar and top bar.
3. **Designed the menu** from all four members' screen lists: a table grouping the use cases into menu categories, the menu hierarchy and navigation, and the reasons behind it.
4. **Built one storyboard per use case**, following the SSD's main flow and alternative paths.
5. **Built the screens in Figma** as desktop web screens, with short notes on the UI/UX principles each screen applies.
6. **Merged everything** into the consolidated technical report.
 
## Design principles
 
Each screen's notes name the Chapter 8 principles it applies, such as Consistency, Visibility and Affordance, Feedback, Readability and Navigation, Error Handling that Provides Guidance, Easy Reversal of Actions, and Dialogs Should Yield Closure.
