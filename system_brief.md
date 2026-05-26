# System Brief - AI Delivery Intelligence Agent

The AI Delivery Intelligence Agent is an AI-supported Jira review tool designed to help Agile teams improve the quality of user stories before sprint planning. The system reviews Jira tickets and checks whether the story description, acceptance criteria, risks, dependencies, and testing expectations are clear enough for development.

The system takes input from Jira user stories. This includes the story title, description, acceptance criteria, priority, status, comments, labels, and sometimes linked dependencies. The system may process employee-created work content from Product Owners, Scrum Masters, developers, or QA team members. It does not intentionally process sensitive personal data, but Jira comments may contain names or work-related personal information.

The output is an AI-generated review comment. This may include a quality score, missing acceptance criteria, unclear requirements, risk warnings, and refinement suggestions. The system does not automatically approve or reject a Jira story. It only provides recommendations to the team.

The people affected by the output are Product Owners, Scrum Masters, developers, QA testers, and delivery managers. The output may influence backlog refinement and sprint planning decisions, but a human team member reviews the AI feedback before taking action.

The system was built as a course project using Python, Jira API integration, OpenAI GPT models, JSON processing, and automated Jira comment posting. In a production version, the client’s Agile delivery team would use the system inside Jira.

Human review exists because the AI comment is advisory. A Scrum Master, Product Owner, or delivery lead decides whether to accept, reject, or modify the AI recommendations. The AI does not make employment, hiring, promotion, financial, legal, medical, or public-service decisions.