# Requirements Document

## Introduction

PathPilot is an AI-powered crowd-shipping platform that addresses India's "Last-Mile Gap" by connecting people needing to send packages with commuters already traveling in that direction. The platform leverages Amazon Bedrock for intelligent route matching and predictive travel patterns, providing a sustainable and cost-effective alternative to traditional delivery services with 60% cost reduction while supporting both urban congestion relief and rural connectivity.

## Glossary

- **PathPilot_System**: The complete AI-powered crowd-shipping platform
- **AI_Matcher**: Amazon Bedrock-powered component for route analysis and travel pattern matching
- **Voice_Interface**: Multilingual voice-first interface supporting Indic languages
- **Trust_Agent**: AI component for identity verification and behavior tracking
- **Package_Sender**: User who needs to send a package
- **Commuter**: User who travels and can carry packages
- **Delivery_Request**: A request to send a package from origin to destination
- **Travel_Route**: A commuter's planned journey path
- **Trust_Score**: Numerical rating representing user reliability and safety
- **Community_Network**: The ecosystem of users participating in crowd-shipping
- **Security_Deposit**: Refundable amount held from commuters to ensure package safety
- **Public_Transport**: Government-regulated transport (train, bus, metro, flight)
- **Private_Vehicle**: Personal transport (car, motorcycle, bicycle) with flexible regulations
- **GPS_Verification**: Location-based verification system for private vehicle routes
- **Prohibited_Items**: Items banned from crowd-shipping for safety and legal compliance

## Requirements

### Requirement 1: AI-Powered Route Matching

**User Story:** As a Package_Sender, I want the system to intelligently match my delivery needs with suitable commuters, so that I can find reliable and cost-effective delivery options.

#### Acceptance Criteria

1. WHEN a Delivery_Request is submitted, THE AI_Matcher SHALL analyze the route using Amazon Bedrock within 5 seconds
2. WHEN analyzing routes, THE AI_Matcher SHALL consider real-time traffic patterns, commuter schedules, and historical travel data
3. WHEN multiple commuters match a route, THE AI_Matcher SHALL rank them by compatibility score combining route overlap, timing, and Trust_Score
4. WHEN no exact matches exist, THE AI_Matcher SHALL suggest alternative routes with transfer points
5. THE AI_Matcher SHALL continuously learn from successful deliveries to improve future matching accuracy

### Requirement 2: Predictive Travel Pattern Analysis

**User Story:** As the PathPilot_System, I want to predict commuter travel patterns, so that I can proactively suggest delivery opportunities and optimize matching efficiency.

#### Acceptance Criteria

1. THE AI_Matcher SHALL analyze historical travel data to identify recurring commuter patterns
2. WHEN a commuter has established travel patterns, THE AI_Matcher SHALL predict future availability with 85% accuracy
3. WHEN travel disruptions occur, THE AI_Matcher SHALL adjust predictions using real-time data feeds
4. THE AI_Matcher SHALL identify peak delivery corridors and suggest optimal timing for Package_Senders
5. WHEN seasonal patterns emerge, THE AI_Matcher SHALL incorporate them into long-term predictions

### Requirement 3: Voice-First Multilingual Interface

**User Story:** As a rural Package_Sender with limited literacy, I want to interact with the platform using voice commands in my local language, so that I can access delivery services without technical barriers.

#### Acceptance Criteria

1. THE Voice_Interface SHALL support at least 8 major Indic languages including Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, and Malayalam
2. WHEN a user speaks a command, THE Voice_Interface SHALL process it and respond within 3 seconds
3. WHEN language detection is uncertain, THE Voice_Interface SHALL ask for clarification in the most likely detected language
4. THE Voice_Interface SHALL handle regional accents and dialects within each supported language
5. WHEN voice input fails, THE Voice_Interface SHALL provide simple visual alternatives with minimal text

### Requirement 4: Automated Trust and Risk Scoring

**User Story:** As a Commuter, I want the system to verify the identity and reliability of Package_Senders, so that I can safely participate in deliveries without security concerns.

#### Acceptance Criteria

1. WHEN a new user registers, THE Trust_Agent SHALL verify their identity using government ID and phone number validation
2. THE Trust_Agent SHALL calculate initial Trust_Score based on verification completeness and social media presence
3. WHEN a delivery is completed, THE Trust_Agent SHALL update Trust_Scores for both Package_Sender and Commuter based on feedback
4. WHEN suspicious behavior is detected, THE Trust_Agent SHALL flag the user and temporarily suspend their account
5. THE Trust_Agent SHALL require additional verification for high-value packages above ₹5000

### Requirement 5: Community-Driven Network Management

**User Story:** As a member of the Community_Network, I want transparent and fair management of the delivery ecosystem, so that I can trust the platform and participate actively.

#### Acceptance Criteria

1. THE PathPilot_System SHALL maintain a public dashboard showing community statistics and performance metrics
2. WHEN disputes arise, THE PathPilot_System SHALL provide a structured resolution process with community moderators
3. THE PathPilot_System SHALL implement a reputation system where high-performing users receive priority matching
4. WHEN network capacity is low in an area, THE PathPilot_System SHALL incentivize commuters with dynamic pricing
5. THE PathPilot_System SHALL ensure fair distribution of delivery opportunities across all active commuters

### Requirement 6: End-to-End Delivery Lifecycle Management

**User Story:** As a Package_Sender, I want complete visibility and control over my package throughout the delivery process, so that I can track progress and ensure successful completion.

#### Acceptance Criteria

1. WHEN a Delivery_Request is created, THE PathPilot_System SHALL generate a unique tracking ID and delivery timeline
2. WHEN a commuter accepts a delivery, THE PathPilot_System SHALL notify the Package_Sender with commuter details and estimated delivery time
3. WHEN the package is picked up, THE PathPilot_System SHALL send real-time location updates to the Package_Sender
4. WHEN delivery is completed, THE PathPilot_System SHALL require photo confirmation and digital signature from the recipient
5. IF delivery fails or is delayed, THE PathPilot_System SHALL automatically suggest alternative commuters or refund options

### Requirement 7: Cost-Effective Pricing Model

**User Story:** As a Package_Sender, I want transparent and affordable pricing that is significantly cheaper than traditional delivery services, so that I can access delivery services within my budget.

#### Acceptance Criteria

1. THE PathPilot_System SHALL calculate delivery prices that are at least 60% lower than traditional courier services
2. WHEN calculating prices, THE PathPilot_System SHALL consider distance, package size, urgency, and commuter availability
3. THE PathPilot_System SHALL display all fees upfront with no hidden charges
4. WHEN demand is high, THE PathPilot_System SHALL implement surge pricing with clear notifications to users
5. THE PathPilot_System SHALL offer bulk delivery discounts for frequent Package_Senders

### Requirement 8: Accessibility and Inclusion Features

**User Story:** As a non-tech-savvy rural user, I want simple and intuitive interfaces that work on basic smartphones, so that I can use the platform regardless of my technical expertise.

#### Acceptance Criteria

1. THE PathPilot_System SHALL work on smartphones with Android 6.0 or higher and basic internet connectivity
2. WHEN network connectivity is poor, THE PathPilot_System SHALL cache essential functions for offline use
3. THE Voice_Interface SHALL provide audio tutorials in local languages for new users
4. THE PathPilot_System SHALL use large, clear visual elements with high contrast for users with visual impairments
5. WHEN users need help, THE PathPilot_System SHALL provide local language customer support via voice calls

### Requirement 9: Sustainability and Environmental Impact

**User Story:** As an environmentally conscious user, I want the platform to minimize environmental impact by utilizing existing transportation, so that I can contribute to sustainable logistics.

#### Acceptance Criteria

1. THE PathPilot_System SHALL track and display carbon footprint savings compared to traditional delivery methods
2. THE PathPilot_System SHALL prioritize public transportation users over private vehicle owners in matching algorithms
3. WHEN multiple delivery options exist, THE PathPilot_System SHALL highlight the most environmentally friendly choice
4. THE PathPilot_System SHALL maintain metrics showing zero additional vehicles used for deliveries
5. THE PathPilot_System SHALL provide users with sustainability impact reports showing their contribution to emission reduction

### Requirement 10: Travel Verification and Credibility

**User Story:** As a Package_Sender, I want to verify that commuters have legitimate travel plans, so that I can trust they will actually be traveling the route they claim.

#### Acceptance Criteria

1. WHEN a Commuter registers a public transport route, THE PathPilot_System SHALL require them to upload a confirmed travel ticket (train, bus, flight, or metro)
2. WHEN a Commuter registers a private vehicle route, THE PathPilot_System SHALL require them to provide GPS-based route verification and estimated travel time
3. WHEN a ticket is uploaded for public transport, THE PathPilot_System SHALL verify the ticket authenticity using OCR and validation against transport provider APIs where available
4. WHEN private vehicle routes are registered, THE PathPilot_System SHALL use real-time GPS tracking to verify the commuter is actually traveling the declared route
5. WHEN ticket verification is successful for public transport, THE PathPilot_System SHALL extract route, timing, and seat/booking details automatically
6. WHEN a Commuter's travel is delayed or cancelled, THE PathPilot_System SHALL notify affected Package_Senders and suggest alternative commuters
7. THE PathPilot_System SHALL give priority matching to verified commuters (ticket holders for public transport, GPS-verified for private vehicles) over unverified routes
8. WHEN frequent commuters establish reliable patterns with consistent GPS verification, THE PathPilot_System SHALL allow them to register recurring routes with reduced verification requirements

### Requirement 11: Security and Package Safety

**User Story:** As a Package_Sender, I want assurance that my package will be handled safely and securely throughout the delivery process, so that I can trust the platform with valuable items.

#### Acceptance Criteria

1. WHEN a package is handed to a commuter, THE PathPilot_System SHALL require both parties to verify package condition through photos and digital confirmation
2. WHEN package handoff occurs, THE Commuter SHALL have the option to inspect and refuse packages that don't match the description or appear damaged
3. WHEN a Commuter accepts a delivery, THE PathPilot_System SHALL hold a security deposit from the Commuter equivalent to the declared package value (minimum ₹500, maximum ₹10000)
4. WHEN delivery is successfully completed, THE PathPilot_System SHALL release the security deposit to the Commuter within 2 hours
5. WHEN packages contain fragile or valuable items, THE PathPilot_System SHALL match only with commuters who have completed safety training and maintain high Trust_Scores
6. THE PathPilot_System SHALL implement end-to-end encryption for all communication between Package_Senders and Commuters
7. IF package damage or loss occurs, THE PathPilot_System SHALL deduct compensation from the Commuter's security deposit and transfer it to the Package_Sender within 24 hours

### Requirement 12: Payment and Financial Management

**User Story:** As a user of PathPilot, I want secure and convenient payment processing with multiple options, so that I can easily pay for deliveries and receive earnings without financial barriers.

#### Acceptance Criteria

1. THE PathPilot_System SHALL support multiple payment methods including UPI, digital wallets, net banking, and cash-on-delivery
2. WHEN a delivery is booked, THE PathPilot_System SHALL hold the payment in escrow until successful delivery confirmation
3. WHEN delivery is completed successfully, THE PathPilot_System SHALL automatically release payment to the Commuter minus platform fees within 2 hours
4. THE PathPilot_System SHALL provide transparent fee structure showing platform commission (maximum 15% of delivery fee)
5. WHEN cash-on-delivery is selected, THE PathPilot_System SHALL facilitate cash collection by the Commuter and digital payment to the platform
6. THE PathPilot_System SHALL generate digital receipts and maintain transaction history for all users
7. WHEN payment disputes arise, THE PathPilot_System SHALL provide a resolution mechanism with refund processing within 48 hours

### Requirement 13: Prohibited Items and Compliance

**User Story:** As a Package_Sender, I want clear guidelines on what items can be shipped, so that I comply with legal requirements and ensure safe transportation.

#### Acceptance Criteria

1. THE PathPilot_System SHALL maintain a comprehensive list of prohibited items including hazardous materials, illegal substances, weapons, perishable food items, and fragile electronics
2. WHEN a Package_Sender describes their package, THE PathPilot_System SHALL scan the description using AI to detect potentially prohibited items
3. WHEN prohibited items are detected, THE PathPilot_System SHALL reject the delivery request and provide alternative shipping suggestions
4. THE PathPilot_System SHALL require Package_Senders to declare package contents and confirm they contain no prohibited items
5. WHEN Commuters suspect prohibited items during handoff inspection, THE PathPilot_System SHALL allow them to refuse the delivery without penalty
6. THE PathPilot_System SHALL comply with Indian postal regulations and transport authority guidelines for item restrictions
7. WHEN regulatory changes occur, THE PathPilot_System SHALL update prohibited items list and notify all users within 24 hours

### Requirement 14: Weight Limits and Transport Regulations

**User Story:** As a Commuter, I want clear weight limits and regulatory compliance for packages I carry, so that I don't violate transport rules or exceed my carrying capacity.

#### Acceptance Criteria

1. THE PathPilot_System SHALL enforce government transport weight limits: 15kg for train/bus passengers, 7kg for metro users, and airline baggage allowance for flight passengers
2. WHEN a Commuter travels by private vehicle (car, motorcycle, bicycle), THE PathPilot_System SHALL allow them to set their own weight and size limits based on available space
3. WHEN a Package_Sender creates a delivery request, THE PathPilot_System SHALL apply weight restrictions based on the matched commuter's transport mode
4. THE PathPilot_System SHALL comply with Indian Railways, State Transport, and Aviation Authority regulations only for government/public transport users
5. WHEN matching packages with public transport commuters, THE PathPilot_System SHALL consider their existing luggage weight to ensure total weight stays within regulatory limits
6. THE PathPilot_System SHALL clearly distinguish between government transport regulations and private vehicle flexibility in user guidelines
7. WHEN commuters register their transport mode, THE PathPilot_System SHALL educate them about applicable regulations and their responsibilities based on their chosen transport type