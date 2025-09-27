Proposal: Vahan Bazar
Title
Vahan Bazar: A Trusted AI + Blockchain Powered Marketplace for Used Vehicles

Problem Statement
India’s used vehicle market suffers from fraudulent listings, forged RC documents, mismatched ownership details, lack of transparent pricing, and delays in ownership transfer. Buyers face trust issues, and sellers struggle to prove authenticity. Current marketplaces do not fully integrate with government Vahan data, AI/ML fraud detection, blockchain history, or IoT EV health checks, leaving a trust and transparency gap.

Objective
To build a secure, transparent, and government-verified marketplace for buying and selling vehicles using Vahan API integration, AI-based fraud detection, blockchain-backed ownership history, and IoT-enabled EV health verification.

Key Features
Vahan API Integration – Auto-verification of RC, insurance, PUC, and ownership.
DigiLocker/eKYC Verification – Ensures only verified sellers can list vehicles.
AI/ML Fraud Detection – Detect duplicate chassis numbers, fake RCs, or mismatches.
Blockchain Ownership Ledger – Tamper-proof record of ownership transfers.
AI-based Fair Pricing – Predicts accurate market value using mileage, age, insurance, EV battery health.
IoT/OBD Integration (for EVs) – Verifies odometer readings and battery status.
Trust Score for Buyers – Every listing gets a trust score (0–100) for easy decision making.

Prototype Plan (Hackathon-Friendly)
 Phase 1 (Day 1–2: MVP)

Frontend:
Seller uploads RC number → system fetches mock Vahan data.
Buyer views listing with ✅ “Verified by Vahan” badge.

Backend:
REST/GraphQL API with mock Vahan DB.
Basic database (PostgreSQL/MongoDB) for storing users/listings.

ML:
Rule-based fraud detection (duplicate chassis, expired insurance).

UI Mockups:
Screens: Seller RC upload, Verified listing with trust score, Ownership history card.

Phase 2 (Day 3: Demo-Ready)
Add Trust Score calculation (RC verified + insurance + history).
AI-based pricing prototype (simple regression model).
Blockchain PoC storing ownership transfer events (testnet).
Slide deck & live demo video recording.

 Phase 3 (Post-Hackathon Expansion)
Real Vahan API integration (with MoRTH approval).
DigiLocker eKYC for seller verification.
IoT/OBD integration for real-time EV health checks.
Secure escrow-based payment and Parivahan ownership transfer.

 Deliverables

Working Prototype (Web App) – Seller RC verification → Verified listing → Buyer trust score view.
Presentation Deck – Problem, solution, workflow, tech stack, impact.
Demo Video – Walkthrough of seller → Vahan verification → Buyer trust view.
