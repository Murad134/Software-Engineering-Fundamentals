Software Development Models — SDLC Models
1. What is SDLC?
SDLC (Software Development Life Cycle) is a systematic process used to plan, design, develop, test, deploy, and maintain software.
Main Phases of SDLC
1. Requirement Analysis
2. System Design
3. Implementation / Coding
4. Testing
5. Deployment
6. Maintenance
2. Waterfall Model
Definition
Waterfall Model is a sequential SDLC model where each phase is completed before the next phase begins.
Phases
1. Requirements
2. Design
3. Development
4. Testing
5. Deployment
6. Maintenance
Advantages
- Simple and easy to understand.
- Clear phases and documentation.
- Easy to manage and track.
- Suitable for stable requirements.
- Cost and schedule are relatively predictable.
Disadvantages
- Difficult to change requirements later.
- Testing happens relatively late.
- Limited customer involvement.
- Errors may be discovered late.
- Not suitable for uncertain requirements.
When to Use?
- Requirements are clear and fixed.
- Small or medium-sized projects.
- Stable and predictable projects.
- Documentation-heavy projects.
Exam Key Point
Waterfall = Sequential + Fixed Requirements + Low Flexibility

3. Iterative Model
Definition
Iterative Model develops software through repeated cycles. Each iteration produces an improved version of the software.
Main Characteristics
- Development happens in multiple iterations.
- Each iteration includes development and testing.
- Feedback is collected after each iteration.
- Requirements can be improved gradually.
- Working versions are produced early.
Advantages
- Flexible to changing requirements.
- Early working software.
- Problems can be detected early.
- Continuous customer feedback.
- Easier to manage complex projects.
Disadvantages
- Requires continuous planning.
- Project scope may change frequently.
- Management can become complex.
- Requires regular customer involvement.
When to Use?
- Requirements are not completely clear.
- Requirements may change.
- Large or complex projects.
- Continuous feedback is required.
Exam Key Point
Iterative = Repeat + Improve + Feedback

4. V-Model
Definition
V-Model (Verification and Validation Model) is an extension of the Waterfall model where each development phase has a corresponding testing phase.
Main Concept
Development side:
1. Requirement Analysis
2. System Design
3. Architecture Design
4. Module Design
5. Coding
Testing side:
1. Unit Testing
2. Integration Testing
3. System Testing
4. Acceptance Testing
Key Principles
- Testing is planned early.
- Every development phase has a corresponding test phase.
- Strong traceability between requirements and testing.
- Verification and validation are important.
Advantages
- Testing is planned early.
- Clear and structured process.
- Good documentation.
- Easy to track requirements.
- Suitable for high-quality and critical systems.
Disadvantages
- Difficult to change requirements.
- Not suitable for highly dynamic projects.
- Working software is available late.
- Requires detailed requirements.
When to Use?
- Requirements are stable.
- Safety-critical or quality-sensitive systems.
- Testing and documentation are very important.
Exam Key Point
V-Model = Waterfall + Testing at Every Development Phase

5. Spiral Model
Definition
Spiral Model is a risk-driven SDLC model that combines iterative development with systematic planning and risk analysis.
Main Activities
Each spiral generally includes:
1. Planning
2. Risk Analysis
3. Engineering / Development
4. Evaluation
Key Principles
- Risk analysis is performed in every cycle.
- Software is developed incrementally.
- Customer feedback is collected.
- Requirements can change.
- High-risk issues are handled early.
Advantages
- Excellent risk management.
- Flexible to changing requirements.
- Suitable for complex projects.
- Early identification of problems.
- Continuous customer feedback.
Disadvantages
- Expensive.
- Complex to manage.
- Requires experienced team members.
- Not suitable for small/simple projects.
When to Use?
- Large and complex projects.
- High-risk projects.
- Requirements are uncertain.
- Safety/security risks are significant.
Exam Key Point
Spiral = Iterative Development + Risk Analysis

6. Agile Model
Definition
Agile is a software development approach based on iterative and incremental development, continuous customer collaboration, and responding to changing requirements.
Important: Agile is not one specific methodology. Scrum, Kanban, and XP are examples of Agile frameworks/methodologies.

Main Principles
- Short development cycles.
- Continuous customer feedback.
- Working software is delivered frequently.
- Requirements can change.
- Continuous testing and integration.
- Team collaboration.
Advantages
- Highly flexible.
- Faster delivery.
- High customer involvement.
- Changes can be handled easily.
- Problems are identified early.
- Continuous improvement.
Disadvantages
- Requires active customer involvement.
- Scope can change frequently.
- Documentation may be less extensive.
- Requires experienced and collaborative teams.
- Cost and timeline can be difficult to predict.
When to Use?
- Requirements change frequently.
- Fast delivery is required.
- Customer feedback is important.
- Product is expected to evolve continuously.
Exam Key Point
Agile = Iterative + Incremental + Customer Feedback + Adaptability

7. DevOps
Definition
DevOps is a culture and set of practices that combines Development (Dev) and Operations (Ops) to automate and improve software delivery.
Main Principles
1. Collaboration
2. Automation
3. Continuous Integration (CI)
4. Continuous Delivery/Deployment (CD)
5. Monitoring
6. Infrastructure as Code (IaC)
Advantages
- Faster software delivery.
- Better collaboration.
- Automated testing and deployment.
- Improved reliability.
- Faster feedback.
- Easier scaling and deployment.
Disadvantages
- Requires cultural change.
- Initial setup can be complex.
- Requires automation and monitoring skills.
- Tooling can increase complexity.
When to Use?
- Frequent software releases are required.
- CI/CD is needed.
- Automation is important.
- Development and operations teams need close collaboration.
Exam Key Point
DevOps = Development + Operations + Automation + CI/CD

8. RAD Model
Definition
RAD (Rapid Application Development) is an iterative and incremental model that focuses on rapid development, prototyping, and continuous user feedback.
Main Characteristics
- Rapid prototyping.
- Short development cycles.
- High user involvement.
- Continuous feedback.
- Quick modification of prototypes.
Advantages
- Fast development.
- Faster time-to-market.
- High user involvement.
- Easy to accommodate changes.
- Early prototypes are available.
Disadvantages
- Requires skilled developers.
- Requires active user participation.
- Not suitable for very large/complex projects.
- Depends heavily on reusable components and tools.
When to Use?
- Fast development is required.
- Requirements can be refined through prototypes.
- Users are available for frequent feedback.
- Project scope is manageable.
Exam Key Point
RAD = Fast Development + Prototyping + User Feedback

9. Incremental Model
Definition
Incremental Model develops the complete software in small increments, where each increment adds new functionality.
Example
Suppose we are developing an Online Shopping System:
- Increment 1 → User Registration/Login
- Increment 2 → Product Management
- Increment 3 → Shopping Cart
- Increment 4 → Payment
- Increment 5 → Order Tracking
The complete system is built gradually.
Main Characteristics
- Software is divided into increments.
- Each increment provides working functionality.
- New functionality is added gradually.
- Each increment is tested.
- Feedback can be collected after each increment.
Advantages
- Early working software.
- Faster time-to-market.
- Easier testing.
- Lower risk per increment.
- Changes can be incorporated more easily.
Disadvantages
- Requires good planning.
- Integration can become difficult.
- Architecture must be designed carefully.
- Not ideal when the entire system must be delivered as one unit.
When to Use?
- Large projects.
- Requirements can be divided into features.
- Early delivery is important.
- Product needs to grow gradually.
Exam Key Point
Incremental = Build the System Feature by Feature

10. Quick Comparison of SDLC Models
Model	Main Idea	Flexibility	Risk Handling	User Involvement
Waterfall	Sequential development	Low	Low	Low
Iterative	Repeat and improve	High	Moderate	High
V-Model	Development + corresponding testing	Low	Moderate	Moderate
Spiral	Iterative + risk analysis	High	Very High	High
Agile	Short cycles + feedback	Very High	High	Very High
DevOps	Development + Operations + automation	High	High	Moderate
RAD	Rapid prototyping	High	Moderate	Very High
Incremental	Feature-by-feature development	High	Moderate	High


11. Most Important Differences for Exam
Waterfall vs Agile
Waterfall	Agile
Sequential	Iterative and incremental
Requirements are mostly fixed	Requirements can change
Low flexibility	High flexibility
Testing occurs later	Continuous testing
Limited customer involvement	Continuous customer involvement
Usually one major release	Frequent releases


Waterfall vs V-Model
Waterfall	V-Model
Sequential development	Sequential development
Testing mainly after implementation	Testing is planned with development
Less emphasis on test planning	Strong test planning
Lower traceability	Strong traceability