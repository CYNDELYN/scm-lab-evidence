# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?

Issues document the purpose, requirements and acceptance criteria of a requested change. Pull requests allow the proposed changes to be reviewed before merging into the main branch. In my practical, I linked PR #2 to Issue #1 using Closes #1, which automatically closed the issue after merging.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The merge conflict occurred because two branches modified the same deployment setting differently in conflict-demo.md. I resolved the conflict by selecting staging first, with production after approval. A team can reduce such conflicts by communicating regularly, synchronising branches and making smaller changes.

## Q3. What would be lost if people merged straight into main without a pull request?

Without a pull request, the team would lose the opportunity to review changes and identify mistakes before merging. The review discussion, feedback and traceability between issues and changes would also be reduced. This could increase the risk of introducing errors and make it harder to maintain the software.
