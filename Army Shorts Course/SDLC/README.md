# Software Development Life Cycle (SDLC)
## 10-Mark Written Examination — Model Questions & Answers

---

## Question 1: What is SDLC? Explain the different phases of the Software Development Life Cycle with a suitable diagram.

### Answer:

### 1. Introduction

SDLC (Software Development Life Cycle) is a systematic process used to plan, design, develop, test, deploy, and maintain software applications. It provides a structured framework to ensure that software is developed within the required time, budget, and quality standards.

The main objective of SDLC is to produce reliable, maintainable, secure, and high-quality software that meets user requirements.

### 2. Phases of SDLC

**1. Planning and Feasibility Study**
- Define project objectives, scope, budget, and timeline.
- Identify available resources and potential risks.
- Evaluate technical, economic, operational, legal, and schedule feasibility.

**2. Requirement Analysis**
- Collect requirements from clients, users, and stakeholders.
- Identify functional and non-functional requirements.
- Prepare the Software Requirements Specification (SRS).

**3. System Design**
- Define system architecture and technology stack.
- Design database schemas, ER diagrams, APIs, and user interfaces.
- Prepare High-Level Design (HLD) and Low-Level Design (LLD).

**4. Implementation (Coding)**
- Convert system design into source code.
- Follow coding standards and development best practices.
- Use version control systems such as Git.

**5. Testing**
- Verify that the software works according to requirements.
- Identify and fix defects.
- Perform unit, integration, system, security, and acceptance testing.

**6. Deployment**
- Release the tested application into the production environment.
- Configure servers, databases, and deployment pipelines.
- Monitor the initial release.

**7. Maintenance**
- Fix bugs and security vulnerabilities.
- Improve existing features and performance.
- Adapt the application to changing business requirements.

### 3. SDLC Diagram

**SDLC Process Flow**

```text
1. Planning & Feasibility
          |
          v
2. Requirement Analysis
          |
          v
3. System Design
          |
          v
4. Implementation
          |
          v
5. Testing
          |
          v
6. Deployment
          |
          v
7. Maintenance
          |
          └──── Feedback to Development Cycle
```

Maintenance feedback can initiate another development cycle.

### 4. Importance of SDLC

1. Provides a structured development process.
2. Improves software quality and reliability.
3. Helps control project cost and schedule.
4. Reduces technical and project risks.
5. Improves communication among stakeholders.
6. Makes software easier to test and maintain.

### 5. Conclusion

SDLC is essential for successful software development because it provides a systematic approach to managing the entire software development process. Following SDLC helps organizations deliver quality software that satisfies business and user requirements.

---

## Question 2: Explain different SDLC models. Compare Waterfall, Agile, Spiral, and V-Model.

### Answer:

### 1. Introduction

An SDLC model is a framework that defines how different software development phases are organized and executed. Different models are suitable for different project requirements, complexity, risks, and development environments.

### 2. Major SDLC Models

**1. Waterfall Model**

Waterfall is a sequential development model in which each phase must be completed before the next phase begins.

**Phases:** Requirement Analysis → Design → Implementation → Testing → Deployment → Maintenance.

**Advantages:**
- Simple and easy to manage.
- Clear documentation.
- Suitable for fixed requirements.

**Disadvantages:**
- Difficult to handle changing requirements.
- Testing occurs relatively late.
- Changes can be expensive.

**2. Agile Model**

Agile is an iterative and incremental development approach where software is developed in small releases with continuous customer feedback.

**Advantages:**
- Supports changing requirements.
- Frequent software delivery.
- Continuous testing and feedback.
- Better customer collaboration.

**Disadvantages:**
- Requires active customer involvement.
- Project cost and timeline may be difficult to predict.
- Requires continuous communication.

**3. Spiral Model**

The Spiral Model is a risk-driven approach in which software is developed through repeated cycles. Each cycle includes planning, risk analysis, engineering, and evaluation.

**Advantages:**
- Strong risk management.
- Suitable for complex projects.
- Supports changing requirements.

**Disadvantages:**
- Expensive and complex.
- Requires risk-analysis expertise.
- Not suitable for small projects.

**4. V-Model**

The V-Model is an SDLC model where every development phase has a corresponding testing phase.

| Development Phase | Corresponding Testing Phase |
|---|---|
| Requirement Analysis | Acceptance Testing |
| System Design | System Testing |
| Architecture Design | Integration Testing |
| Module Design | Unit Testing |

**Advantages:**
- Testing is planned early.
- Clear verification and validation.
- Suitable for projects with strict quality requirements.

**Disadvantages:**
- Difficult to accommodate changes.
- Less flexible than Agile.

### 3. Comparison

| Criteria | Waterfall | Agile | Spiral | V-Model |
|---|---|---|---|---|
| Approach | Sequential | Iterative | Risk-driven cycles | Sequential with testing |
| Flexibility | Low | High | High | Low |
| Customer Feedback | Limited | Continuous | At cycle evaluation | Defined stages |
| Risk Management | Limited | Continuous adaptation | Strong focus | Structured |
| Testing | Later phase | Continuous | Every cycle | Planned alongside development |
| Best For | Fixed requirements | Changing requirements | Large, high-risk projects | Strict testing requirements |

### 4. Selection of SDLC Model

The selection depends on project characteristics:

- Waterfall: Stable and clearly defined requirements.
- Agile: Frequently changing requirements.
- Spiral: Large and high-risk software systems.
- V-Model: Projects requiring systematic verification and validation.

### 5. Conclusion

No single SDLC model is suitable for every project. A software engineer should select a model based on project scope, complexity, risk, customer involvement, budget, and quality requirements.

---

## Question 3: What is Agile Methodology? Explain the Agile principles, Scrum framework, and its advantages and disadvantages.

### Answer:

### 1. Introduction

Agile is an iterative and incremental software development approach that emphasizes customer collaboration, continuous feedback, flexibility, and frequent delivery of working software.

Instead of developing the entire system at once, Agile divides development into smaller manageable parts.

### 2. Key Principles of Agile

1. Customer satisfaction through early and continuous delivery.
2. Welcome changing requirements, even during development.
3. Deliver working software frequently.
4. Maintain continuous communication between developers and stakeholders.
5. Build projects around motivated individuals.
6. Focus on working software as the primary measure of progress.
7. Continuously improve development processes.

### 3. Scrum Framework

Scrum is one of the most popular frameworks used to implement Agile.

**Scrum Roles:**
- Product Owner: Defines product goals and prioritizes the Product Backlog.
- Scrum Master: Facilitates Scrum practices and helps remove obstacles.
- Developers: Design, develop, test, and deliver the product increment.

**Scrum Events:**

1. Sprint Planning: Defines what work will be completed during a Sprint.
2. Daily Scrum: A short daily meeting to synchronize work.
3. Sprint Review: Demonstrates completed work and collects feedback.
4. Sprint Retrospective: Identifies improvements for the next Sprint.

**Scrum Artifacts:**
- Product Backlog: Ordered list of product requirements.
- Sprint Backlog: Selected work for the current Sprint.
- Increment: Usable product functionality completed during a Sprint.

### 4. Agile Development Process

**Agile / Scrum Workflow**

```text
Product Backlog
       |
       v
Sprint Planning
       |
       v
Sprint Development
       |
       v
Continuous Testing
       |
       v
Sprint Review
       |
       v
Sprint Retrospective
       |
       v
Repeat for the next Sprint
```

### 5. Advantages of Agile

1. Flexible to changing requirements.
2. Frequent delivery of working software.
3. Early identification of defects.
4. Continuous customer feedback.
5. Better team collaboration.
6. Continuous improvement of product quality.

### 6. Disadvantages of Agile

1. Requires active customer participation.
2. Frequent changes may affect project scope.
3. Cost and delivery time can be difficult to estimate.
4. Requires experienced and collaborative team members.
5. Documentation may become insufficient if neglected.

### 7. Practical Example

Suppose a company wants to develop an e-commerce application.

Instead of building the entire application at once:

- Sprint 1: User registration and login.
- Sprint 2: Product listing and search.
- Sprint 3: Shopping cart.
- Sprint 4: Payment integration.
- Sprint 5: Order tracking.

After each Sprint, stakeholders review the delivered functionality and provide feedback.

### 8. Conclusion

Agile improves software development through flexibility, continuous feedback, and incremental delivery. Scrum provides a structured framework for applying Agile principles in real-world software projects.

---

## Question 4: What is the difference between Verification and Validation? Explain their importance in software development.

### Answer:

### 1. Introduction

Verification and Validation are two important Software Quality Assurance (SQA) activities used to ensure that software meets technical specifications and actual user requirements.

### 2. Verification

Verification checks whether the software is being developed correctly according to specified requirements and design documents.

It answers:

**"Are we building the product right?"**

**Examples:**
- Requirement reviews.
- Design reviews.
- Code reviews.
- Static code analysis.
- Document inspections.

Verification generally involves static techniques and does not always require executing the software.

### 3. Validation

Validation checks whether the developed software satisfies actual user needs and intended business requirements.

It answers:

**"Are we building the right product?"**

**Examples:**
- Functional testing.
- System testing.
- User Acceptance Testing (UAT).
- Beta testing.

Validation generally involves executing the software.

### 4. Differences

| Verification | Validation |
|---|---|
| Checks development against specifications | Checks software against user needs |
| Are we building the product right? | Are we building the right product? |
| Mainly static activities | Mainly dynamic testing |
| Does not necessarily execute software | Usually executes software |
| Reviews requirements, design, and code | Tests the developed application |
| Helps prevent defects | Helps identify defects in working software |

### 5. Practical Example

Consider an online banking application.

**Verification:**
- Review whether the login module follows the security requirements.
- Check whether password hashing is implemented correctly.
- Review the database design.

**Validation:**
- Test whether a user can successfully log in.
- Check whether money transfers work correctly.
- Verify whether the user receives the correct transaction confirmation.

### 6. Importance

1. Improves software quality.
2. Reduces development errors.
3. Ensures compliance with requirements.
4. Reduces maintenance costs.
5. Improves customer satisfaction.
6. Helps develop reliable and secure systems.

### 7. Conclusion

Verification and Validation complement each other. Verification ensures that software is developed according to specifications, while Validation ensures that the final software meets user expectations.

---

## Question 5: What is SRS? Explain its characteristics, major components, and importance.

### Answer:

### 1. Introduction

SRS (Software Requirements Specification) is a formal document that describes the functional and non-functional requirements of a software system.

It defines what the software should do and the constraints under which it must operate.

### 2. Major Components of SRS

**1. Introduction**
- Purpose of the software.
- Project scope.
- Definitions and references.

**2. Overall Description**
- Product perspective.
- User characteristics.
- Operating environment.
- System constraints.

**3. Functional Requirements**

Describe the operations and features that the system must provide.

**Examples:**
- User registration.
- Login and authentication.
- Payment processing.
- Report generation.

**4. Non-Functional Requirements**

Describe quality attributes and system constraints.

**Examples:**
- Performance.
- Security.
- Scalability.
- Reliability.
- Availability.
- Maintainability.

**5. External Interface Requirements**
- User interfaces.
- Hardware interfaces.
- Software interfaces.
- Communication interfaces.

**6. Constraints and Assumptions**
- Technology restrictions.
- Legal requirements.
- Business rules.
- Operating limitations.

### 3. Characteristics of a Good SRS

A good SRS should be:

1. Correct: Represents actual stakeholder needs.
2. Complete: Includes all necessary requirements.
3. Consistent: Contains no conflicting requirements.
4. Unambiguous: Each requirement has only one interpretation.
5. Verifiable: Requirements can be tested.
6. Traceable: Requirements can be tracked throughout development.
7. Modifiable: Easy to update when requirements change.

### 4. Difference Between BRD, PRD, and SRS

| Document | Purpose |
|---|---|
| BRD | Describes business goals and requirements |
| PRD | Describes product features and expected behavior |
| SRS | Describes detailed software requirements |

### 5. Importance of SRS

1. Provides a clear understanding of project requirements.
2. Acts as a reference for developers and testers.
3. Reduces misunderstandings.
4. Helps estimate cost and development time.
5. Supports system design and testing.
6. Helps control scope changes.

### 6. Practical Example

For an online admission system, an SRS may specify:

- Students can create accounts.
- Students can submit admission applications.
- Administrators can review applications.
- The system must protect personal information.
- The system should respond within an agreed performance target.

### 7. Conclusion

SRS is a fundamental document in software engineering. A well-prepared SRS reduces ambiguity, improves communication, and provides a foundation for designing, developing, and testing reliable software.

---

## Question 6: What is Software Testing? Explain different levels and types of software testing with examples.

### Answer:

### 1. Introduction

Software Testing is the process of evaluating a software application to identify defects and verify whether it satisfies specified requirements.

The main objectives are to improve software quality, reliability, security, and performance.

### 2. Levels of Software Testing

**1. Unit Testing**

Tests individual functions, methods, or components independently.

Example: Testing a C# method that calculates the total price of an order.

**2. Integration Testing**

Tests communication and data exchange between multiple modules.

Example: Testing whether the order module correctly communicates with the payment module.

**3. System Testing**

Tests the complete integrated application against system requirements.

Example: Testing an entire e-commerce application.

**4. Acceptance Testing**

Checks whether the software satisfies business and user requirements.

Example: A customer verifies that the application meets the agreed requirements before release.

### 3. Types of Software Testing

| Testing Type | Purpose |
|---|---|
| Functional Testing | Checks application features |
| Regression Testing | Ensures existing features still work after changes |
| Smoke Testing | Checks basic critical functionality |
| Sanity Testing | Checks a specific changed area |
| Performance Testing | Measures speed and responsiveness |
| Load Testing | Tests behavior under expected user load |
| Stress Testing | Tests behavior beyond normal operating limits |
| Security Testing | Identifies security weaknesses |
| Usability Testing | Evaluates user experience |

### 4. Manual vs. Automation Testing

| Manual Testing | Automation Testing |
|---|---|
| Tests performed by humans | Tests executed using tools/scripts |
| No test automation scripts required | Requires automation scripts |
| Useful for exploratory testing | Useful for repetitive regression testing |
| Can be slower for repeated execution | Faster for repeated execution |
| Example: Manual UI testing | Example: Selenium or Playwright |

### 5. Software Testing Process

1. Requirement Analysis.
2. Test Planning.
3. Test Case Development.
4. Test Environment Setup.
5. Test Execution.
6. Defect Reporting.
7. Retesting and Regression Testing.
8. Test Closure.

### 6. Importance of Software Testing

1. Identifies software defects.
2. Improves application reliability.
3. Protects data and system security.
4. Ensures requirements are satisfied.
5. Reduces production failures.
6. Improves user satisfaction.

### 7. Conclusion

Software Testing is essential throughout the development lifecycle. Different testing levels and techniques help ensure that software is functionally correct, secure, reliable, and ready for production.

---

## Question 7: Explain the Spiral Model. Why is it called a risk-driven model? Discuss its advantages and disadvantages.

### Answer:

### 1. Introduction

The Spiral Model is a risk-driven SDLC model that combines iterative development with systematic risk analysis. It develops software through repeated cycles called spirals.

It is particularly suitable for large, complex, and high-risk software projects.

### 2. Four Main Activities of the Spiral Model

**1. Planning and Objective Setting**
- Define project objectives.
- Identify requirements.
- Determine alternative solutions.
- Establish constraints.

**2. Risk Analysis**
- Identify technical and business risks.
- Evaluate potential problems.
- Develop strategies to reduce risks.
- Create prototypes when necessary.

**3. Engineering and Development**
- Design the system.
- Implement the required features.
- Perform testing.
- Develop the next software version.

**4. Customer Evaluation and Planning**
- Obtain customer feedback.
- Evaluate the completed iteration.
- Identify necessary improvements.
- Plan the next development cycle.

### 3. Spiral Model Diagram

**Spiral Development Cycle**

```text
1. Planning
   Objectives and requirements
          |
          v
2. Risk Analysis
   Identify and reduce risks
          |
          v
3. Engineering
   Design, code and test
          |
          v
4. Evaluation
   Customer feedback and next plan
          |
          v
   Next Spiral / Iteration
          |
          └──── Repeat the cycle
```

### 4. Why Is It Called Risk-Driven?

The Spiral Model is called risk-driven because risk analysis is a major activity in every development cycle.

For example, in an online banking project, security risks, transaction failures, data loss, and performance problems must be identified and addressed before moving forward.

### 5. Advantages

1. Strong risk management.
2. Supports changing requirements.
3. Suitable for complex systems.
4. Continuous customer feedback.
5. Early identification of technical problems.

### 6. Disadvantages

1. Expensive to implement.
2. Requires experienced risk analysts.
3. Complex project management.
4. Not suitable for small projects.
5. Development time may increase due to repeated risk analysis.

### 7. Applications

- Banking systems.
- Defense software.
- Healthcare systems.
- Large enterprise applications.
- Mission-critical software.

### 8. Conclusion

The Spiral Model is useful when project risks are high and requirements may evolve. Its continuous risk analysis helps reduce uncertainty and improve software reliability.

---

## Question 8: What is Software Maintenance? Explain its types and importance with examples.

### Answer:

### 1. Introduction

Software Maintenance is the process of modifying, updating, and improving software after deployment to correct defects, adapt to environmental changes, enhance functionality, and prevent future problems.

Software maintenance is an essential part of the SDLC because software must continue to meet changing user and business requirements.

### 2. Types of Software Maintenance

**1. Corrective Maintenance**

Fixes defects discovered after software deployment.

Example: Fixing a bug that causes incorrect payment calculations.

**2. Adaptive Maintenance**

Modifies software to work with changes in its operating environment.

Example: Updating an application to support a new operating system or database version.

**3. Perfective Maintenance**

Improves software functionality, performance, usability, or maintainability.

Example: Adding a new reporting feature or improving database query performance.

**4. Preventive Maintenance**

Makes changes to reduce the possibility of future problems.

Example: Refactoring poorly structured code and updating outdated dependencies.

### 3. Comparison

| Type | Main Objective | Example |
|---|---|---|
| Corrective | Fix existing defects | Fix login bug |
| Adaptive | Adjust to environmental changes | Support new OS |
| Perfective | Improve existing software | Add reporting feature |
| Preventive | Prevent future issues | Refactor code |

### 4. Importance of Software Maintenance

1. Ensures continued software reliability.
2. Fixes security vulnerabilities.
3. Improves performance.
4. Supports changing user requirements.
5. Reduces future technical problems.
6. Extends software lifespan.

### 5. Practical Example

Consider an online banking application after deployment:

- Corrective: Fix an incorrect transaction status.
- Adaptive: Update the application for a new banking API.
- Perfective: Add a transaction history filter.
- Preventive: Refactor outdated transaction processing code.

### 6. Conclusion

Software maintenance ensures that deployed applications remain secure, reliable, efficient, and relevant. It is not simply bug fixing; it also includes adaptation, improvement, and prevention.

---

## Question 9: What is the difference between Agile and Waterfall? Which one would you choose for a modern software development project and why?

### Answer:

### 1. Introduction

Agile and Waterfall are two widely used approaches to software development. Both aim to deliver quality software, but they differ in their development processes, flexibility, customer involvement, and delivery strategies.

### 2. Waterfall Approach

Waterfall follows a sequential process where requirements, design, implementation, testing, and deployment are performed in defined stages.

It is suitable when requirements are clear, stable, and unlikely to change.

### 3. Agile Approach

Agile follows an iterative and incremental approach where software is developed in small releases with continuous testing and customer feedback.

It is suitable when requirements change frequently.

### 4. Comparison

| Criteria | Waterfall | Agile |
|---|---|---|
| Development | Sequential | Iterative and incremental |
| Requirements | Stable | Flexible |
| Customer Involvement | Mainly at defined stages | Continuous |
| Delivery | Usually after major development | Frequent releases |
| Testing | Generally after implementation | Throughout development |
| Change Management | Difficult | Easier |
| Documentation | Usually extensive | As needed |
| Risk Discovery | May occur later | Earlier through iterations |
| Best Use | Fixed-scope projects | Evolving products |

### 5. Practical Example

Suppose a company wants to develop a new e-commerce platform.

**Using Waterfall:**
- Complete all requirements first.
- Design the entire application.
- Develop all modules.
- Test the complete application.
- Deploy the application.

**Using Agile:**
- Develop authentication first.
- Release product management next.
- Add cart and checkout.
- Integrate payments.
- Collect feedback and improve features.

### 6. Which Approach Would I Choose?

As a software engineer, I would generally prefer Agile for a modern product-development project when requirements are expected to evolve.

**Reasons:**
1. It allows faster delivery of useful features.
2. Customer feedback can be incorporated continuously.
3. Problems can be identified earlier.
4. Development priorities can change based on business needs.
5. Smaller releases make progress easier to evaluate.

However, for projects with fixed requirements, strict contractual obligations, or highly regulated documentation needs, Waterfall or a suitable hybrid approach may be more appropriate.

### 7. Conclusion

Both approaches have advantages and limitations. The correct choice depends on project requirements, risk, complexity, customer involvement, and organizational constraints.

---

## Question 10: Explain the importance of Risk Management and Feasibility Study in SDLC.

### Answer:

### 1. Introduction

Risk Management and Feasibility Study are important activities during software project planning.

A Feasibility Study evaluates whether a project is practical and achievable, whereas Risk Management identifies and reduces potential problems that may affect project success.

### 2. Feasibility Study

A feasibility study determines whether a proposed software project can be successfully developed and operated.

**Types of Feasibility:**

1. Technical Feasibility: Checks whether the required technology, infrastructure, and technical expertise are available.
2. Economic Feasibility: Evaluates whether the expected benefits justify development and operational costs.
3. Operational Feasibility: Determines whether the system can be effectively used within the organization.
4. Legal Feasibility: Checks compliance with relevant laws, regulations, and licensing requirements.
5. Schedule Feasibility: Determines whether the project can be completed within the required timeline.

### 3. Risk Management

Risk Management is the process of identifying, analyzing, prioritizing, and controlling potential risks throughout software development.

**Main Steps:**

1. Risk Identification: Identify possible project risks.
2. Risk Analysis: Evaluate their probability and impact.
3. Risk Prioritization: Rank risks according to severity.
4. Risk Mitigation: Develop plans to reduce risks.
5. Risk Monitoring: Continuously track identified risks.

### 4. Common Software Project Risks

| Risk | Possible Impact | Mitigation |
|---|---|---|
| Requirement changes | Scope and schedule increase | Requirement management |
| Security vulnerabilities | Data breaches | Security testing |
| Technology failure | Development delays | Technical evaluation |
| Budget shortage | Project interruption | Cost estimation |
| Staff turnover | Knowledge loss | Documentation and knowledge sharing |
| Performance issues | Poor user experience | Load and performance testing |

### 5. Importance

- Reduces project failure probability.
- Improves planning and resource allocation.
- Controls development costs.
- Identifies technical limitations early.
- Improves project reliability.
- Supports informed decision-making.

### 6. Practical Example

Suppose an organization plans to develop an online payment system.

Before development, the team evaluates:

- Whether the selected technology supports secure transactions.
- Whether the development cost fits the budget.
- Whether payment gateway integration is technically possible.
- Whether legal and security requirements can be satisfied.
- Whether transaction failures and data breaches can be prevented.

### 7. Conclusion

Feasibility Study helps determine whether a project should proceed, while Risk Management helps ensure that identified risks are controlled throughout development. Both contribute significantly to successful software project delivery.

---