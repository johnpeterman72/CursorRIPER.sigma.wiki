<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐳 BMAD Enterprise - Docker Integration Wiki</h1>
<h2>📋 Overview</h2>
<p>BMAD Enterprise is a comprehensive Business Model Analysis &amp; Development platform designed for enterprise-scale deployments. This wiki covers Docker integration, system architecture, and operational procedures.</p>
<h3>System Architecture</h3>
<pre><code>┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   API Gateway   │    │   Backend       │
│   (React/Vue)   │◄──►│   (Kong/Nginx)  │◄──►│   (Node.js)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Redis Cache   │    │   PostgreSQL    │    │   MongoDB       │
│   (Session)     │    │   (Analytics)   │    │   (Documents)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
</code></pre>
<h3>Core Components</h3>
<ul>
<li><strong>Frontend Service</strong>: User interface and client-side logic</li>
<li><strong>API Gateway</strong>: Request routing, authentication, rate limiting</li>
<li><strong>Backend Services</strong>: Business logic, data processing</li>
<li><strong>Database Layer</strong>: Multi-database architecture for different data types</li>
<li><strong>Cache Layer</strong>: Redis for session management and performance</li>
<li><strong>Message Queue</strong>: RabbitMQ for async processing</li>
</ul>
<hr>
<h2>👥 Role System</h2>
<h3>Role Hierarchy</h3>
<h4>1. System Administrator</h4>
<ul>
<li><strong>Permissions</strong>: Full system access, user management, system configuration</li>
<li><strong>Docker Access</strong>: Host-level access, container management</li>
<li><strong>Responsibilities</strong>: System maintenance, security updates, backup management</li>
</ul>
<h4>2. Enterprise Manager</h4>
<ul>
<li><strong>Permissions</strong>: Organization-wide access, user role assignment, analytics</li>
<li><strong>Docker Access</strong>: Application-level monitoring, log access</li>
<li><strong>Responsibilities</strong>: Team management, compliance oversight, resource allocation</li>
</ul>
<h4>3. Project Manager</h4>
<ul>
<li><strong>Permissions</strong>: Project-level access, team coordination, reporting</li>
<li><strong>Docker Access</strong>: Service logs, performance metrics</li>
<li><strong>Responsibilities</strong>: Project delivery, stakeholder communication, quality assurance</li>
</ul>
<h4>4. Business Analyst</h4>
<ul>
<li><strong>Permissions</strong>: Data analysis, report generation, model creation</li>
<li><strong>Docker Access</strong>: Read-only access to analytics containers</li>
<li><strong>Responsibilities</strong>: Business model analysis, requirement gathering, documentation</li>
</ul>
<h4>5. Developer</h4>
<ul>
<li><strong>Permissions</strong>: Code repository access, development environment</li>
<li><strong>Docker Access</strong>: Development containers, debugging tools</li>
<li><strong>Responsibilities</strong>: Feature development, testing, code review</li>
</ul>
<h4>6. Viewer</h4>
<ul>
<li><strong>Permissions</strong>: Read-only access to assigned projects</li>
<li><strong>Docker Access</strong>: No direct container access</li>
<li><strong>Responsibilities</strong>: Stakeholder review, feedback provision</li>
</ul>
<h3>Role Configuration</h3>
<pre><code class="language-yaml"># docker-compose.roles.yml
version: '3.8'
services:
  rbac-service:
    image: bmad/rbac:latest
    environment:
      - ROLES_CONFIG=/config/roles.json
      - JWT_SECRET=${JWT_SECRET}
    volumes:
      - ./config/roles.json:/config/roles.json:ro
    depends_on:
      - postgres
      - redis
</code></pre>
<hr>
<h2>📄 PRD Management</h2>
<h3>Product Requirements Document Workflow</h3>
<h4>1. PRD Creation Pipeline</h4>
<pre><code class="language-yaml"># docker-compose.prd.yml
version: '3.8'
services:
  prd-service:
    image: bmad/prd-manager:latest
    environment:
      - WORKFLOW_ENGINE=temporal
      - DOCUMENT_STORE=mongodb
      - APPROVAL_QUEUE=rabbitmq
    volumes:
      - prd-templates:/app/templates
      - prd-storage:/app/storage
    depends_on:
      - mongodb
      - rabbitmq
      - temporal
</code></pre>
<h4>2. Document Lifecycle States</h4>

State | Description | Required Approvals | Docker Service
-- | -- | -- | --
Draft | Initial creation | None | prd-draft
Review | Under review | PM + BA | prd-review
Approved | Ready for development | EM + PM | prd-approved
Development | In active development | None | prd-dev
Testing | Quality assurance | QA Team | prd-testing
Released | Production deployment | Release Manager | prd-release
Archived | End of lifecycle | System Admin | prd-archive


<hr>
<p><em>Last Updated: June 28, 2025</em><br>
<em>Version: 2.1.0</em><br>
<em>Maintained by: BMAD Enterprise DevOps Team</em></p></body></html><!--EndFragment-->
</body>
</html>