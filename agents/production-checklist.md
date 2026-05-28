```text
Full Stack System
│
├── Frontend
│   │
│   ├── UX, Product & Accessibility
│   │   ├─ clear user flows
│   │   ├─ loading states
│   │   ├─ skeleton screens
│   │   ├─ empty states
│   │   ├─ friendly error states
│   │   ├─ keyboard navigation
│   │   ├─ screen reader support
│   │   ├─ focus management
│   │   └─ reduced motion support
│   │
│   ├── Assets, Media & Fonts
│   │   ├─ WebP / AVIF images
│   │   ├─ responsive images (srcset)
│   │   ├─ resize to display size
│   │   ├─ automated optimization
│   │   ├─ self-host fonts
│   │   ├─ font subsetting
│   │   └─ WOFF2 + font-display swap
│   │
│   ├── Build & Bundling
│   │   ├─ gzip / brotli compression
│   │   ├─ vendor chunk splitting
│   │   ├─ tree shaking
│   │   ├─ bundle analysis
│   │   ├─ remove unused dependencies
│   │   └─ purge unused CSS
│   │
│   ├── HTML, SEO & Metadata
│   │   ├─ proper title & meta tags
│   │   ├─ semantic HTML
│   │   ├─ structured head
│   │   ├─ open graph / twitter cards
│   │   └─ SEO-ready SSR pages
│   │
│   ├── State & Data Integrity
│   │   ├─ server vs UI state boundary
│   │   ├─ caching strategy
│   │   ├─ optimistic updates
│   │   ├─ race condition handling
│   │   ├─ global error boundary
│   │   ├─ retry with exponential backoff
│   │   └─ offline / flaky network UX
│   │
│   ├── Frontend Security
│   │   ├─ XSS protection
│   │   ├─ sanitize inputs
│   │   ├─ secure third-party scripts
│   │   └─ subresource integrity
│   │
│   ├── Advanced Performance
│   │   ├─ long task monitoring
│   │   ├─ memory leak detection
│   │   ├─ virtualized lists
│   │   └─ interaction latency monitoring
│   │
│   ├── CSR Specific
│   │   ├─ lazy load routes/components
│   │   ├─ avoid full re-renders
│   │   ├─ CSS over JS layouts
│   │   ├─ parallel API requests
│   │   ├─ client caching strategy
│   │   ├─ route prefetching
│   │   └─ avoid unnecessary refetch
│   │
│   └── SSR / Hybrid Specific
│       ├─ persistent app shell
│       ├─ cached server responses
│       ├─ stale-while-revalidate
│       ├─ optimized TTFB
│       ├─ minimal blocking JS
│       └─ SEO-ready HTML
│
├── Backend
│   │
│   ├── API Design
│   │   ├─ predictable endpoints
│   │   ├─ input validation
│   │   ├─ clear error messages
│   │   ├─ pagination/filtering/sorting
│   │   ├─ idempotent writes
│   │   ├─ API versioning
│   │   └─ consistent response envelope
│   │
│   ├── Authentication & Authorization
│   │   ├─ server-side enforcement
│   │   ├─ token expiration
│   │   ├─ refresh token rotation
│   │   ├─ logout everywhere
│   │   ├─ MFA readiness
│   │   └─ role / permission model
│   │
│   └── Security Hardening
│       ├─ CSRF protection
│       ├─ strict CORS policies
│       ├─ HTTPS enforcement
│       ├─ secure cookie flags (HttpOnly, Secure, SameSite)
│       ├─ request size limits
│       ├─ rate limiting
│       ├─ login attempt limits
│       ├─ password hashing (bcrypt / argon2)
│       ├─ secure password reset tokens
│       ├─ dependency scanning
│       └─ audit logging
│
├── Database
│   │
│   ├── PostgreSQL
│   │   │
│   │   ├── Schema Design
│   │   │   ├─ primary keys
│   │   │   ├─ foreign keys
│   │   │   ├─ correct data types
│   │   │   ├─ balanced normalization
│   │   │   └─ partitioning review
│   │   │
│   │   ├── Query Performance
│   │   │   ├─ indexes for WHERE/JOIN
│   │   │   ├─ composite indexes
│   │   │   ├─ partial indexes
│   │   │   ├─ remove unused indexes
│   │   │   └─ EXPLAIN ANALYZE
│   │   │
│   │   ├── Row-Level Security
│   │   │   ├─ RLS enabled
│   │   │   ├─ indexed filter columns
│   │   │   └─ simple policies
│   │   │
│   │   ├── Transactions & Concurrency
│   │   │   ├─ short transactions
│   │   │   ├─ avoid long locks
│   │   │   ├─ batch writes
│   │   │   ├─ SKIP LOCKED queues
│   │   │   └─ advisory locks
│   │   │
│   │   ├── Advanced PostgreSQL
│   │   │   ├─ CTEs for complex queries
│   │   │   ├─ recursive queries for hierarchies
│   │   │   ├─ window functions
│   │   │   └─ full text search
│   │   │
│   │   └── Data Safety
│   │       ├─ automated backups
│   │       ├─ restore testing
│   │       ├─ point-in-time recovery
│   │       └─ retention policies
│   │
│   └── MongoDB / Document Databases
│       │
│       ├── Data Modeling Principles
│       │   ├─ structure documents around query patterns
│       │   ├─ design for read efficiency
│       │   ├─ controlled denormalization
│       │   └─ avoid unbounded document growth
│       │
│       ├── Embedding Strategy
│       │   ├─ embed for 1:Few relationships
│       │   ├─ embed for 1:Many when data rarely changes
│       │   ├─ embed when datasets belong together
│       │   └─ prefer embedding for read-heavy data
│       │
│       ├── Referencing Strategy
│       │   ├─ reference for many:many relationships
│       │   ├─ reference when data updates frequently
│       │   ├─ reference when datasets are queried independently
│       │   └─ two-way referencing for many:many
│       │
│       └── Performance
│           ├─ indexes for frequent queries
│           ├─ projection to limit returned fields
│           ├─ aggregation pipelines
│           └─ sharding large datasets
│
├── Infrastructure
│   │
│   ├── Core Infrastructure
│   │   ├─ connection pooling
│   │   ├─ max_connections control
│   │   ├─ environment separation
│   │   ├─ secrets management
│   │   └─ secret rotation
│   │
│   ├── Background Jobs
│   │   ├─ job queues
│   │   ├─ retries
│   │   ├─ dead-letter queues
│   │   └─ worker processes
│   │
│   └── Scalability
│       ├─ CDN
│       ├─ horizontal scaling
│       ├─ load testing
│       └─ feature flags
│
├── Observability
│   │
│   ├── Monitoring
│   │   ├─ Core Web Vitals
│   │   ├─ slow query monitoring
│   │   └─ alert thresholds
│   │
│   ├── Logging
│   │   ├─ structured logs
│   │   ├─ correlation IDs
│   │   └─ error tracking
│   │
│   └── Distributed Tracing
│       └─ request tracing across services
│
├── Testing
│   ├─ unit tests
│   ├─ integration tests
│   ├─ end-to-end tests
│   ├─ contract testing
│   └─ test data strategy
│
├── CI/CD
│   │
│   ├── Continuous Integration
│   │   ├─ automated builds
│   │   ├─ lint checks
│   │   ├─ type checking
│   │   ├─ unit test execution
│   │   ├─ integration test execution
│   │   └─ dependency vulnerability scanning
│   │
│   ├── Build Artifacts
│   │   ├─ reproducible builds
│   │   ├─ container image builds
│   │   ├─ artifact versioning
│   │   ├─ artifact storage
│   │   └─ SBOM generation
│   │
│   └── Continuous Delivery
│       ├─ automated staging deployments
│       ├─ environment configuration
│       ├─ secret injection
│       ├─ deployment approvals
│       └─ release tagging
│
├── Migrations & Deployment
│   ├─ schema migrations
│   ├─ staging testing
│   ├─ rollback strategy
│   ├─ zero-downtime deploys
│   ├─ blue/green or canary releases
│   └─ post-deploy smoke tests
│
└── Product Safety
    ├─ privacy compliance
    ├─ user data export
    ├─ data deletion
    ├─ cookie consent
    ├─ abuse reporting
    └─ admin audit trails
```
