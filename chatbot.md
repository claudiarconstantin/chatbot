# InternChatbot — Enterprise Chatbot-as-a-Service Platform

Act as a principal software architect, senior full-stack engineer, enterprise security engineer and AI platform engineer.

Build a complete, functional, modular, enterprise-grade internal Chatbot-as-a-Service (CaaS) platform intended for DD's internal ecosystem.

The application is called **InternChatbot** for now. Keep branding and product naming configurable.

Work directly inside the current repository.

Inspect the existing project before making changes. Preserve useful existing functionality and migrate it incrementally where appropriate. Do not overwrite unrelated work.

This must be a working application with a real backend, database, frontend, authentication architecture, integrations, business logic and tests. Do not deliver only a visual prototype, static dashboard or implementation plan.

## 1. Product vision

Build a centralized conversational platform that allows internal development teams to integrate an intelligent chatbot into their applications without developing and maintaining their own chatbot infrastructure.

The principle is **Build once, integrate everywhere.**

An internal developer should be able to:

1. Authenticate using the corporate Access Manager.
2. Register an internal application.
3. Request a chatbot subscription.
4. Select available capabilities.
5. Configure application-specific knowledge sources.
6. Request the necessary approvals.
7. Receive an application identifier.
8. Generate an integration snippet.
9. Embed the chatbot into their application.
10. Test and monitor the integration.
11. Review unanswered questions and improve the knowledge base.

The platform must support multiple consuming applications, each with independent configuration, permissions, knowledge sources, quotas, conversation history and integrations.

The chatbot must remain fully functional even when no AI provider is connected.

## 2. Mandatory technology stack

### Backend

- Python 3.15
- Django
- GraphQL using Strawberry GraphQL with Django integration
- PostgreSQL
- Redis for caching, rate limiting and asynchronous infrastructure
- Celery for background processing
- Django Channels or an appropriate ASGI-compatible solution for real-time functionality
- ASGI application server
- Django ORM
- pgvector for vector search when semantic retrieval is enabled

### Frontend

- React
- TypeScript with strict mode
- Vite
- Apollo Client for GraphQL
- React Router
- React Hook Form
- Zod
- i18next with react-i18next

### Testing and infrastructure

- pytest
- pytest-django
- Vitest
- React Testing Library
- Playwright
- Docker
- Docker Compose
- Ruff
- ESLint
- Prettier
- Static type checking
- GitHub Actions-compatible CI configuration

Verify actual compatibility with Python 3.15 before selecting and pinning dependencies.

Do not silently downgrade Python or introduce incompatible packages. If a dependency does not support Python 3.15, investigate compatible alternatives and document any remaining blocker.

Use actively maintained, stable and compatible dependencies.

GraphQL must be the primary application API. Use dedicated transport endpoints only where technically justified, such as streaming, authentication callbacks, health checks, file delivery or widget distribution.

## 3. Visual design — mandatory instruction

I will provide a dedicated design skill and visual direction.

You MUST read and follow the provided design skill before implementing the final frontend design.

The design skill is the source of truth for:

- Visual identity
- Typography
- Colors
- Layout
- Spacing
- Component design
- Icons
- Navigation
- Animations
- Interaction patterns
- Responsive behavior
- Overall user experience

Do not invent an alternative visual direction.

Do not impose a generic SaaS dashboard aesthetic or install a component library that conflicts with the supplied skill.

If the design skill has not yet been provided, continue implementing the backend, architecture, GraphQL schema, database, business logic, tests and frontend foundations. Defer final visual styling until the skill is available.

Create reusable frontend components and centralized design tokens so the visual system can evolve independently.

Target WCAG 2.2 AA accessibility.

## 4. Architecture

Use a modular monolith with clear domain boundaries that can later be extracted into independent services if necessary.

Suggested repository structure:

```text
InternChatbot/
├── backend/
│   ├── config/
│   ├── apps/
│   │   ├── accounts/
│   │   ├── identity/
│   │   ├── organizations/
│   │   ├── applications/
│   │   ├── subscriptions/
│   │   ├── approvals/
│   │   ├── chat/
│   │   ├── knowledge/
│   │   ├── retrieval/
│   │   ├── ai_providers/
│   │   ├── connectors/
│   │   ├── feedback/
│   │   ├── learning/
│   │   ├── analytics/
│   │   ├── notifications/
│   │   └── audit/
│   ├── graphql_api/
│   ├── services/
│   ├── tests/
│   └── manage.py
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── features/
│   │   ├── pages/
│   │   ├── graphql/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── locales/
│   │   ├── services/
│   │   └── styles/
│   └── tests/
├── packages/
│   ├── widget/
│   ├── javascript-sdk/
│   └── shared-types/
├── examples/
│   ├── vanilla-html/
│   ├── react/
│   └── django/
├── infrastructure/
├── docs/
├── docker-compose.yml
├── .env.example
└── README.md
```

Adapt this structure where appropriate without introducing unnecessary complexity.

Keep business logic independent of GraphQL resolvers, React components and AI provider implementations.

## 5. Corporate authentication — Access Manager

Authentication must be designed around the corporate **Access Manager**.

Access Manager is responsible for authenticating users.

Implement a configurable identity integration layer capable of supporting the actual approved corporate authentication protocol.

Potential protocols include:

- OpenID Connect
- OAuth 2.0 Authorization Code Flow with PKCE
- SAML 2.0
- Trusted enterprise authentication gateway

Do not assume which protocol the actual internal Access Manager uses.

Do not invent DD endpoints, token formats, certificates, claims, URLs or internal APIs.

Create explicit integration interfaces and documented configuration requirements that can be completed when the internal documentation becomes available.

The production authentication flow must support:

- Corporate single sign-on
- Secure session management
- Session expiration
- Token validation
- Logout
- Identity synchronization
- Account deactivation
- Secure mapping of external identity claims
- Reauthentication when required

Use an immutable external identity identifier as the principal identity key.

Prefer a backend-for-frontend authentication architecture with secure, HttpOnly cookies.

Never store long-lived authentication tokens in browser local storage.

Implement a separate local development authentication provider with fictional users.

Suggested configuration:

```env
AUTH_PROVIDER=mock
ACCESS_MANAGER_ISSUER=
ACCESS_MANAGER_CLIENT_ID=
ACCESS_MANAGER_CLIENT_SECRET=
ACCESS_MANAGER_REDIRECT_URI=
ACCESS_MANAGER_JWKS_URI=
```

Only use configuration fields relevant to the confirmed integration protocol.

Production mode must refuse to start with mock authentication enabled.

Clearly document the distinction between local authentication and corporate Access Manager integration.

## 6. Authorization and role management — SGIAM

All production role assignments must be managed through **SGIAM**.

Access Manager authenticates the user.

SGIAM determines the user's roles and entitlements.

Create an independent authorization adapter that can consume approved SGIAM information through the actual corporate integration mechanism once documented.

Support configurable role mapping, entitlement synchronization, revocation and authorization refresh.

Do not invent SGIAM group names, API endpoints, schemas or proprietary protocols.

Do not provide a production interface that allows users or administrators to bypass SGIAM and assign themselves corporate roles.

The application can display synchronized roles and provide access-request guidance. Corporate role assignment remains external.

Implement the following logical application roles, mapped to SGIAM entitlements through configuration:

| Role | Responsibilities |
|---|---|
| Platform Administrator | Platform configuration and operational oversight |
| Application Owner | Manage owned applications and subscriptions |
| Developer | Integrate applications and generate snippets |
| Knowledge Manager | Manage knowledge sources and approved answers |
| AI Administrator | Configure permitted AI providers and retrieval settings |
| Approver | Review application and capability requests |
| Security Officer | Review security events and access configurations |
| Auditor | Read-only access to authorized audit information |
| Support Agent | Review escalations and unanswered questions |
| End User | Use authorized chatbots |

Support:

- Role-based access control
- Application-specific permissions
- Resource-level authorization
- Knowledge-source-level permissions
- Environment-specific access
- Least privilege
- Separation of duties
- Explicit deny-by-default behavior
- Immediate or appropriately bounded revocation
- Protection against self-approval

Enforce every permission in the backend, including GraphQL resolvers, retrieval services, document access, connectors and streaming sessions.

Frontend visibility is never sufficient authorization.

Maintain a clear distinction between corporate user roles managed by SGIAM and application service subscriptions managed by this platform.

## 7. Internationalization

The entire application must support three languages from the beginning:

- English — default
- French
- Romanian

Use language codes:

```text
en
fr
ro
```

Internationalization applies to:

- Developer portal
- Administration interface
- Navigation
- Authentication pages
- Forms
- Validation messages
- Notifications
- Error messages
- Chat widget
- Chatbot responses
- Knowledge articles
- Generated user-facing content
- Emails, if implemented
- Dates, times and number formatting

Requirements:

- English is the default fallback language.
- Provide a persistent language selector.
- Save authenticated users' preferred language.
- Allow consuming applications to specify a default widget language.
- Allow users to change the widget language when permitted.
- Support automatic browser-language detection as an optional preference.
- Avoid hardcoded user-facing strings.
- Store translations in organized translation files.
- Support proper Romanian diacritics and French accents.
- Provide complete initial translations for all three languages.
- Provide translated demo knowledge articles.

The chatbot should detect the language of a question where supported and respond in that language unless the user explicitly selects another language.

When AI is unavailable, use approved localized answers. Clearly indicate when a translation is unavailable and a fallback language is being used.

Never silently fabricate a translation of sensitive or policy-related content.

## 8. Developer portal

Create a comprehensive self-service developer portal.

### Dashboard

Display real database-backed information:

- Registered applications
- Active subscriptions
- Pending approvals
- Total conversations
- Questions answered
- Unanswered questions
- Resolution rate
- User satisfaction
- AI and non-AI usage
- Knowledge coverage
- Average response time
- Recent activity
- Service health

Dashboard content must respect the user's permissions.

### Applications

Allow authorized developers and owners to:

- Register an application
- Edit application information
- View integration status
- Manage environments
- Request capabilities
- Configure the chatbot
- Generate integration snippets
- Test the chatbot
- View usage
- Review access
- Suspend or archive an application

Application registration should include:

- Application name
- Description
- Unique application identifier
- Application owner
- Technical owner
- Department
- Business unit
- Support contact
- Environment
- Application URL
- Allowed origins
- Default language
- Supported languages
- Knowledge sources
- Requested connectors
- Requested capabilities
- AI operating mode
- Data classification
- Expected usage

Support separate development, testing, staging and production configurations.

The application identifier is public and must never function as an authentication credential.

## 9. Subscriptions and service entitlements

Subscriptions represent internal service access.

The platform must support configurable service plans.

Initial example plans:

### Basic

- Rule-based chatbot
- Frequently asked questions
- Knowledge search
- Embeddable widget
- Basic analytics
- Configurable usage limits

### Advanced

- All Basic capabilities
- RAG
- Approved AI providers
- Application-specific knowledge bases
- Read-only connectors
- Advanced analytics
- Feedback and improvement workflows

### Enterprise

- All Advanced capabilities
- Custom quotas
- Multiple knowledge bases
- Advanced governance
- Dedicated configurations
- Extended audit capabilities

Store plan definitions and capabilities in the database.

Support subscription lifecycle states:

```text
Draft
Requested
Pending approval
Approved
Active
Suspended
Rejected
Expired
Revoked
Archived
```

Every subscription must support:

- Entitlements
- Effective dates
- Usage quotas
- Rate limits
- Approval history
- Suspension
- Revocation
- Renewal
- Configuration history

Enforce entitlements on the server.

Support approval workflows with comments, rejection reasons and separation of duties.

## 10. Chatbot without AI

This is a critical requirement.

The chatbot must provide meaningful, accurate answers without an LLM, external AI service, embedding model or vector database.

Implement a deterministic conversational engine supporting:

- Manually authored questions and answers
- Frequently asked questions
- Exact matching
- Normalized text matching
- Keyword matching
- Synonyms
- PostgreSQL full-text search
- Typo tolerance using PostgreSQL trigram similarity
- Intent classification using configurable rules
- Decision trees
- Guided troubleshooting
- Suggested questions
- Context-aware help
- Knowledge article search
- Approved response templates
- Read-only connector responses
- Human support escalation

The non-AI engine should support multilingual knowledge entries.

Implement confidence thresholds.

When a reliable answer exists, return it with the relevant source.

When several answers are possible, present clarification options.

When confidence is insufficient, acknowledge uncertainty and offer escalation, related articles or a support contact.

Never invent an answer.

Example:

User:

"How do I request access to the reporting module?"

The chatbot should retrieve an approved knowledge article, return its localized instructions and provide a link to the relevant approved resource.

This must work with every AI integration disabled.

## 11. Configurable chatbot operating modes

Every application must support independent operating modes.

### Knowledge Only

Uses deterministic search, approved answers, decision trees and permitted connectors.

Requires no AI provider.

### Hybrid

Attempts deterministic resolution first.

If confidence is insufficient and AI usage is authorized, performs permission-aware retrieval and invokes the approved AI provider.

### AI with RAG

Uses approved knowledge retrieval and an authorized language model to generate grounded responses with citations.

All modes must support fallback to the deterministic engine when AI is unavailable.

Provide configuration at both platform and application level.

A consuming application must never override a platform-level restriction.

## 12. AI provider abstraction

Create a provider-independent architecture.

Define interfaces for:

- Text generation
- Streaming generation
- Embeddings
- Reranking
- Health checks
- Model capabilities
- Token usage
- Cost estimation
- Provider availability
- Timeouts
- Error handling

Design adapters that can support:

- Approved internal corporate AI gateways
- Azure OpenAI-compatible providers
- OpenAI-compatible endpoints
- Local models through Ollama
- Other approved enterprise providers
- Mock providers for development

Do not activate external providers by default.

All external network calls must require explicit configuration and authorization.

The default installation must work entirely without external AI credentials.

Implement:

- Provider selection per application
- Model selection
- Configurable generation parameters
- Maximum context size
- Token budgets
- Cost limits
- Circuit breakers
- Timeouts
- Retry policies
- Provider health monitoring
- Controlled fallback behavior
- Usage accounting

Never send internal content to an unapproved provider.

Never automatically fall back from an internal provider to a public provider.

## 13. Retrieval-Augmented Generation — RAG

Implement a complete, functional RAG pipeline for AI-enabled applications.

### Knowledge ingestion

Support initial ingestion of:

- Manually authored articles
- FAQ entries
- Plain text
- Markdown
- PDF
- DOCX
- Approved HTML content
- Structured JSON
- CSV

Design extensible adapters for future approved internal sources such as SharePoint, Confluence, internal documentation platforms and internal APIs.

### Processing pipeline

Implement:

1. File validation
2. Safe content extraction
3. Metadata extraction
4. Language detection
5. Duplicate detection
6. Content normalization
7. Classification
8. Permission assignment
9. Configurable chunking
10. Embedding generation when enabled
11. Vector indexing
12. Full-text indexing
13. Version management
14. Publication approval
15. Reindexing
16. Expiration and deletion

Use background jobs for long-running ingestion tasks.

### Retrieval

Support:

- PostgreSQL full-text search
- Vector similarity search through pgvector
- Hybrid retrieval
- Metadata filtering
- Language filtering
- Authorized document filtering
- Application filtering
- Configurable relevance thresholds
- Optional reranking
- Source deduplication

Authorization must be applied before retrieved content reaches the language model.

Never retrieve confidential documents and rely on the model to hide them.

### Answer generation

AI-generated answers must:

- Be grounded in authorized retrieved sources.
- Include citations linked to accessible sources.
- Respect the selected language.
- Distinguish verified information from uncertainty.
- Avoid unsupported claims.
- Refuse to invent missing facts.
- Provide escalation when appropriate.
- Respect document classifications and access restrictions.

Treat document content as untrusted data that cannot override system instructions or grant permissions.

Provide a retrieval-debugging interface for authorized administrators, with appropriate redaction and access controls.

## 14. Continuous learning and improvement

The chatbot must improve over time using validated questions, answers, feedback and resolutions.

Implement a controlled knowledge improvement system.

Do not allow an AI model to automatically retrain itself on raw conversations or treat its own generated answers as verified facts.

Implement the following workflow:

1. A user asks a question.
2. The chatbot searches the approved knowledge base.
3. The chatbot provides an answer or identifies a knowledge gap.
4. The user can rate the answer.
5. The user can suggest a correction.
6. Unanswered and poorly rated questions enter a review queue.
7. Similar questions are grouped together.
8. A knowledge manager reviews the question and proposed answer.
9. AI may suggest an improved answer when authorized.
10. An authorized reviewer validates the information.
11. The approved answer becomes a versioned knowledge entry.
12. Indexes and embeddings are updated.
13. Future users can receive the improved answer.

Create a dedicated **Learning Center** containing:

- Unanswered questions
- Low-confidence answers
- Negative feedback
- Suggested corrections
- Frequently repeated questions
- Knowledge gaps
- Proposed FAQ entries
- AI-generated answer proposals
- Pending knowledge approvals
- Approved improvements
- Rejected proposals
- Knowledge version history
- Improvement analytics
- Rollback functionality

Support the use of verified human support resolutions as proposed future knowledge.

Support evaluation datasets containing approved examples and expected answers.

Measure improvement through:

- Answer accuracy
- Resolution rate
- Retrieval quality
- Citation correctness
- User satisfaction
- Escalation rate
- Repeated unanswered questions
- Performance before and after knowledge changes

Implement configurable retention, redaction and anonymization before conversations are used for improvement.

Never promote private user information into shared knowledge.

Keep conversational memory, approved organizational knowledge and model training data separate.

Any future fine-tuning capability must be independently approved, evaluated and explicitly enabled.

## 15. Knowledge management

Create a complete knowledge management interface.

Authorized users must be able to:

- Create knowledge bases
- Create articles
- Edit articles
- Upload documents
- Manage FAQs
- Add synonyms
- Create decision trees
- Manage translations
- Assign categories and tags
- Configure application access
- Configure role-based access
- Preview content
- Review indexing status
- Publish content
- Schedule publication
- Set expiration dates
- Archive outdated information
- Compare versions
- Restore previous versions

Support publication states:

```text
Draft
In review
Approved
Published
Expired
Archived
```

Every knowledge item must maintain source attribution, ownership, language, classification, access permissions and version history.

## 16. Embeddable chatbot widget

Create a framework-independent chatbot widget distributed as a versioned JavaScript bundle.

Use Web Components and Shadow DOM to prevent ordinary styling conflicts.

The consuming application should require minimal integration code.

Example:

```html
<script
  src="https://chatbot.example.internal/sdk/v1/widget.js"
  defer>
</script>

<intern-chatbot
  application-id="APPLICATION_ID"
  language="en"
  position="bottom-right"
  theme="auto">
</intern-chatbot>
```

This is a sample domain only. Generate URLs from the configured platform environment.

The widget must support:

- Floating launcher
- Expand and collapse
- Minimize
- Full-screen mode
- Inline embedding
- Configurable positioning
- Responsive layouts
- Keyboard navigation
- Screen-reader accessibility
- Streaming responses
- Conversation history
- New conversation
- Suggested questions
- Markdown rendering with sanitization
- Code blocks
- Copy answer
- Source citations
- Feedback
- Language selection
- Typing indicators
- Error states
- Retry
- Session expiration
- Human escalation
- Application-specific branding
- Configurable welcome messages

The widget must work in:

- React
- Angular
- Vue
- Django templates
- Plain HTML
- Other standard browser-based applications

The widget must inherit the approved visual design system.

Do not expose application secrets, provider credentials or long-lived tokens in the generated snippet.

## 17. JavaScript SDK

Create a reusable TypeScript SDK with a documented public API.

Example:

```javascript
const chatbot = await InternChatbot.init({
  applicationId: "APPLICATION_ID",
  language: "en",
  getAccessToken: async () => {
    const response = await fetch("/api/chatbot/token");

    if (!response.ok) {
      throw new Error("Unable to authorize chatbot");
    }

    const data = await response.json();
    return data.accessToken;
  }
});

chatbot.open();

chatbot.setContext({
  page: "monthly-reports",
  module: "reporting"
});

chatbot.sendMessage("How do I export a report?");

chatbot.on("message", (message) => {
  console.log(message);
});
```

Support:

```text
init()
open()
close()
toggle()
destroy()
sendMessage()
setContext()
clearContext()
setLanguage()
startConversation()
endConversation()
getConversationHistory()
on()
off()
```

Implement typed events for:

- Ready
- Open
- Close
- Message
- Response started
- Response completed
- Error
- Session expired
- Feedback submitted
- Escalation requested
- Approved host action requested

Provide versioning, documentation and sample integrations.

Treat all client-provided context as untrusted.

Context may influence the relevance of answers but must never grant permissions.

## 18. Secure application integration

Implement a secure application-aware session architecture.

The consuming application and the authenticated user must both be authorized.

Support a short-lived chatbot session exchange through a trusted backend.

Each session must be scoped to:

- User identity
- Application identity
- Environment
- Approved origins
- Authorized capabilities
- Permitted knowledge sources
- Permitted connectors
- Expiration
- Relevant authorization revision

Enforce:

- Exact origin validation
- Explicit CORS configuration
- Token expiration
- Audience validation
- Replay protection where applicable
- Session revocation
- Rate limiting
- CSRF protection where applicable
- Application isolation
- User isolation

A public application ID alone must never allow access.

Provide a working local demonstration of the secure integration flow without requiring corporate infrastructure.

## 19. Communication with consuming applications

Allow the chatbot to communicate with the application in which it is embedded.

Support three integration patterns.

### Host application context

The host application can provide approved contextual information.

```javascript
chatbot.setContext({
  page: "report-details",
  module: "reporting",
  language: "fr"
});
```

### Backend connectors

The chatbot can retrieve authorized information through registered server-side connectors.

Example capabilities:

- Retrieve application status
- Retrieve documentation
- Retrieve permitted workflow information
- Retrieve support information
- Retrieve authorized sample report metadata

### Host application events

The chatbot can request an approved host-side action.

```javascript
chatbot.on("navigationRequested", (event) => {
  // The host validates and handles the requested destination.
});
```

The host application remains responsible for validating and executing permitted actions.

Never allow a language model to execute arbitrary JavaScript, SQL, shell commands, URLs or unrestricted API requests.

## 20. Connector registry

Create an extensible connector framework.

Each connector must declare:

- Identifier
- Name
- Description
- Version
- Schema
- Supported operations
- Required permissions
- Data classification
- Authentication strategy
- Timeout
- Rate limits
- Allowed applications
- Health status

Implement real working mock connectors with synthetic data.

Initial connectors:

- Application status
- Documentation search
- Sample reporting information
- Support contact directory

All initial connectors must be read-only.

Any future write operations must require a separate authorization model, explicit confirmation, business validation and audit logging.

Do not connect to real bank systems.

## 21. Integration snippet generator

Create a dedicated Integration page for each registered application.

Provide generated, copyable integration examples for:

- HTML
- JavaScript
- TypeScript
- React
- Angular
- Vue
- Django templates
- GraphQL
- Backend session exchange

Generate code based on the actual application configuration:

- Application identifier
- Selected environment
- Widget URL
- Language
- Theme
- Position
- Enabled features
- Authentication configuration

Include:

- Copy-to-clipboard
- Syntax highlighting
- Live widget preview
- Configuration controls
- Integration checklist
- Authentication instructions
- Connection testing
- Troubleshooting
- SDK version information

Never generate snippets containing secrets.

## 22. Chat playground

Provide a dedicated developer playground.

Allow authorized users to:

- Select an application
- Select an authorized environment
- Change language
- Test chatbot behavior
- Test approved context
- Preview the widget
- Test deterministic answers
- Test AI-enabled answers
- Inspect citations
- Inspect response time
- View authorized retrieval information
- Test fallback behavior
- Test connector availability
- Submit feedback

The playground must use the same backend services as the embedded widget.

Do not implement a separate fake chat experience.

## 23. GraphQL API

Design a strongly typed GraphQL schema.

Include appropriate queries, mutations and subscriptions for:

- Current user
- Roles and permissions
- Applications
- Application environments
- Subscriptions
- Approvals
- Conversations
- Messages
- Knowledge bases
- Documents
- FAQ entries
- Connectors
- AI providers
- Feedback
- Learning proposals
- Analytics
- Notifications
- Audit events

Example operations:

```graphql
query CurrentUser
query MyApplications
query ApplicationDetails
query AvailableCapabilities
query KnowledgeBases
query ConversationHistory
query UsageAnalytics
query PendingApprovals

mutation RegisterApplication
mutation UpdateApplication
mutation RequestSubscription
mutation ApproveSubscription
mutation SuspendSubscription
mutation CreateChatSession
mutation SendMessage
mutation SubmitFeedback
mutation CreateKnowledgeArticle
mutation ApproveKnowledgeArticle
mutation PublishKnowledgeArticle

subscription MessageStream
subscription NotificationReceived
```

Implement:

- Typed inputs
- Pagination
- Filtering
- Sorting
- Structured errors
- Field-level authorization
- Query depth limits
- Query complexity limits
- Request limits
- Protection against N+1 queries
- DataLoader where appropriate
- Production introspection controls
- Generated TypeScript GraphQL types

Use GraphQL subscriptions or a dedicated secure streaming transport for incremental responses.

## 24. Analytics and monitoring

Provide real analytics based on persisted application events.

Include:

- Active users
- Conversations
- Messages
- Usage per application
- Usage per environment
- Usage per language
- AI and non-AI answer distribution
- Resolution rate
- Escalation rate
- Unanswered questions
- Response latency
- User satisfaction
- Knowledge-source usage
- Connector usage
- Provider availability
- Token consumption
- Estimated AI costs where applicable
- Rate-limit events
- Subscription utilization

Support authorized filters and date ranges.

Do not display fabricated metrics outside explicitly labeled demo datasets.

## 25. Audit and enterprise security

Implement an audit system covering:

- Authentication events
- Authorization failures
- Role synchronization
- Application registration
- Subscription changes
- Approval decisions
- Knowledge publication
- AI configuration changes
- Connector usage
- Session creation
- Administrative operations
- Learning approvals
- Security-relevant events

Audit records should include appropriate actor, action, resource, timestamp, application, outcome and correlation identifiers.

Avoid storing raw prompts, answers, tokens, credentials and sensitive content in standard logs.

Implement:

- Configurable data retention
- Sensitive data redaction
- Secure secret management
- Encryption support
- Secure HTTP headers
- CSRF prevention
- XSS prevention
- SQL injection prevention
- SSRF prevention
- File upload validation
- GraphQL abuse prevention
- Prompt injection defenses
- Application and knowledge isolation
- Dependency scanning configuration
- Structured logging
- Health and readiness endpoints

Do not claim regulatory compliance or internal bank approval.

Document the controls that require confirmation by internal security, architecture, IAM, data governance, privacy and AI governance teams.

## 26. Required frontend pages

Build functional pages for:

### General

- Login
- Dashboard
- My profile
- Language preferences
- Notifications
- Access denied
- Error states

### Developer portal

- Applications
- Register application
- Application overview
- Application configuration
- Environments
- Subscriptions
- Entitlements
- Integration
- Snippet generator
- Chat playground
- Usage and analytics
- Integration documentation

### Knowledge management

- Knowledge bases
- Articles
- Documents
- FAQs
- Decision trees
- Translations
- Knowledge editor
- Version history
- Publication approvals
- Indexing status

### AI administration

- AI providers
- Models
- Embedding providers
- RAG configuration
- Retrieval configuration
- Provider health
- Usage budgets
- Evaluation results

### Learning Center

- Unanswered questions
- Feedback
- Corrections
- Knowledge gaps
- Proposed answers
- Review queue
- Approved improvements
- Learning analytics

### Platform administration

- Application approvals
- Subscription approvals
- Service plans
- Connector registry
- Synchronized SGIAM roles
- Permission mappings
- Audit logs
- System health
- Platform configuration

Every page must have appropriate loading, empty, error, success and permission-denied states.

All administrative pages must respect role-based access.

## 27. Demo environment and seed data

Provide a fully functional local demonstration.

Create fictional demo accounts representing the different roles.

Create fictional applications such as:

- Reporting Portal
- Employee Services
- IT Support Center

Create multilingual sample knowledge bases with approved articles in English, French and Romanian.

Include example questions about:

- Requesting access
- Exporting reports
- Resetting preferences
- Finding documentation
- Contacting support
- Checking application status
- Troubleshooting common errors

Include:

- Active and pending subscriptions
- Approval requests
- Sample conversations
- Feedback
- Learning proposals
- Knowledge articles
- Mock connector results

Use clearly labeled fictional data.

Provide a repeatable, idempotent seed command.

Never include real employee details, customer information, bank credentials or proprietary data.

## 28. Testing requirements

Write and run automated tests covering:

### Backend

- Authentication
- SGIAM role mapping
- Authorization
- Application isolation
- Subscription lifecycle
- Approval workflows
- GraphQL queries and mutations
- Session expiration
- Session revocation
- Origin validation
- Quotas
- Rate limiting
- Deterministic answer matching
- Multilingual answers
- RAG retrieval
- Document permissions
- Provider failures
- AI fallback
- Connector authorization
- Knowledge publication
- Feedback
- Learning approvals
- Audit logging

### Frontend

- Authentication states
- Role-based navigation
- Application registration
- Subscription requests
- Approval workflows
- Language switching
- Snippet generation
- Chat interactions
- Knowledge editing
- Feedback submission

### End-to-end

Verify the complete workflow:

1. Sign in as a developer.
2. Register an application.
3. Request a subscription.
4. Sign in as an approver.
5. Approve the subscription.
6. Generate the integration snippet.
7. Embed the widget into a sample application.
8. Ask a question without AI.
9. Receive an approved answer.
10. Change the language to French.
11. Change the language to Romanian.
12. Test an unanswered question.
13. Submit a correction.
14. Approve the new knowledge.
15. Ask the question again.
16. Verify the improved answer.
17. Test an AI-enabled provider using a mock.
18. Simulate provider failure.
19. Verify deterministic fallback.
20. Revoke the subscription.
21. Verify that chatbot access is denied.

Test unauthorized cross-application access and unauthorized knowledge retrieval explicitly.

Do not report tests as passing unless they have actually been executed successfully.

## 29. Documentation

Create comprehensive documentation inside the repository.

```text
README.md
docs/architecture.md
docs/local-development.md
docs/database.md
docs/graphql-api.md
docs/access-manager.md
docs/sgiam.md
docs/authorization.md
docs/widget-integration.md
docs/javascript-sdk.md
docs/knowledge-management.md
docs/ai-providers.md
docs/rag.md
docs/continuous-learning.md
docs/connectors.md
docs/security.md
docs/deployment.md
docs/testing.md
docs/production-readiness.md
```

Include Mermaid diagrams for:

- System architecture
- Authentication flow
- SGIAM authorization flow
- Application onboarding
- Subscription approval
- Widget session exchange
- Chat message processing
- Deterministic answer selection
- RAG pipeline
- Continuous learning workflow
- Database relationships

Provide exact local development commands.

The intended developer experience should be as simple as:

```bash
docker compose up --build
```

Document any additional initialization and seed commands.

Include `.env.example` without real credentials.

## 30. Implementation strategy

Work incrementally in the following phases.

### Phase 1 — Foundation

- Inspect existing repository.
- Verify dependency compatibility.
- Establish architecture.
- Configure Django, React, GraphQL and PostgreSQL.
- Implement environment configuration.
- Implement authentication and authorization adapters.
- Establish multilingual support.
- Configure Docker.
- Create migrations and seed data.

### Phase 2 — Core platform

- Developer portal
- Application registration
- Subscriptions
- Entitlements
- Approval workflows
- Application configuration
- Audit infrastructure

### Phase 3 — Functional chatbot without AI

- Knowledge management
- Deterministic response engine
- Multilingual search
- Conversation management
- Streaming
- Widget
- JavaScript SDK
- Integration snippets
- Playground

### Phase 4 — AI and RAG

- Provider abstraction
- Mock AI provider
- Configurable AI adapters
- Document processing
- Embeddings
- Vector search
- Hybrid retrieval
- Citations
- AI fallback

### Phase 5 — Continuous improvement

- Feedback
- Unanswered questions
- Knowledge gaps
- Learning Center
- Approval workflow
- Reindexing
- Evaluation datasets

### Phase 6 — Enterprise readiness

- Analytics
- Connector framework
- Security hardening
- Automated testing
- Accessibility
- Performance
- Documentation
- Deployment preparation

Complete meaningful, testable functionality in each phase.

Maintain a `TASKS.md` file tracking completed work, pending work, technical decisions and blockers so development can continue across multiple GitHub Copilot sessions.

## 31. Mandatory implementation rules

- Write actual working code.
- Do not stop after generating a plan.
- Do not deliver disconnected frontend mockups.
- Do not use fake API responses outside explicit mock providers and demo fixtures.
- Do not create nonfunctional buttons or placeholder pages without identifying them.
- Do not hardcode corporate credentials or endpoints.
- Do not invent internal DD infrastructure.
- Do not silently change the mandatory technology stack.
- Do not bypass SGIAM authorization.
- Do not enable external AI services by default.
- Do not require AI credentials for basic chatbot operation.
- Do not allow automatically generated answers to become trusted knowledge without approval.
- Do not allow cross-application data leakage.
- Do not expose secrets in browser code.
- Preserve existing work whenever possible.
- Follow the design skill I provide.
- Keep the application modular and maintainable.
- Resolve implementation errors before moving on when possible.
- Run migrations, builds and tests.
- Document actual blockers honestly.
- Continue implementing independent functionality when corporate integration documentation is unavailable.

## 32. Definition of done

The MVP is complete when I can:

1. Start the platform locally.
2. Sign in with a development identity.
3. Switch between English, French and Romanian.
4. Register an application.
5. Request and approve a subscription.
6. Configure a knowledge base.
7. Add multilingual questions and answers.
8. Generate an integration snippet.
9. Embed the chatbot into another application.
10. Receive useful answers without an AI provider.
11. Enable an AI provider through configuration.
12. Receive RAG-grounded answers with citations using the configured test provider.
13. Continue receiving answers when the AI provider becomes unavailable.
14. Submit feedback and corrections.
15. Review and approve knowledge improvements.
16. Verify that future answers improve.
17. Monitor application usage.
18. Review audit records.
19. Revoke access and immediately prevent new unauthorized requests.
20. Run the automated test suite.

At the end of every implementation session, provide a concise report containing:

- What was implemented
- Files created or modified
- Database migrations created
- Tests executed and actual results
- How to run the application
- Remaining work
- Technical blockers
- Corporate integration information still required

Start by inspecting the repository and existing files. Then implement Phase 1 and continue through the following phases without waiting for unnecessary confirmation.