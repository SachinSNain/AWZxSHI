# SYNAPSE - Requirements Document
**Project:** AI Debugging Intelligence Platform for Bootcamps  
**Team:** awzxshi     
**Hackathon:** AWS AI for Bharat - PS01 (AI for Learning & Developer Productivity)  
**Version:** 1.0 MVP  
**Date:** February 2025

---

## 1. PROJECT OVERVIEW

### Problem Statement
Bootcamp instructors lack visibility into which programming concepts cause student struggles until assignment submissions occur—by which point intervention is too late. Students debug through trial-and-error without understanding their behavioral patterns, resulting in wasted time, poor learning outcomes, and unemployable graduates. The Indian market faces a critical employability crisis: 72% of CS graduates are deemed "not employable in software roles," with debugging skills frequently cited as a critical gap in technical interviews.

### Solution: SYNAPSE
Synapse is a two-sided debugging intelligence platform that connects student debugging behavior to instructor curriculum optimization. The system records every debugging attempt, surfaces struggle patterns in real-time, and creates a feedback loop between individual learning and cohort-wide curriculum improvement.

### Core Innovation: Three-Tier Error Detection
The platform employs a cascading intelligence architecture:
- **Tier 1 (Local):** 70% of errors are caught through pattern matching within the VS Code extension with <100ms latency, requiring no network calls
- **Tier 2 (Lambda):** 20% of errors require server-side abstract syntax tree analysis for complex control flow patterns with <200ms latency
- **Tier 3 (Bedrock AI):** 10% of errors demand deep natural language explanations via Claude models for novel or ambiguous patterns with <3s latency

This architecture ensures instant feedback for common errors while reserving expensive AI analysis for genuinely complex cases, optimizing both cost and user experience.

---

## 2. USER PERSONAS

### Persona 1: Student (Primary User)
**Role:** Bootcamp learner writing Python code assignments  
**Primary Goals:**
- Understand WHY errors occur, not just receive fixes
- Identify personal debugging weaknesses and patterns
- Build conceptual mastery through targeted practice
- Reduce time spent on repetitive debugging mistakes

**Pain Points:**
- Copy-pasting AI solutions without understanding root causes
- Spending hours on preventable errors due to lack of pattern awareness
- No visibility into debugging style effectiveness (trial-and-error vs. systematic approaches)

### Persona 2: Instructor (Secondary User)
**Role:** Bootcamp curriculum designer and teacher  
**Primary Goals:**
- Identify which concepts cause cohort-wide struggles in real-time
- Flag at-risk students before they fail assignments
- Optimize teaching order based on data-driven dependency insights
- Reduce time spent explaining the same bugs repeatedly

**Pain Points:**
- Explaining identical bugs (None handling, async/await) 50+ times per cohort
- No early warning system for struggling students
- Curriculum decisions based on intuition rather than data

---

## 3. FUNCTIONAL REQUIREMENTS

### 3.1 VS Code Extension (Student-Facing Tool)

#### Real-Time Error Detection & Behavioral Tracking
The extension shall monitor Python files continuously and detect errors before code execution. When an error pattern is recognized, the system shall display:
- Confidence score indicating detection accuracy
- Root cause explanation (not just the surface error message)
- Historical context showing the student's previous attempts with this error type
- Comparison to cohort performance on the same error pattern

#### Debugging Time-Travel (Session Replay)
The system shall record every code change, cursor position, and error state during debugging sessions. Students must be able to replay their debugging timeline chronologically to visualize their problem-solving approach. The replay feature shall display:
- Complete timeline of all code modifications
- Duration spent on each attempt
- Which approaches failed and which succeeded
- Pattern recognition insights (e.g., "You debug 23% slower than average using trial-and-error")

#### Debugging DNA Profiles
The system shall classify each student's debugging style into one of three categories:
- **Trial-and-Error:** Characterized by many random code changes with minimal error message engagement
- **Systematic:** Methodical elimination approach with debugger usage and thorough error analysis
- **Visual:** Heavy reliance on print statements and console inspection

The classification shall adapt over time based on accumulated session data and provide actionable feedback on debugging efficiency.

#### Predictive Bug Prevention (Cohort Intelligence)
The system shall warn students BEFORE errors crash their code by analyzing patterns from cohort data. When a student writes code matching a high-frequency crash pattern, the extension shall display:
- Confidence percentage based on cohort occurrence rate (e.g., "73% of students crash here")
- Common cause of the predicted error
- Link to relevant quiz or learning resource

#### Adaptive Quiz System
The system shall unlock quizzes dynamically based on individual debugging patterns, not a fixed curriculum. Quiz unlock logic shall require:
- Minimum three occurrences of a specific error type
- Completion of prerequisite quizzes (defined in manual dependency graph)
- Time-based spaced repetition scheduling using the SuperMemo 2 algorithm

Students must complete unlocked quizzes before assignment submission is permitted (bootcamp enforcement).

#### Weekly Debugging Reports
The system shall generate personalized weekly summaries containing:
- Total bugs fixed with trend comparison to previous weeks
- Average time-to-fix with improvement metrics
- Quiz completion rate and concept mastery levels
- Identified struggle areas with recommended learning paths

#### Assignment Submission Gating
The system shall integrate with bootcamp LMS platforms to enforce quiz completion before assignment submission. The integration shall:
- Expose a REST API endpoint for LMS platforms to query student quiz completion status
- Return a boolean indicating whether student has completed required quizzes for a given assignment
- Provide a list of pending quizzes with completion requirements if submission is blocked
- Support webhook notifications when quiz requirements are met
- Allow bootcamp administrators to configure quiz prerequisites per assignment
- Display clear messaging to students about pending requirements within the VS Code extension

### 3.2 Instructor Dashboard (Web Application)

#### Real-Time Cohort Analytics
The dashboard shall display a live heatmap showing which programming concepts cause the most cohort-wide debugging attempts. For each concept, instructors must see:
- Total debugging attempts across all students
- Average time-to-fix in minutes
- Percentage of students struggling (defined as above-average attempt count)
- Severity classification (low, medium, high, critical) based on thresholds

#### At-Risk Student Detection
The system shall automatically flag students exhibiting unusual struggle patterns. Detection criteria shall include:
- Debugging speed 3x slower than cohort average
- Repeated failures on foundational concepts
- Quiz completion rate below 50%
- Zero improvement trend over two consecutive weeks

Each flagged student entry shall display the specific reason for the alert and suggested intervention actions.

#### Mastery Tracking
Instructors shall view concept mastery distribution across the cohort, showing:
- Number of students with mastery below 30% (struggling)
- Number of students between 30-70% (developing)
- Number of students above 70% (proficient)
- Trend data comparing current week to previous periods

#### Curriculum Optimization Insights
The dashboard shall provide data-driven recommendations for teaching order by analyzing:
- Prerequisite concept dependencies (manually defined)
- Actual student struggle sequences (data-discovered patterns)
- Time-to-mastery for different concept orderings
- Correlation between mastery of prerequisite concepts and success rates

### 3.3 Intelligence Engine (Backend System Behavior)

#### Three-Tier Routing Logic
The backend shall route error analysis requests through three progressive tiers based on confidence thresholds and error complexity. The system shall:
- Attempt local pattern matching first (Tier 1) with no network calls
- Escalate to Lambda AST analysis (Tier 2) when local confidence is insufficient
- Invoke Bedrock AI (Tier 3) only for novel patterns or when explicit detailed explanations are requested
- Track tier usage metrics to optimize routing thresholds over time
- Maintain target distribution: 70% Tier 1, 20% Tier 2, 10% Tier 3

#### Multi-Model Selection for Bedrock
When Tier 3 is invoked, the system shall select the appropriate Claude model based on error complexity, code length, and pattern novelty. The system shall optimize for cost efficiency while maintaining explanation quality.

#### Session Recording & Storage
The system shall capture complete debugging sessions including:
- Every code modification with timestamp and diff from previous state
- Cursor position and active file context
- Error states and resolution outcomes
- Duration metrics for each debugging attempt

Code snapshots shall be compressed and stored with automatic expiration after six months. Deduplication shall minimize storage by storing only incremental changes between snapshots.

#### Cohort Pattern Aggregation
The system shall aggregate session data hourly to build cohort intelligence. Aggregation shall identify:
- Error patterns occurring in 10+ student sessions (high-confidence patterns)
- Common debugging approaches that correlate with faster resolution
- Concept mastery rates across the cohort
- Students whose performance deviates significantly from cohort norms

#### Manual Curriculum Management
The system shall support human-verified quiz content only (no LLM generation in MVP). Quiz authoring tools shall allow instructors to:
- Create multiple-choice, code-completion, and true-false questions
- Define prerequisite dependencies between quizzes
- Set unlock criteria based on error occurrence thresholds
- Version control quiz content with review workflows

### 3.4 Integration Requirements

#### VS Code Extension to Backend Communication
The system shall support dual communication protocols:
- **REST API:** For synchronous operations including authentication, quiz retrieval, session submission, and analytics queries
- **WebSocket API:** For real-time updates including live cohort analytics, instructor notifications, and predictive warnings based on fresh cohort data
- All API requests shall include JWT authentication tokens with automatic refresh handling
- The extension shall implement exponential backoff retry logic for failed requests

#### Offline Mode & Data Synchronization
The system shall function in offline mode when network connectivity is unavailable:
- Local error detection (Tier 1) shall continue without interruption
- Session recording shall queue data locally using IndexedDB or similar persistent storage
- Upon reconnection, queued sessions shall sync automatically in chronological order
- Conflict resolution shall prioritize server state for quiz progress and cohort data
- Students shall receive visual indicators of sync status within the extension

---

## 4. NON-FUNCTIONAL REQUIREMENTS

### Performance & Latency
- Tier 1 local pattern matching shall complete in under 100ms for 95% of requests (p95)
- Tier 2 Lambda AST analysis shall complete in under 200ms for 95% of requests (p95)
- Tier 3 Bedrock analysis shall complete in under 3 seconds for 95% of requests (p95)
- VS Code extension shall remain responsive during background session recording with <50ms UI thread blocking
- Instructor dashboard shall load cohort analytics within 2 seconds (p95)
- API Gateway response time shall be under 100ms for 99% of requests (p99)

### Scalability
- The system shall support 1,000 concurrent students during MVP pilot phase
- Each student may generate up to 200 debugging sessions per month
- The architecture shall handle burst traffic of 2,000 requests per second
- Database queries shall complete within 500ms at 10x expected load

### Availability & Reliability
- The VS Code extension shall function offline when network connectivity is lost, queuing session data for synchronization upon reconnection
- Lambda cold starts shall be mitigated through warm-up strategies to maintain sub-1-second response times
- The system shall maintain 99.5% uptime during business hours (9 AM - 9 PM IST)

### Data Privacy & Retention
- Students shall own all code they write; the platform stores code temporarily for replay functionality
- Code snapshots shall be automatically deleted after six months unless students opt for extended retention
- Cohort analytics shall anonymize student identifiers before aggregation
- Instructors shall view only aggregated patterns, not individual student code without explicit consent
- Students shall have the right to export or delete their data at any time

### Security & Authentication
- All users shall authenticate via AWS Cognito with email verification required
- API requests shall be validated using JWT access tokens with 1-hour expiration
- Refresh tokens shall be issued with 30-day expiration for seamless re-authentication
- Student code snapshots shall be encrypted at rest using AWS KMS with automatic key rotation
- Rate limiting shall enforce tiered limits:
  - Tier 1 (local): No limit (client-side only)
  - Tier 2 (Lambda): 100 requests per minute per student
  - Tier 3 (Bedrock): 20 requests per minute per student
  - API Gateway: 1000 requests per minute per student for all endpoints
- All data in transit shall use TLS 1.3 encryption

### Cost Optimization
- Monthly operational cost target: Under ₹10,000 for 1,000 students (approximately ₹10 per student or $0.12 USD)
- Average cost per student for 200 debugging sessions per month: ₹5.30
- Bedrock usage shall be limited to 10% of total error detections through intelligent tier routing
- Code snapshot storage shall employ compression achieving 70-80% size reduction
- Serverless architecture shall eliminate idle compute costs
- DynamoDB shall use on-demand billing to avoid over-provisioning
- S3 lifecycle policies shall automatically archive cold data to Glacier after 90 days

---

## 5. DATA MODEL OVERVIEW

### 5.1 Core Entities

**Student**
- Primary Key: `studentId` (UUID)
- Attributes: `email`, `name`, `cohortId`, `bootcampId`, `enrollmentDate`, `debuggingStyle`, `masteryProfile` (Map), `createdAt`, `updatedAt`
- Relationships: Belongs to one Cohort, has many DebuggingSessions, has many QuizProgress records

**DebuggingSession**
- Primary Key: `sessionId` (UUID)
- Sort Key: `timestamp` (Unix epoch milliseconds)
- Attributes: `studentId`, `errorType`, `codeSnapshotS3Key`, `attempts` (List), `durationMs`, `resolutionApproach`, `tierUsed`, `expirationTime` (TTL)
- Relationships: Belongs to one Student

**QuizProgress**
- Composite Key: `studentId` (Partition), `quizId` (Sort)
- Attributes: `completionDate`, `score`, `difficulty`, `nextReviewDate`, `repetitionCount`, `easinessFactor`, `masteryLevel`
- Relationships: Belongs to one Student, references one Quiz

**CohortAnalytics**
- Composite Key: `cohortId` (Partition), `date` (Sort, format: YYYY-MM-DD)
- Attributes: `conceptStruggles` (List), `averageTimeToFix` (Map), `masteryRates` (Map), `atRiskStudents` (List), `totalSessions`, `totalStudents`
- Relationships: Aggregates data from one Cohort

**Quiz**
- Primary Key: `quizId` (UUID)
- Attributes: `conceptId`, `difficulty`, `questions` (List), `dependencyMap` (List of prerequisite conceptIds), `humanVerified` (Boolean), `version`, `createdBy`, `createdAt`
- Relationships: Targets one Concept, has many QuizProgress records

**Cohort**
- Primary Key: `cohortId` (UUID)
- Attributes: `bootcampId`, `name`, `startDate`, `endDate`, `instructorIds` (List), `studentCount`
- Relationships: Has many Students, has many CohortAnalytics records

### 5.2 Key Relationships

```
Bootcamp (1) ──→ (N) Cohort
Cohort (1) ──→ (N) Student
Cohort (1) ──→ (N) CohortAnalytics (daily aggregation)
Student (1) ──→ (N) DebuggingSession
Student (1) ──→ (N) QuizProgress
Quiz (N) ──→ (1) Concept
Quiz (1) ──→ (N) QuizProgress
```

### 5.3 Access Patterns

**Student Queries:**
- Get student profile by studentId
- Get all debugging sessions for a student (sorted by timestamp)
- Get quiz progress for a student
- Get next quizzes due for review (using nextReviewDate GSI)

**Instructor Queries:**
- Get all students in a cohort
- Get cohort analytics for date range
- Get at-risk students in a cohort
- Get concept mastery distribution across cohort

**System Queries:**
- Get all sessions for a cohort in time range (using cohortId-timestamp GSI)
- Get quizzes by concept and difficulty (using conceptId-difficulty GSI)
- Get expired sessions for cleanup (using TTL)

---

## 6. AWS SERVICE REQUIREMENTS

The following AWS services are required for system functionality:

### Core Infrastructure
- **AWS Lambda:** Serverless compute for Tier 2 AST analysis, Tier 3 Bedrock invocation, quiz logic, and cohort aggregation functions
- **Amazon DynamoDB:** NoSQL database for debugging sessions, student profiles, quiz progress, quiz content, and cohort analytics with on-demand billing
- **Amazon S3:** Object storage for compressed code snapshots and instructor analytics reports with lifecycle policies for automatic archival
- **Amazon API Gateway:** REST API for synchronous requests and WebSocket API for real-time session updates with request validation and rate limiting
- **Amazon Cognito:** User authentication and authorization with custom attributes for student roles, cohort assignments, and bootcamp affiliations

### AI/ML Services
- **Amazon Bedrock:** Access to Claude 3 Haiku, Sonnet, and Opus models for Tier 3 natural language error explanations and complex debugging analysis

### Monitoring & Operations
- **Amazon CloudWatch:** Centralized logging, custom metrics for tier routing usage, and cost anomaly detection alarms
- **AWS X-Ray:** Distributed tracing for debugging the three-tier error detection pipeline and identifying performance bottlenecks
- **Amazon CloudFront:** Content delivery network for instructor dashboard static assets with caching for optimal load times

### Security & Compliance
- **AWS IAM:** Fine-grained access control with separate roles for Lambda execution, API Gateway invocation, and student data access
- **AWS KMS:** Encryption key management for code snapshots and sensitive configuration data
- **AWS Secrets Manager:** Secure storage for API keys, JWT signing keys, and third-party integration credentials

---

## 7. MVP SCOPE & CONSTRAINTS

### Included in MVP (8-Week Timeline)
- **Language Support:** Python only (versions 3.11+)
- **Error Coverage:** Top 20 Python errors with focus on 5 most common (AttributeError, TypeError, IndexError, KeyError, NameError)
- **Manual Curriculum:** 100 human-verified quiz questions covering Top 20 Python errors with manually curated dependency graphs
- **Student Features:** Real-time detection, debugging replay, adaptive quizzes, DNA profiling, weekly reports, assignment submission gating
- **Instructor Features:** Cohort heatmap, at-risk flagging, mastery tracking, curriculum optimization insights
- **Pilot Scale:** 500-1000 students across 5 bootcamp cohorts

### Explicitly Out of Scope (Post-MVP)
- Multi-language support (JavaScript, Java, C++)
- LLM-generated quiz content (manual curation only for trust-building)
- Advanced machine learning for debugging style prediction (rule-based classification sufficient for MVP)
- Cross-bootcamp cohort comparison and benchmarking
- Mobile application for iOS/Android
- Git integration for collaborative debugging sessions
- IDE support beyond VS Code (IntelliJ, PyCharm)

### Success Metrics (MVP Validation)

**Student Engagement:**
- 80% of students complete recommended quizzes within 48 hours
- Average debugging time-to-fix decreases by 30% over 4 weeks
- 70% of students achieve mastery (>70% quiz score) on Top 10 Python errors

**Instructor Adoption:**
- 90% of instructors log in to dashboard at least 2x per week
- 75% of instructors implement at least one curriculum adjustment based on insights
- 60% of instructors schedule interventions for at-risk students

**System Performance:**
- 95% of error detections complete within SLA (<100ms local, <200ms Lambda, <3s AI)
- System maintains 99.5% uptime during bootcamp hours (9 AM - 9 PM IST)
- Average cost per student remains under ₹6/month

**Learning Outcomes:**
- 50% reduction in repeated errors of same type after quiz completion
- 40% improvement in debugging approach (shift from trial-and-error to systematic)
- 25% increase in concept mastery rates compared to cohorts without SYNAPSE

**Business Metrics:**
- 3 bootcamps pilot SYNAPSE within 6 months of MVP launch
- 500 active students using platform within 3 months
- 85% student retention (continue using after first week)
- Net Promoter Score (NPS) > 40 from students and instructors

---

## 8. BOOTCAMP INTEGRATION REQUIREMENTS

### Assignment Submission Enforcement
Bootcamps shall integrate Synapse into their learning management systems to block assignment submissions until prerequisite quizzes are completed. The integration shall support:
- Bulk student enrollment via CSV import
- Custom quiz prerequisite mapping per assignment
- SSO via SAML 2.0 or OAuth 2.0 (future)
- Webhook notifications for student milestone achievements

### Reporting & Compliance
The system shall provide bootcamps with:
- Individual student progress reports exportable as PDF
- Cohort performance summaries for accreditation reporting
- Anonymized data exports for educational research (with consent)
- Audit logs for student data access and deletion requests

---

**END OF REQUIREMENTS DOCUMENT**

*This document defines the functional and non-functional requirements for Synapse MVP. Implementation details, API specifications, and database schemas are maintained in separate technical documentation.*