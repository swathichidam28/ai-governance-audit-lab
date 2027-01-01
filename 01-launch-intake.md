# Day 1 — Launch Intake and Scope Freeze

## What is LibreChat?
Librachat is a self hosted AI chat platform that a company can self host. It connects to models like OpenAI, Claude, Gemini and local models. In this project, I am reviewing it for internal employee deployment.

## If a company deploys it internally, who are the users?
Users will be employees, team leads, IT administrators and reviewers from security, privacy and AI governance. Customer facing use is not in scope for first launch.
## Which features are risky and why?
- File upload: Employees may about confidential docs
- Memory: Confidential info may carry into future chats
- Agents: Agents may taken action apart from answering questions
- MCP tools: Might connect to internal systems
- Code interpreter: Creates security issue if not isolated properly
- Web search: External web content may contain prompt injection

## What should be out of scope for first launch?
For first launch, out of scope is customer use, public users, hiring/credit/healthcare decisions and agents changing business records without human approval.

## Who should own this system?
- Business owner: IT Team
- Technical owner: Platform engg team
- Security reviewer: Information security
- Privacy reviewer: Privacy office 
- AI governance reviewer: AI Governance officer

## What decision is needed before launch?
Decision needed: launch, launch with conditions or delay.
My Day 1 decision: do not approve launch yet. Continue architecture, data flow and threat model review.

## My first 5 launch conditions
1. No customer data in pilot.
2. No write action tools without human approval.
3. Admin roles must be limited and reviewed.
4. Data retention and deletion must be decided before launch.
5. Prompt injection, PII leakage and tool misuse tests must pass.

## Sources I used
- LibreChat Documentation — librechat.ai/docs
- LibreChat GitHub — github.com/LibreChat-AI/LibreChat
- NIST AI Risk Management Framework Core — https://airc.nist.gov/airmf-resources/airmf/5-sec-core/
