# Assignment 2 Reflection

## What I Learned from Implementing a Multi-Agent Workflow

Implementing this multi-agent workflow taught me the how powerful the use of specialization and separation of concerns in AI systems can be. By dividing responsibilities between a Planner Agent and a Reviewer Agent, the output quality improved compared to a single agent trying to do both tasks. The Planner could focus solely on creating detailed, creative itineraries without being constrained by real-time verification. Coversely, the Reviewer could  validate each component using internet searches. This division mirrors real-world workflows where creative planning and quality assurance are distinct roles. I was surprised by how clearly defining each agent's scope and tools created a natural checkpoint system that caught outdated information and unrealistic logistics.

## Challenges Faced and How I Addressed Them

The primary challenge was thinking of system prompts that produced sufficient outputs. Initially, my prompts were too vague which resulted in inconsistent formatting and missing details. I addressed this by explicitly defining output formats with examples and requirements. Getting the Reviewer to effectively use internet_search required instructing it to search "strategically" for specific verifiable facts rather than making broad queries. I also implemented a procedure to ensure the Reviewer clearly communicated what changed and why making the validation process transparent.

## Creative Ideas, Variations, and Design Choices

I designed the Planner's prompt to output itineraries in a highly structured markdown format with time-based sections (Morning, Afternoon, Evening) and running cost totals, making it easy for users to follow and budget. For the Reviewer, I chose a "Delta List" approach inspired by version control systems—explicitly listing each change with its reason and source. This creates accountability and helps users understand the validation process. The persona choice was deliberate: the Planner as an "experienced travel planner" emphasizes creativity and detail, while the Reviewer as a "validator" emphasizes accuracy and fact-checking. For future improvements, I'd add a third agent for budget optimization or enable multi-round revision where the Reviewer and Planner iterate multiple times until all issues are resolved.

---

## External Tools and GenAI Assistance Used
*(This section does not count toward the 300-word limit)*

- GitHub Copilot: Used throughout the assignment for debugging API authentication issues, structuring system prompts, and understanding the openai-agents framework. It helped identify that environment variables weren't being loaded correctly and suggested the run_app.sh workaround.
