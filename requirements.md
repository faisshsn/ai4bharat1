# ContentFlow AI - Product Requirements Document (PRD)
## Updated with Hybrid AI Architecture

**Version:** 2.0 (Hybrid Architecture)  
**Date:** February 15, 2026  
**Project:** ContentFlow AI - Multi-Agent Content Creation Platform  
**Hackathon:** AI for Bharat by Amazon  

---

## Executive Summary

ContentFlow AI is an intelligent multi-agent platform that automates end-to-end video content creation using specialized AI agents. This updated version implements a **hybrid AI architecture** that combines AWS infrastructure (100% of compute, storage, orchestration) with best-of-breed AI services for specific tasks, resulting in **50-70% cost reduction** compared to a pure AWS Bedrock approach while maintaining production quality.

### Key Innovation: Hybrid AI Strategy
- **AWS-First Infrastructure:** All Lambda, S3, Step Functions, DynamoDB, API Gateway on AWS
- **Task-Optimized AI:** Use best AI model for each specific job (GPT-4 for scripts, Gemini for SEO, ElevenLabs for voice)
- **Enterprise Fallback:** Bedrock Claude always available for compliance/privacy requirements
- **Cost Optimization:** Break-even at 268 users vs 632 with pure Bedrock (42% faster)

**Target Users:** Content creators, marketing teams, small businesses, agencies  
**Primary Problem:** Creating professional video content takes 6-8 hours and requires technical expertise  
**Solution:** Reduce to 30 minutes with AI agents handling script, voiceover, B-roll, editing, SEO  

---

## Table of Contents

1. [Product Overview](#product-overview)
2. [Architecture Philosophy](#architecture-philosophy)
3. [AI Provider Strategy](#ai-provider-strategy)
4. [User Personas](#user-personas)
5. [Functional Requirements](#functional-requirements)
6. [Non-Functional Requirements](#non-functional-requirements)
7. [Technical Stack](#technical-stack)
8. [Success Metrics](#success-metrics)
9. [Risks & Mitigation](#risks--mitigation)

---

## 1. Product Overview

### 1.1 Vision
Democratize professional content creation by providing an AI-powered platform that anyone can use, regardless of technical skills, while maintaining cost efficiency through intelligent AI provider routing.

### 1.2 Core Value Propositions

1. **Time Savings:** 6-8 hours → 30 minutes (80% reduction)
2. **Skill Barrier Removal:** No video editing, design, or SEO expertise needed
3. **Cost Efficiency:** 
   - vs. Agencies: ₹25,000/video → ₹499/month unlimited
   - vs. Pure Bedrock: 50-70% lower operational costs
4. **Quality:** Professional output through specialized agents
5. **Scalability:** Serverless architecture auto-scales to demand
6. **Flexibility:** Best AI model for each specific task

### 1.3 Key Differentiators

- **Multi-agent orchestration** (not single-prompt generation)
- **Conversational refinement** with agents
- **Brand consistency** across all content
- **India-first** (regional languages, cultural context)
- **Hybrid AI architecture** (AWS infrastructure + best-of-breed AI)
- **Cost transparency** (users see cost breakdown per provider)

---

## 2. Architecture Philosophy

### 2.1 Core Principle

**"AWS-First Infrastructure + Best-of-Breed AI Services"**

We use AWS for everything it excels at (infrastructure, orchestration, storage) while intelligently routing AI inference tasks to optimal providers based on quality, cost, and compliance requirements.

### 2.2 Why Hybrid Architecture?

| Aspect | Pure AWS (Bedrock) | Hybrid Approach | Advantage |
|--------|-------------------|-----------------|-----------|
| **Infrastructure** | ✅ AWS | ✅ AWS | Same reliability |
| **Monthly AI Cost (1000 users)** | ₹2,50,000 | ₹75,000 | **70% savings** |
| **Voice Quality** | Polly (good) | ElevenLabs (excellent) | Better output |
| **Model Flexibility** | Bedrock models only | Any provider | Future-proof |
| **Enterprise Compliance** | ✅ Native | ✅ Via Bedrock | Same capability |
| **Break-even Point** | 632 users | 268 users | **42% faster** |

### 2.3 Not Compromising on AWS

- **100% of infrastructure on AWS** (Lambda, S3, Step Functions, DynamoDB, API Gateway, CloudFront, etc.)
- **15+ AWS services** used comprehensively
- **AWS AI services used** where they excel (Rekognition for video, Polly as fallback)
- **Bedrock always available** for enterprise customers requiring data privacy
- **Deep AWS integration** (CloudWatch, X-Ray, Secrets Manager, Cognito)

---

## 3. AI Provider Strategy

### 3.1 Provider Selection Matrix

| Agent | Task Type | Primary Provider | Cost | Fallback | Enterprise |
|-------|-----------|-----------------|------|----------|------------|
| **Script Writer** | Creative writing | GPT-4 Turbo | $10/1M tokens | Gemini 2.0 Flash | Bedrock Claude |
| **Script Writer** | Simple/bulk | Gemini 2.0 Flash | $0.15/1M tokens | GPT-4 mini | Bedrock Claude |
| **Voiceover** | Premium quality | ElevenLabs | $0.30/1K chars | Amazon Polly | Amazon Polly |
| **Voiceover** | Standard/budget | Amazon Polly | $4/1M chars | ElevenLabs | Amazon Polly |
| **SEO Optimizer** | Keywords/metadata | Gemini 2.0 Flash | $0.15/1M tokens | GPT-4 mini | Bedrock Claude |
| **B-Roll Scoring** | Image-text match | CLIP (self-hosted) | Compute only | - | CLIP |
| **Video Analysis** | Scene detection | Rekognition | $10/1K min | - | Rekognition |
| **Social Media** | Captions/adaptation | GPT-4 mini | $0.15/1M tokens | Gemini Flash | Bedrock Claude |
| **Analytics** | Insights/trends | GPT-4 mini | $0.15/1M tokens | Gemini Flash | Bedrock Claude |

### 3.2 Routing Logic

**Decision Factors:**
1. **Task complexity** (creative vs. structured)
2. **User tier** (free/pro/enterprise)
3. **Quality requirements** (draft vs. final)
4. **Cost constraints** (budget-conscious users)
5. **Compliance needs** (enterprise data privacy)
6. **Provider health** (API availability, latency)

**Example Routing:**
```
IF user_tier == "enterprise" AND data_privacy_required:
    USE Bedrock Claude (AWS-native, SOC 2 compliant)
ELIF task == "creative_script" AND quality == "high":
    USE GPT-4 Turbo (best creative writing)
    FALLBACK Gemini 2.0 Flash
ELIF task == "seo_metadata":
    USE Gemini 2.0 Flash (96% cheaper, excellent quality)
    FALLBACK GPT-4 mini
ELIF task == "voiceover" AND user_tier == "pro":
    USE ElevenLabs (superior voice quality)
    FALLBACK Amazon Polly
ELSE:
    USE cost-optimized provider
    FALLBACK Bedrock Claude
```

### 3.3 Cost Comparison (1000 Active Users)

#### Pure AWS Bedrock Approach:
- Bedrock Claude: ₹2,50,000/month
- Polly: ₹3,320/month
- Infrastructure: ₹62,084/month
- **Total: ₹3,15,404/month**

#### Hybrid Approach:
- GPT-4/Gemini/GPT-4 mini: ₹53,500/month
- ElevenLabs/Polly: ₹14,110/month
- Infrastructure: ₹66,084/month (includes CLIP compute)
- **Total: ₹1,33,694/month**

**Savings: ₹1,81,710/month (58%)**

---

## 4. User Personas

### 4.1 Primary Personas

**Persona 1: Solo Content Creator (Riya)**
- Age: 24, YouTube creator (50K subscribers)
- Goal: Post 3 videos/week without hiring editor
- Pain: Spending 20+ hours/week on video production
- Tier: Pro (₹499/month)
- AI Preference: Quality over cost (ElevenLabs, GPT-4)

**Persona 2: Small Business Owner (Arjun)**
- Age: 35, runs digital marketing agency
- Goal: Serve 10 clients with 2-person team
- Pain: Can't scale without hiring expensive editors
- Tier: Enterprise (₹4,999/month)
- AI Preference: Bedrock for client data privacy

**Persona 3: Corporate Marketing Manager (Priya)**
- Age: 32, works at tech startup
- Goal: Create product demos and social content
- Pain: Agency costs (₹50K/video) eating budget
- Tier: Enterprise with BYO-API keys
- AI Preference: Cost control + compliance

### 4.2 Secondary Personas

- Freelance video editors (automation for repetitive tasks)
- Educational content creators (teachers, trainers)
- E-commerce sellers (product videos at scale)

---

## 5. Functional Requirements

### F1: User Authentication & Management

**F1.1: Sign Up/Login**
- Email/password registration
- OAuth (Google, GitHub)
- Email verification
- Multi-factor authentication (optional)

**F1.2: User Profiles**
- Basic info (name, organization, role)
- Subscription tier (free/pro/enterprise)
- **AI provider preferences**
- **BYO-API keys** (enterprise only)
- Usage statistics and cost tracking

**AWS Services:** Amazon Cognito

---

### F2: Project Management

**F2.1: Create Project**
- Input: Topic/brief (text or voice)
- Select platform (YouTube, Instagram, LinkedIn, TikTok, Podcast)
- Choose duration (15s, 30s, 60s, 3min, 5min, 10min+)
- Set tone (professional, casual, educational, entertaining)
- **[NEW] Select AI providers** (optional, smart defaults)
- Upload raw footage (optional)

**F2.2: Project Dashboard**
- List all projects (grid/list view)
- Filter by status (draft, processing, completed)
- Search by title/tags
- **[NEW] Cost per project display**
- Duplicate/delete projects

**F2.3: Project Details**
- View all project metadata
- See agent execution history
- Access all generated assets (script, voiceover, B-roll, final video)
- **[NEW] AI usage breakdown** (which provider used for what)
- Download individual assets or final video

**AWS Services:** DynamoDB (projects table), S3 (assets storage)

---

### F3: Script Writer Agent

**F3.1: Script Generation**
- **Input:** Topic, platform, duration, tone, target audience
- **AI Provider Routing:**
  - Complex/creative tasks → GPT-4 Turbo
  - Simple/bulk tasks → Gemini 2.0 Flash
  - Enterprise → Bedrock Claude
- **Output:** Structured JSON with scenes:
  ```json
  {
    "title": "...",
    "hook": "...",
    "scenes": [
      {
        "scene_number": 1,
        "duration": 5,
        "voiceover_text": "...",
        "visual_description": "...",
        "b_roll_keywords": ["keyword1", "keyword2"],
        "transition": "fade"
      }
    ],
    "cta": "..."
  }
  ```

**F3.2: Script Refinement**
- User provides natural language feedback ("Make intro punchier")
- Agent understands context and regenerates
- **[NEW] "Try Different AI" button** (switch GPT-4 ↔ Gemini)
- Show multiple versions side-by-side

**F3.3: Multi-language Support**
- Generate scripts in Hindi, Tamil, Telugu, Bengali, English
- Cultural context awareness

**AWS Services:** Lambda (script agent), Bedrock/OpenAI/Gemini APIs

---

### F4: B-Roll Agent

**F4.1: B-Roll Search**
- Extract keywords from script scenes
- Search stock APIs (Pexels, Unsplash, Pixabay)
- Score relevance using **CLIP embeddings** (self-hosted on Lambda)
- Filter by aspect ratio, duration
- **No API cost** (CLIP runs on Lambda compute)

**F4.2: User Asset Library**
- Upload custom footage/images
- Organize in folders with tags
- Automatic duplicate detection
- Version control

**F4.3: B-Roll Selection**
- Top 3-5 suggestions per scene
- User can approve/replace
- Preview in context

**AWS Services:** Lambda (B-Roll agent, CLIP inference), S3 (asset storage), Rekognition (optional quality check)

---

### F5: Voiceover Agent

**F5.1: Voice Generation**
- **AI Provider Routing:**
  - Pro users + final production → **ElevenLabs** (superior quality)
  - Free/standard users → **Amazon Polly**
  - Enterprise → User preference or Polly
- Convert script text to SSML
- Generate audio files per scene
- Concatenate with proper timing

**F5.2: Voice Customization**
- Choose voice profile (gender, age, accent)
- Adjust speed, pitch, emphasis
- **[Premium] Voice cloning** (ElevenLabs)
- Preview before final generation

**F5.3: Multi-language Support**
- Regional accents (Indian English, Hindi, etc.)
- Emotion control (excited, calm, serious)

**AWS Services:** Lambda (voiceover agent), Amazon Polly, ElevenLabs API, S3 (audio storage)

---

### F6: Video Editor Agent

**F6.1: Automated Editing**
- Analyze raw footage with **Amazon Rekognition**
- Match footage to script scenes
- Apply cuts, transitions (FFmpeg)
- Synchronize voiceover audio
- Insert B-roll at appropriate times
- Add background music (optional)

**F6.2: Caption/Subtitle Generation**
- Auto-generate from voiceover text
- Customize font, position, style
- Multi-language subtitles

**F6.3: Export Options**
- Resolution: 720p, 1080p, 4K
- Format: MP4, MOV, WebM
- Aspect ratio: 16:9, 9:16, 1:1, 4:5
- Codec: H.264, H.265

**AWS Services:** Lambda (video editor, FFmpeg layer), Rekognition, S3

---

### F7: SEO Optimizer Agent

**F7.1: Metadata Generation**
- **AI Provider:** **Gemini 2.0 Flash** (primary, ultra-cheap)
- **Fallback:** GPT-4 mini
- Generate optimized title (platform-specific character limits)
- Generate description with keywords
- Generate tags/hashtags (trending + relevant)

**F7.2: Thumbnail Suggestions**
- Analyze video frames
- Suggest best frames for thumbnail
- Text overlay recommendations
- **[Future] AI-generated thumbnails** (Stable Diffusion)

**F7.3: Best Practices**
- Optimal posting time (based on platform and audience)
- Content calendar suggestions
- Competitor analysis

**AWS Services:** Lambda (SEO agent), Gemini API (primary), OpenAI API (fallback)

---

### F8: Social Media Distribution Agent

**F8.1: Platform Reformatting**
- **AI Provider:** GPT-4 mini or Gemini Flash
- Automatically adjust aspect ratio
- Platform-specific caption generation (YouTube vs. Instagram tone)
- Character limit handling

**F8.2: Multi-Platform Publishing**
- Integrate with YouTube API, Instagram Graph API, LinkedIn API, Twitter API
- Cross-post to multiple platforms
- Schedule posts with optimal timing

**F8.3: Content Versioning**
- Create platform-specific versions from one source video
- A/B testing for titles/thumbnails

**AWS Services:** Lambda (social media agent), SQS (publishing queue), SNS (notifications)

---

### F9: Analytics & Insights Agent

**F9.1: Performance Tracking**
- **AI Provider:** GPT-4 mini (cost-effective analysis)
- Pull data from YouTube, Instagram, LinkedIn APIs
- Track views, likes, comments, shares, watch time
- Audience demographics (age, gender, location)

**F9.2: AI-Powered Insights**
- Identify top-performing content patterns
- Suggest content ideas based on trends
- Predict performance of new content
- Actionable recommendations

**F9.3: ROI Calculation**
- Track costs (production + promotion)
- Measure conversions (if integrated with user's analytics)
- Cost-per-view, cost-per-engagement metrics

**AWS Services:** Lambda (analytics agent), DynamoDB (analytics data), CloudWatch (internal metrics)

---

### F10: Workflow Orchestration

**F10.1: Step Functions Workflow**
- Sequential execution: Script → (B-Roll + Voiceover in parallel) → Video Editor → SEO
- Human-in-the-loop checkpoints (script review, video review)
- Error handling with retries
- **[NEW] AI provider routing logic** integrated into each step
- **[NEW] Automatic fallback** if primary provider fails

**F10.2: Real-Time Updates**
- WebSocket connection (API Gateway)
- Progress notifications per agent
- Estimated time remaining
- **[NEW] Real-time cost accumulation**

**F10.3: Workflow Customization**
- Enable/disable agents
- Skip certain steps (e.g., use user-provided voiceover)
- Manual checkpoints insertion
- **[NEW] Choose AI provider per agent**

**AWS Services:** Step Functions, API Gateway (WebSocket), Lambda, SQS, SNS

---

### F11: AI Model Management (NEW)

**F11.1: Provider Abstraction Layer**
- Unified interface for all AI providers
- Automatic routing based on task and user tier
- Fallback logic if primary fails
- Response caching (Redis) to reduce costs

**F11.2: User Preferences**
- Select preferred providers per agent (UI settings)
- Set quality vs. cost preference slider
- Enterprise: BYO-API keys for OpenAI, Gemini, ElevenLabs
- Enterprise: "Bedrock-only mode" for compliance

**F11.3: Cost Tracking**
- Log every AI API call with cost
- User dashboard showing cost breakdown by provider
- Monthly spend alerts
- Cost comparison: "You saved ₹5,234 this month vs. pure Bedrock"

**F11.4: Provider Health Monitoring**
- Track API response times, error rates
- Automatic failover if provider unhealthy
- Display provider status in dashboard

**AWS Services:** Lambda (provider abstraction), ElastiCache (Redis for caching), DynamoDB (AI usage logs), Secrets Manager (API keys)

---

### F12: Team Collaboration

**F12.1: Team Workspaces**
- Create teams with multiple users
- Role-based access control (Admin, Editor, Viewer)
- Shared asset library
- Shared brand kits

**F12.2: Approval Workflows**
- Submit projects for review
- Comment and annotate on videos
- Approve/reject with feedback
- Version history

**F12.3: Activity Logs**
- Audit trail of all actions
- Who did what, when
- Filter by user, date, project

**AWS Services:** Cognito (user groups), DynamoDB (permissions), S3 (shared assets)

---

### F13: Brand Kit Management

**F13.1: Brand Assets**
- Upload logo (multiple formats)
- Define color palette (HEX codes)
- Upload fonts
- Voice guidelines (tone, style, keywords)

**F13.2: Automatic Application**
- All agents reference brand kit
- Script Writer uses brand voice
- Video Editor applies logo and colors
- Consistent branding across all content

**F13.3: Templates**
- Save project configurations as templates
- Recurring content types (weekly updates, product launches)
- Share templates across team

**AWS Services:** S3 (brand assets), DynamoDB (brand metadata)

---

## 6. Non-Functional Requirements

### NFR1: Performance

- **Video generation time:** <5 minutes for 60-second video
- **API response time:** <300ms for 95th percentile
- **WebSocket latency:** <100ms
- **Page load time:** <2 seconds

### NFR2: Scalability

- Auto-scale to handle 10,000 concurrent projects
- Lambda concurrency limits configured
- DynamoDB on-demand scaling
- S3 unlimited storage
- Step Functions can orchestrate 1M+ workflows

### NFR3: Availability

- **Uptime SLA:** 99.5% (AWS multi-AZ deployment)
- **AI provider fallback:** If primary fails, switch to fallback within 5 seconds
- CloudFront CDN for global low-latency access

### NFR4: Security

- **Encryption:** TLS 1.2+ for data in transit, AES-256 for data at rest (S3)
- **Authentication:** JWT tokens with 24-hour expiry
- **API keys:** Stored in AWS Secrets Manager
- **User data:** Isolated per user (row-level security in DynamoDB)
- **Compliance:** GDPR, SOC 2 ready (especially with Bedrock mode)

### NFR5: Cost Optimization (NEW)

- **Caching:** 65% cache hit rate target (Redis) to reduce AI API calls
- **Intelligent routing:** Use cheaper models for simple tasks
- **Batch processing:** Group similar tasks to reduce Lambda cold starts
- **Reserved capacity:** For predictable workloads at scale
- **Cost monitoring:** Real-time spend tracking per user, alerts at thresholds

### NFR6: Observability

- **Logging:** CloudWatch Logs for all Lambda functions
- **Metrics:** CloudWatch custom metrics (AI usage, costs, latency)
- **Tracing:** AWS X-Ray for distributed tracing
- **Alerting:** SNS notifications for errors, cost spikes
- **[NEW] AI Provider Monitoring:** Track each provider's health, latency, costs

### NFR7: Usability

- **Onboarding:** <5 minutes to create first video
- **Learning curve:** Non-technical users should succeed on first try
- **Mobile-responsive:** Works on tablets and phones
- **Accessibility:** WCAG 2.1 Level AA compliance

---

## 7. Technical Stack

### 7.1 Technology Philosophy

**"AWS-First Infrastructure + Best-of-Breed AI Services"**

We leverage AWS for 100% of our infrastructure (compute, storage, networking, orchestration) while intelligently routing AI inference tasks to optimal providers for quality and cost.

### 7.2 AWS Services (Core Platform - 100%)

**Compute & Orchestration:**
1. AWS Lambda - Serverless functions for all agents
2. AWS Step Functions - Workflow orchestration
3. Amazon ECS (optional) - For long-running video processing

**Storage & Database:**
4. Amazon S3 - Videos, scripts, assets, brand kits
5. Amazon DynamoDB - Users, projects, tasks, AI logs
6. Amazon ElastiCache (Redis) - Caching layer (65% hit rate target)

**Networking & Delivery:**
7. Amazon API Gateway - REST and WebSocket APIs
8. Amazon CloudFront - CDN for fast global delivery

**Authentication & Security:**
9. Amazon Cognito - User authentication and management
10. AWS Secrets Manager - API key storage (multi-provider)
11. AWS WAF - Web application firewall
12. AWS Shield - DDoS protection

**Monitoring & Logging:**
13. Amazon CloudWatch - Logs, metrics, alarms
14. AWS X-Ray - Distributed tracing
15. AWS Cost Explorer - Cost analysis

**Deployment & CI/CD:**
16. AWS Amplify - Frontend hosting, CI/CD
17. AWS SAM / CloudFormation - Infrastructure as Code

**Messaging:**
18. Amazon SQS - Task queues
19. Amazon SNS - Notifications (email, SMS)

### 7.3 AWS AI Services (Selective Use)

- **Amazon Rekognition** - Video/image analysis (AWS-native advantage)
- **Amazon Polly** - Text-to-speech (standard tier, fallback)
- **Amazon Bedrock** - Claude 3.5 Sonnet (enterprise fallback for compliance)

**Why selective?** Rekognition is best-in-class for video scene detection. Polly is cost-effective for standard voiceovers. Bedrock provides enterprise data privacy when required.

### 7.4 Third-Party AI Services (Task-Optimized)

**Script Generation:**
- **OpenAI GPT-4 Turbo** (Primary for creative writing)
  - Cost: $10/1M input, $30/1M output tokens
  - Best for: Complex narratives, brand voice, humor
- **Google Gemini 2.0 Flash** (Cost-optimized)
  - Cost: $0.15/1M input, $0.60/1M output tokens
  - Best for: Simple scripts, bulk generation, structured output

**Voiceover Generation:**
- **ElevenLabs API** (Primary for premium)
  - Cost: ~$0.30/1K characters
  - Best for: Natural emotion, voice cloning, pro-tier users
- **Amazon Polly** (Standard/Fallback)
  - Cost: $4/1M characters
  - Best for: Free tier, drafts, budget-conscious users

**SEO & Metadata:**
- **Google Gemini 2.0 Flash** (Primary)
  - Cost: $0.15/1M tokens (96% cheaper than GPT-4!)
  - Best for: Keyword research, structured JSON, metadata
- **OpenAI GPT-4 mini** (Alternative)
  - Cost: $0.15/1M input, $0.60/1M output tokens

**Image/Video Analysis:**
- **OpenAI CLIP** (Self-hosted on Lambda)
  - Cost: Compute only (no per-request fees)
  - Best for: B-roll relevance scoring
  - **Advantage:** Open source, no API lock-in

### 7.5 Open Source Tools

- **FFmpeg** - Video/audio processing (industry standard)
- **Whisper** (optional) - Audio transcription
- **CLIP** - Image-text similarity (PyTorch model on Lambda)

### 7.6 Frontend Technologies

- **Next.js 14** - React framework with SSR
- **React 18** - UI components
- **TypeScript** - Type safety
- **TailwindCSS** - Styling
- **Zustand** - State management
- **React Query** - Server state caching
- **Socket.io Client** - Real-time WebSocket

### 7.7 Backend Technologies

- **Python 3.11** - Lambda runtime (AI agents, video processing)
- **Node.js 18** - Lambda runtime (API handlers, social media)
- **LangChain** - Agent orchestration framework
- **Custom Provider Abstraction Layer** - Unified AI API interface

### 7.8 Third-Party APIs & Services

**Stock Media:**
- Pexels API, Unsplash API, Pixabay API (free tiers)

**Social Media:**
- YouTube Data API v3, Instagram Graph API, LinkedIn API, Twitter API v2

**Payment:**
- Stripe (international), Razorpay (India)

**Analytics:**
- Google Analytics, Mixpanel

### 7.9 DevOps & Tools

- **Docker** - Containerization
- **GitHub Actions** - CI/CD
- **Terraform** - Infrastructure as Code
- **Postman** - API testing
- **Jest / Pytest** - Unit testing
- **Cypress** - E2E testing

---

## 8. Success Metrics

### 8.1 Product Metrics

**Engagement:**
- Monthly Active Users (MAU)
- Videos created per user per month
- Retention rate (Day 1, Day 7, Day 30)
- Average session duration

**Quality:**
- User satisfaction score (CSAT)
- Net Promoter Score (NPS)
- Video completion rate (users who finish creation)
- Agent refinement iterations (lower = better quality)

**Business:**
- Conversion rate (free → pro → enterprise)
- Monthly Recurring Revenue (MRR)
- Customer Acquisition Cost (CAC)
- Lifetime Value (LTV)
- Churn rate

### 8.2 Technical Metrics

**Performance:**
- Video generation time (target: <5 min for 60s video)
- API latency (p50, p95, p99)
- Lambda cold start rate
- Cache hit rate (target: 65%)

**Reliability:**
- Uptime (target: 99.5%)
- Error rate (target: <0.1%)
- AI provider failover frequency
- Step Functions success rate

**Cost Efficiency (NEW):**
- Cost per video generated
- Cost per user per month
- AI cost breakdown by provider
- Savings vs. pure Bedrock baseline
- Break-even user count

### 8.3 AI-Specific Metrics (NEW)

**Provider Performance:**
- GPT-4 usage % vs. Gemini usage %
- ElevenLabs usage % vs. Polly usage %
- Average cost per script generated
- Average cost per voiceover generated
- Bedrock usage % (enterprise mode)

**Quality Comparison:**
- User preference: GPT-4 scripts vs. Gemini scripts (A/B test)
- User preference: ElevenLabs voice vs. Polly voice
- Agent refinement rate by provider

**Cost Optimization:**
- Total AI spend per month
- Savings vs. pure Bedrock approach
- Cache effectiveness (cost saved)
- Batch processing efficiency

### 8.4 Hackathon Demo Metrics

**For Judges:**
- Demo video quality (professional output)
- Time to generate (prove <5 minutes)
- Cost transparency (show ₹100 vs. ₹250 comparison)
- AWS service breadth (demonstrate 15+ services)
- AI provider switching (show "Try Different AI" button)

---

## 9. Risks & Mitigation

### 9.1 Technical Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **AI provider outage** | High | Medium | Automatic fallback to alternative provider within 5s |
| **AI provider cost increase** | High | Medium | Provider abstraction makes switching easy; multiple alternatives |
| **AWS cost overrun** | High | Medium | Billing alarms, per-user quotas, caching (65% hit rate) |
| **Video quality issues** | Medium | Low | Human-in-the-loop checkpoints, manual upload option |
| **Lambda timeout** | Medium | Low | Increase timeout, optimize code, use ECS for long tasks |
| **Cold start latency** | Low | High | Provisioned concurrency for critical functions |

### 9.2 Business Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **Competition from big tech** | High | Medium | Focus on India market, niche features, iterate fast |
| **User acquisition cost too high** | High | Low | Content marketing, creator partnerships, referral program |
| **Churn rate high** | Medium | Medium | Onboarding improvements, quality improvements, support |
| **Enterprise sales cycle long** | Medium | High | Start with SMBs, build case studies, freemium conversion |

### 9.3 Compliance & Legal Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **AI-generated content detection** | Medium | High | Humanization layer, transparency, allow manual edits |
| **Copyright issues (B-roll)** | High | Low | Use only licensed APIs, content ID matching, user responsibility clause |
| **Data privacy (GDPR, DPDPA)** | High | Low | Bedrock mode for enterprise, data encryption, user consent |
| **Terms of Service violations** | Medium | Medium | AI watermarking, usage guidelines, content moderation |

### 9.4 AI Provider Risks (NEW)

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **OpenAI rate limits** | Medium | Medium | Multiple API keys, gradual rollout, Gemini fallback |
| **ElevenLabs capacity** | Low | Low | Polly fallback, early capacity reservations |
| **Gemini API changes** | Medium | Low | Version pinning, monitor release notes, GPT-4 mini fallback |
| **Multi-provider complexity** | Low | High | Clean abstraction layer, comprehensive testing, monitoring |

---

## 10. Phased Roadmap

### Phase 1: Hackathon MVP (4 weeks)

**Week 1: Foundation**
- AWS infrastructure setup (Lambda, S3, DynamoDB, API Gateway)
- User authentication (Cognito)
- Provider abstraction layer
- Basic UI (Next.js)

**Week 2: Core Agents**
- Script Writer Agent (GPT-4 + Gemini routing)
- B-Roll Agent (CLIP self-hosted)
- Voiceover Agent (ElevenLabs + Polly)

**Week 3: Video Production**
- Video Editor Agent (FFmpeg + Rekognition)
- SEO Optimizer Agent (Gemini Flash)
- Step Functions workflow

**Week 4: Polish & Demo**
- Cost tracking dashboard
- UI refinements
- Demo video creation
- Pitch deck and presentation

**Deliverables:**
- Working prototype (can generate 60s video end-to-end)
- Cost comparison dashboard
- 5-minute live demo
- GitHub repository with documentation

### Phase 2: Beta Launch (Q1 2026, post-hackathon)

- Onboard 100 beta users
- Collect feedback, iterate
- Add podcast creation agent
- Mobile-responsive UI improvements
- Payment integration (Stripe, Razorpay)

### Phase 3: Public Launch (Q2 2026)

- Free tier (3 videos/month)
- Pro tier (₹499/month unlimited)
- Enterprise tier (₹4,999/month)
- Marketing push (content creators, agencies)
- Social media integrations (TikTok, X)

### Phase 4: Scale & Enterprise (Q3-Q4 2026)

- White-labeling for agencies
- API access for developers
- Agent marketplace (custom agents)
- International expansion (Southeast Asia, Middle East)
- Fundraising (Seed round)

---

## Appendices

### Appendix A: API Endpoints (Sample)

```
POST /api/projects/create
POST /api/projects/{id}/start
GET  /api/projects/{id}/status
POST /api/agents/script/generate
POST /api/agents/script/refine
POST /api/agents/voiceover/generate
POST /api/agents/broll/search
POST /api/agents/video/render
POST /api/agents/seo/optimize
GET  /api/ai-providers/status
POST /api/ai-providers/preferences (user settings)
GET  /api/analytics/cost-breakdown
GET  /api/analytics/project-stats
```

### Appendix B: Database Schema (DynamoDB)

**Users Table:**
- PK: user_id
- email, name, subscription_tier, created_at
- ai_preferences (JSON: provider choices)
- api_keys (encrypted, BYO keys)

**Projects Table:**
- PK: project_id
- SK: user_id
- title, platform, duration, status, created_at
- script (JSON), voiceover_url (S3), video_url (S3)
- ai_usage_log (JSON: costs per provider)

**AI Usage Logs Table:**
- PK: user_id
- SK: timestamp
- project_id, agent_type, provider_used, tokens, cost
- response_time, cache_hit (boolean)

### Appendix C: Cost Breakdown (1000 Users)

**Hybrid Approach:**
- OpenAI GPT-4: ₹35,000/month
- Google Gemini Flash: ₹500/month
- OpenAI GPT-4 mini: ₹3,000/month
- ElevenLabs: ₹12,450/month
- Amazon Polly: ₹1,660/month
- Amazon Rekognition: ₹12,450/month
- CLIP (Lambda compute): ₹4,000/month
- AWS Infrastructure: ₹64,634/month
- **Total: ₹1,33,694/month**

**Pure Bedrock Approach:**
- Amazon Bedrock (Claude): ₹2,50,000/month
- Amazon Polly: ₹3,320/month
- AWS Infrastructure: ₹62,084/month
- **Total: ₹3,15,404/month**

**Savings: 58%**

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Feb 10, 2026 | Team | Initial PRD with pure AWS architecture |
| 2.0 | Feb 15, 2026 | Team | Updated with hybrid AI architecture, cost optimization strategy |

---

**Questions or Feedback?**  
Contact: [your-email@example.com]  
GitHub: [github.com/your-repo/contentflow-ai]
