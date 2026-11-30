\# Practical Activity 2 – Reflection



\## Q1. How do Issues and pull requests together support change control?



Issues help record the reason for a requested change and explain what needs to be achieved. Pull requests allow developers to propose the actual changes and receive feedback before merging. Together, they provide a record of why a change was made, how it was implemented and who reviewed it. This makes software changes easier to track and manage.



\## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The conflict happened because two branches changed the same line in the same file differently. One branch changed the deployment target to staging, while the other changed it to production. Git could not automatically determine which version was correct, so I had to review the changes and resolve the conflict manually. A team could reduce conflicts by communicating regularly, making smaller changes and updating branches frequently.



\## Q3. What would be lost if people merged straight into main without a pull request?



Merging directly into main without a pull request would remove the opportunity for another person to review the changes. Mistakes, security problems and unnecessary modifications could enter the main branch without being checked. The team would also lose an organised discussion and review record for the change. This would make software maintenance and change tracking more difficult.

