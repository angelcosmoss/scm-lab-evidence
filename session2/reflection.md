Session 2 Reflection



Q1. How do Issues and pull requests together support change control?

\-- Issues and pull requests help keep software changes organised and traceable. An Issue records the reason for a change, its expected result and acceptance criteria, while a pull request proposes the actual changes for review. By linking them together, developers can track why a change was made and how it was implemented. This also ensures that changes are reviewed before being merged into the main branch.





Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

\-- The merge conflict happened because two branches changed the same line in conflict-demo.md differently. One branch changed the deployment target to staging, while the other changed it to production. Git could not automatically decide which version to keep, so I had to resolve it manually. A team can reduce such conflicts by communicating regularly, coordinating file changes and frequently synchronising their branches with the main branch.



Q3. What would be lost if people merged straight into main without a pull request?

\-- Merging directly into main would remove the opportunity for other developers to review and check the changes before they are added. This increases the risk of introducing errors or incomplete changes into the project. It would also reduce discussions, feedback and documentation about why certain changes were made. As a result, maintaining software quality and tracking changes would become more difficult.





