# Design Document: PathPilot AI-Powered Crowd-Shipping Platform

## Overview

PathPilot is a comprehensive AI-powered crowd-shipping platform that revolutionizes last-mile delivery in India by connecting Package_Senders with Commuters traveling similar routes. The system leverages Amazon Bedrock for intelligent route matching, supports multilingual voice interfaces for accessibility, and implements robust trust and safety mechanisms through security deposits and verification systems.

The platform addresses India's "Last-Mile Gap" by utilizing existing transportation capacity, achieving 60% cost reduction compared to traditional delivery services while maintaining zero additional vehicles for environmental sustainability.

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        MA[Mobile App]
        WA[Web App]
        VA[Voice Interface]
    end
    
    subgraph "API Gateway Layer"
        AG[API Gateway]
        LB[Load Balancer]
        AUTH[Authentication Service]
    end
    
    subgraph "Core Services"
        AIM[AI Matcher Service]
        TAS[Trust Agent Service]
        DMS[Delivery Management Service]
        PMS[Payment Management Service]
        NMS[Notification Service]
    end
    
    subgraph "AI/ML Layer"
        BR[Amazon Bedrock]
        ML[ML Pipeline]
        GPS[GPS Analytics]
    end
    
    subgraph "Data Layer"
        PDB[(Primary Database)]
        CACHE[(Redis Cache)]
        FS[File Storage]
        TSDB[(Time Series DB)]
    end
    
    subgraph "External Services"
        PSP[Payment Service Providers]
        SMS[SMS Gateway]
        MAP[Maps API]
        TRANS[Transport APIs]
    end
    
    MA --> AG
    WA --> AG
    VA --> AG
    AG --> LB
    LB --> AUTH
    AUTH --> AIM
    AUTH --> TAS
    AUTH --> DMS
    AUTH --> PMS
    AUTH --> NMS
    
    AIM --> BR
    AIM --> ML
    AIM --> GPS
    
    AIM --> PDB
    TAS --> PDB
    DMS --> PDB
    PMS --> PDB
    
    AIM --> CACHE
    TAS --> CACHE
    
    NMS --> SMS
    AIM --> MAP
    TAS --> TRANS
    PMS --> PSP
```

### Microservices Architecture

The system follows a microservices architecture with the following core services:

1. **AI Matcher Service**: Route matching and predictive analytics using Amazon Bedrock
2. **Trust Agent Service**: Identity verification, trust scoring, and risk assessment
3. **Delivery Management Service**: End-to-end delivery lifecycle management
4. **Payment Management Service**: Escrow, security deposits, and financial transactions
5. **Notification Service**: Multi-channel communication (voice, SMS, push notifications)
6. **User Management Service**: Registration, profiles, and authentication
7. **Compliance Service**: Prohibited items detection and regulatory compliance

## Components and Interfaces

### AI Matcher Service

**Purpose**: Intelligent route matching and predictive travel pattern analysis

**Key Components**:
- **Route Analyzer**: Processes delivery requests and commuter routes using Amazon Bedrock
- **Pattern Predictor**: Analyzes historical data to predict commuter availability
- **Compatibility Scorer**: Ranks matches based on route overlap, timing, and trust scores
- **Alternative Route Generator**: Suggests multi-hop deliveries with transfer points

**Interfaces**:
```typescript
interface AIMatcherService {
  findMatches(deliveryRequest: DeliveryRequest): Promise<Match[]>
  predictAvailability(commuterId: string): Promise<AvailabilityPrediction>
  updatePatterns(completedDelivery: CompletedDelivery): Promise<void>
  suggestAlternatives(deliveryRequest: DeliveryRequest): Promise<AlternativeRoute[]>
}

interface Match {
  commuterId: string
  compatibilityScore: number
  routeOverlap: number
  estimatedDeliveryTime: Date
  trustScore: number
}
```

### Trust Agent Service

**Purpose**: Identity verification, trust scoring, and behavioral analysis

**Key Components**:
- **Identity Verifier**: Government ID and phone number validation
- **Trust Calculator**: Dynamic trust scoring based on multiple factors
- **Behavior Analyzer**: Detects suspicious patterns and flags risks
- **Verification Manager**: Handles travel verification (tickets/GPS)

**Interfaces**:
```typescript
interface TrustAgentService {
  verifyIdentity(userId: string, documents: Document[]): Promise<VerificationResult>
  calculateTrustScore(userId: string): Promise<TrustScore>
  updateTrustScore(userId: string, feedback: DeliveryFeedback): Promise<void>
  flagSuspiciousActivity(userId: string, activity: Activity): Promise<void>
  verifyTravel(travelProof: TravelProof): Promise<TravelVerification>
}

interface TrustScore {
  score: number // 0-1000
  factors: TrustFactor[]
  lastUpdated: Date
  riskLevel: 'LOW' | 'MEDIUM' | 'HIGH'
}
```

### Voice Interface Service

**Purpose**: Multilingual voice processing for accessibility

**Key Components**:
- **Speech Recognition Engine**: Converts speech to text in 8+ Indic languages
- **Natural Language Processor**: Understands user intents and commands
- **Text-to-Speech Engine**: Generates natural voice responses
- **Language Detector**: Automatically identifies spoken language

**Interfaces**:
```typescript
interface VoiceInterfaceService {
  processVoiceCommand(audioData: Buffer, userId: string): Promise<VoiceResponse>
  synthesizeSpeech(text: string, language: Language): Promise<Buffer>
  detectLanguage(audioData: Buffer): Promise<Language>
  handleVoiceSession(sessionId: string, audioData: Buffer): Promise<VoiceResponse>
}

interface VoiceResponse {
  text: string
  audioResponse: Buffer
  action: VoiceAction
  confidence: number
}
```

### Delivery Management Service

**Purpose**: End-to-end delivery lifecycle management

**Key Components**:
- **Delivery Orchestrator**: Manages delivery state transitions
- **Tracking Manager**: Real-time location and status updates
- **Handoff Coordinator**: Manages package pickup and delivery confirmations
- **Dispute Resolver**: Handles delivery issues and conflicts

**Interfaces**:
```typescript
interface DeliveryManagementService {
  createDelivery(request: DeliveryRequest): Promise<Delivery>
  updateDeliveryStatus(deliveryId: string, status: DeliveryStatus): Promise<void>
  trackDelivery(deliveryId: string): Promise<DeliveryTracking>
  confirmHandoff(deliveryId: string, confirmation: HandoffConfirmation): Promise<void>
  resolveDispute(deliveryId: string, dispute: Dispute): Promise<Resolution>
}

interface Delivery {
  id: string
  packageSenderId: string
  commuterId: string
  status: DeliveryStatus
  timeline: DeliveryTimeline
  trackingId: string
}
```

### Payment Management Service

**Purpose**: Secure payment processing and financial management

**Key Components**:
- **Escrow Manager**: Holds payments until delivery completion
- **Security Deposit Handler**: Manages commuter security deposits
- **Payment Processor**: Integrates with multiple payment providers
- **Fee Calculator**: Calculates platform fees and commuter earnings

**Interfaces**:
```typescript
interface PaymentManagementService {
  processPayment(paymentRequest: PaymentRequest): Promise<PaymentResult>
  holdSecurityDeposit(commuterId: string, amount: number): Promise<DepositResult>
  releaseEscrow(deliveryId: string): Promise<ReleaseResult>
  processRefund(deliveryId: string, reason: string): Promise<RefundResult>
  calculateFees(deliveryRequest: DeliveryRequest): Promise<FeeBreakdown>
}

interface PaymentRequest {
  deliveryId: string
  amount: number
  paymentMethod: PaymentMethod
  currency: 'INR'
}
```

## Data Models

### Core Entities

**User Model**:
```typescript
interface User {
  id: string
  profile: UserProfile
  verification: VerificationStatus
  trustScore: TrustScore
  preferences: UserPreferences
  createdAt: Date
  lastActive: Date
}

interface UserProfile {
  name: string
  phone: string
  email?: string
  languages: Language[]
  preferredTransport: TransportMode[]
  address: Address
}
```

**Delivery Request Model**:
```typescript
interface DeliveryRequest {
  id: string
  packageSenderId: string
  origin: Location
  destination: Location
  packageDetails: PackageDetails
  urgency: UrgencyLevel
  maxPrice: number
  preferredDeliveryTime: TimeWindow
  specialInstructions?: string
  createdAt: Date
}

interface PackageDetails {
  description: string
  weight: number
  dimensions: Dimensions
  value: number
  fragile: boolean
  prohibitedItemsConfirmed: boolean
}
```

**Commuter Route Model**:
```typescript
interface CommuterRoute {
  id: string
  commuterId: string
  transportMode: TransportMode
  route: RoutePoints[]
  schedule: TravelSchedule
  capacity: CarryingCapacity
  verification: TravelVerification
  recurring: boolean
  createdAt: Date
}

interface TravelVerification {
  type: 'TICKET' | 'GPS'
  status: 'PENDING' | 'VERIFIED' | 'FAILED'
  proof?: TicketProof | GPSProof
  verifiedAt?: Date
}
```

**Delivery Model**:
```typescript
interface Delivery {
  id: string
  trackingId: string
  deliveryRequest: DeliveryRequest
  assignedCommuter: CommiterAssignment
  status: DeliveryStatus
  timeline: DeliveryEvent[]
  payment: PaymentDetails
  securityDeposit: SecurityDepositDetails
  feedback?: DeliveryFeedback
}

interface DeliveryStatus {
  current: 'CREATED' | 'MATCHED' | 'ACCEPTED' | 'PICKED_UP' | 'IN_TRANSIT' | 'DELIVERED' | 'CANCELLED'
  updatedAt: Date
  location?: Location
}
```

### Database Schema Design

**Primary Database (PostgreSQL)**:
- Users and profiles
- Delivery requests and assignments
- Payment transactions
- Trust scores and verification data

**Time Series Database (InfluxDB)**:
- GPS tracking data
- Performance metrics
- System analytics

**Cache Layer (Redis)**:
- Active delivery tracking
- User sessions
- Frequently accessed route data
- Real-time matching results

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*



<function_calls>
<invoke name="prework">
<parameter name="featureName">pathpilot

Based on the prework analysis, the following correctness properties ensure system reliability and compliance with requirements:

### Property 1: AI Matcher Response Time and Data Integration
*For any* delivery request, the AI_Matcher should analyze the route within 5 seconds while considering real-time traffic patterns, commuter schedules, and historical travel data
**Validates: Requirements 1.1, 1.2**

### Property 2: Intelligent Route Matching and Ranking
*For any* set of multiple commuters matching a route, the AI_Matcher should rank them by compatibility score combining route overlap, timing, and Trust_Score, and suggest alternatives when no exact matches exist
**Validates: Requirements 1.3, 1.4**

### Property 3: Machine Learning Adaptation
*For any* successful delivery completion, the AI_Matcher should update its models to improve future matching accuracy and incorporate seasonal patterns into long-term predictions
**Validates: Requirements 1.5, 2.5**

### Property 4: Predictive Analytics Accuracy
*For any* commuter with established travel patterns, the AI_Matcher should predict future availability with at least 85% accuracy and adjust predictions when travel disruptions occur
**Validates: Requirements 2.2, 2.3**

### Property 5: Multilingual Voice Processing
*For any* voice command in supported Indic languages (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam), the Voice_Interface should process and respond within 3 seconds, handle regional accents, and provide visual alternatives when voice input fails
**Validates: Requirements 3.1, 3.2, 3.4, 3.5**

### Property 6: Trust Score Management
*For any* user registration or delivery completion, the Trust_Agent should calculate and update Trust_Scores based on verification completeness, social media presence, and delivery feedback, while flagging suspicious behavior
**Validates: Requirements 4.1, 4.2, 4.3, 4.4**

### Property 7: Priority Matching System
*For any* delivery matching scenario, the system should prioritize verified commuters over unverified routes, high-performing users over others, and public transport users over private vehicle owners for environmental sustainability
**Validates: Requirements 5.3, 9.2, 10.7**

### Property 8: Delivery Lifecycle Management
*For any* delivery request, the system should generate unique tracking IDs, send notifications with required details when commuters accept, provide real-time location updates during transit, and require photo confirmation and digital signatures upon completion
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

### Property 9: Payment and Security Deposit Processing
*For any* delivery transaction, the system should hold payments in escrow until completion, collect security deposits equivalent to package value, and release both payments and deposits within 2 hours of successful delivery
**Validates: Requirements 11.3, 11.4, 12.2, 12.3**

### Property 10: Pricing Transparency and Compliance
*For any* delivery price calculation, the system should ensure prices are at least 60% lower than traditional services, consider all specified factors (distance, size, urgency, availability), display all fees upfront, and maintain platform commission below 15%
**Validates: Requirements 7.1, 7.2, 7.3, 12.4**

### Property 11: Transport Mode Weight Management
*For any* package matching scenario, the system should enforce appropriate weight limits based on transport mode (15kg for train/bus, 7kg for metro, airline allowance for flights, custom limits for private vehicles) and consider existing luggage weight for public transport
**Validates: Requirements 14.1, 14.2, 14.3, 14.5**

### Property 12: Verification and Compliance System
*For any* commuter route registration, the system should require appropriate verification (tickets for public transport, GPS for private vehicles), perform OCR and API validation for tickets, and use real-time GPS tracking for private vehicle verification
**Validates: Requirements 10.1, 10.2, 10.3, 10.4**

### Property 13: Prohibited Items Detection and Handling
*For any* package description, the system should scan for prohibited items using AI, reject requests containing prohibited items, require content declarations, and allow penalty-free refusal of suspected prohibited items during handoff
**Validates: Requirements 13.2, 13.3, 13.4, 13.5**

### Property 14: Communication Security and Accessibility
*For any* communication between Package_Senders and Commuters, the system should implement end-to-end encryption, provide multilingual support, offer offline functionality during poor connectivity, and maintain accessibility standards for visual impairments
**Validates: Requirements 11.6, 8.2, 8.4, 3.3**

### Property 15: Financial Transaction Round-Trip
*For any* payment method (UPI, digital wallets, net banking, cash-on-delivery), processing a payment and then querying the transaction history should return the same transaction details with proper receipts generated
**Validates: Requirements 12.1, 12.6**

## Error Handling

### AI Matcher Service Error Handling

**Route Analysis Failures**:
- **Timeout Handling**: If Amazon Bedrock doesn't respond within 5 seconds, fall back to cached route suggestions
- **Data Unavailability**: When real-time traffic data is unavailable, use historical patterns with confidence indicators
- **No Matches Found**: Automatically suggest alternative routes with transfer points or extended time windows

**Prediction Failures**:
- **Insufficient Data**: For new commuters without patterns, use general area statistics
- **Disruption Handling**: When transport APIs are down, rely on user-reported status updates
- **Accuracy Degradation**: If prediction accuracy falls below 80%, trigger model retraining

### Trust Agent Service Error Handling

**Verification Failures**:
- **Document Processing Errors**: Allow manual review for unclear government IDs
- **API Unavailability**: Queue verification requests for retry when transport provider APIs are down
- **Suspicious Activity Detection**: Implement graduated responses (warning → temporary suspension → permanent ban)

**Trust Score Calculation Errors**:
- **Missing Data**: Use conservative default scores when verification data is incomplete
- **Feedback Conflicts**: Implement dispute resolution mechanism for conflicting delivery feedback
- **Score Manipulation**: Detect and prevent artificial trust score inflation

### Voice Interface Service Error Handling

**Speech Recognition Failures**:
- **Language Detection Errors**: Ask for clarification in the most likely detected language
- **Accent Recognition Issues**: Provide phonetic alternatives and learning from corrections
- **Audio Quality Problems**: Request clearer audio input or switch to text interface

**Response Generation Failures**:
- **TTS Service Downtime**: Fall back to text responses with visual indicators
- **Language Support Gaps**: Provide English fallback with apology in detected language
- **Context Loss**: Maintain conversation state across service interruptions

### Payment Service Error Handling

**Transaction Failures**:
- **Payment Gateway Downtime**: Queue transactions for retry with user notification
- **Insufficient Funds**: Provide clear error messages and alternative payment options
- **Security Deposit Issues**: Allow partial deposits with adjusted package value limits

**Escrow Management Failures**:
- **Release Timing Issues**: Implement automatic retry with escalation to manual review
- **Dispute Resolution**: Provide structured process with evidence collection and arbitration
- **Refund Processing**: Ensure refunds are processed within SLA even during system issues

## Testing Strategy

### Dual Testing Approach

The PathPilot system requires comprehensive testing using both unit tests and property-based tests to ensure reliability and correctness across all scenarios.

**Unit Testing Focus**:
- Specific API endpoint behaviors and error conditions
- Integration points between microservices
- Edge cases for payment processing and security deposits
- Multilingual voice interface with specific language samples
- Compliance with Indian transport regulations

**Property-Based Testing Focus**:
- Universal properties that hold across all inputs and scenarios
- AI matching algorithm correctness with randomized delivery requests
- Trust scoring consistency across different user profiles
- Payment processing reliability with various transaction scenarios
- Voice interface robustness across language variations

### Property-Based Testing Configuration

**Testing Framework**: Use Hypothesis (Python) or fast-check (TypeScript) for property-based testing
**Test Iterations**: Minimum 100 iterations per property test to ensure comprehensive coverage
**Test Tagging**: Each property test must reference its corresponding design document property

**Example Property Test Tags**:
- **Feature: pathpilot, Property 1**: AI Matcher Response Time and Data Integration
- **Feature: pathpilot, Property 9**: Payment and Security Deposit Processing
- **Feature: pathpilot, Property 13**: Prohibited Items Detection and Handling

### Integration Testing Strategy

**End-to-End Scenarios**:
- Complete delivery lifecycle from request creation to completion
- Multi-hop deliveries with transfer points
- Payment disputes and resolution processes
- Trust score evolution over multiple deliveries

**Performance Testing**:
- AI matching response times under various load conditions
- Voice interface latency across different languages and accents
- Payment processing throughput during peak usage
- Database performance with large-scale route matching

### Security Testing

**Authentication and Authorization**:
- JWT token validation and expiration handling
- Role-based access control for different user types
- API rate limiting and abuse prevention

**Data Protection**:
- End-to-end encryption verification for user communications
- PII data handling compliance with Indian data protection laws
- Secure storage of government ID documents and verification data

**Financial Security**:
- Payment gateway integration security
- Security deposit handling and fraud prevention
- Transaction audit trails and compliance reporting

### Compliance Testing

**Regulatory Compliance**:
- Indian Railways weight limit enforcement
- Aviation Authority baggage regulations compliance
- Postal regulations for prohibited items

**Accessibility Testing**:
- Voice interface testing with native speakers of supported languages
- Visual accessibility compliance for users with impairments
- Offline functionality testing in low-connectivity scenarios

This comprehensive testing strategy ensures that PathPilot meets all functional requirements while maintaining high reliability, security, and user experience standards across India's diverse linguistic and technological landscape.