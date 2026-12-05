# P01 — Customer Discovery and Requirements

## Document Control

- Version: 0.1
- Status: Draft — Pending Review
- Technical Owner: Staff AI Deployment Engineer
- Company Reference: AT
- Classification: Independent Educational Simulation

## 1. Customer Discovery Summary

The simulated customer kickoff meeting identified
the need for an agentic AI solution to reduce manual
supply chain risk investigations and improve
evidence quality and operational efficiency.

## 2. Current Business Environment

Compliance officers manually investigate supplier
and shipment risks across disconnected systems.

Current applications include:

- SAP ERP — supplier and purchasing information.
- CargoWise — shipment and logistics information.
- SharePoint Online — supporting documents.
- Customer AWS — existing integration services.

## 3. Business Objectives

- Reduce manual investigation effort.
- Improve investigation speed.
- Improve evidence quality and traceability.
- Identify potential supply chain risks.
- Preserve human compliance decision-making.

## 4. Proposed Business Performance Targets

| Metric | Current State | Target State |
|---|---|---|
| Weekly investigations | 300 | At least 300 |
| Average investigation time | 45 minutes | 10 minutes |
| Evidence traceability | Manual | System-supported |
| Compliance decisions | Human | Human |

Performance figures are simulated and require
validation before formal acceptance.

## 5. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Retrieve authorised supplier information |
| FR-02 | Retrieve shipment records |
| FR-03 | Retrieve supporting documents |
| FR-04 | Resolve supplier identities across systems |
| FR-05 | Investigate potential supply chain risks |
| FR-06 | Generate evidence-backed findings |
| FR-07 | Support human compliance review |
| FR-08 | Integrate approved external risk intelligence |
| FR-09 | Report missing or incomplete evidence |
| FR-10 | Record relevant investigation activities |

## 6. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Secure communication |
| NFR-02 | Restricted information access |
| NFR-03 | Reliable integration and error handling |
| NFR-04 | Scalable application architecture |
| NFR-05 | Monitoring and audit capabilities |
| NFR-06 | Evidence traceability |
| NFR-07 | Responsible AI operation |

## 7. Proposed Integration Requirements

### SAP ERP

- Confirm available API services and versions.
- Confirm supported supplier information fields.
- Establish authorised read-only access.

### Customer AWS

- Validate existing integration services.
- Confirm network connectivity.
- Evaluate connector reuse before custom development.

### CargoWise

- Confirm supported integration interfaces.
- Establish shipment information requirements.
- Investigate supplier identifier inconsistencies.

### SharePoint Online

- Confirm approved document locations.
- Establish appropriate document access.
- Validate evidence matching requirements.

### External Risk Intelligence

- Identify approved information sources.
- Establish information freshness requirements.
- Maintain source references.

## 8. Secure by Design Requirements

- Apply least-privilege access.
- Protect credentials and access tokens.
- Encrypt sensitive information.
- Identify and document trust boundaries.
- Maintain customer information isolation.
- Record relevant audit events.
- Preserve human oversight.
- Do not fabricate missing evidence.
- Use synthetic information during training.

## 9. Proposed Acceptance Criteria

- Retrieve expected synthetic supplier records.
- Match supplier records with associated shipments.
- Retrieve relevant supporting documents.
- Detect deliberately seeded synthetic risk indicators.
- Generate findings with supporting evidence references.
- Report failed integrations and missing information.
- Preserve human compliance decision-making authority.
- Demonstrate investigation performance against
  validated business targets.

## 10. Initial Engineering Risks

| ID | Risk |
|---|---|
| R-01 | Unavailable or restricted API access |
| R-02 | Inconsistent supplier identifiers |
| R-03 | Incomplete shipment information |
| R-04 | Missing supporting documents |
| R-05 | Incorrect AI-generated conclusions |
| R-06 | Unauthorised information exposure |
| R-07 | Unconfirmed integration performance |

## 11. Dependencies and Outstanding Questions

- Customer IT confirmation of current-state architecture.
- SAP administrator confirmation of supported APIs.
- Existing integration service assessment.
- Security and access-control requirements.
- Information field definitions and sample records.
- Validated customer performance baseline.
- Architecture review and approval.

## 12. Stakeholders and Responsibilities

- Staff AI Deployment Engineer:
  Technical discovery, architecture and implementation.

- Solutions Architect:
  Architecture collaboration and technical review.

- Security Architect:
  Security requirements and design review.

- Customer IT Manager:
  Customer infrastructure and authorised access.

- Customer Compliance Manager:
  Business requirements and acceptance criteria.

- Project Manager:
  Delivery coordination and dependency tracking.

## 13. Next Engineering Deliverables

1. Current State Architecture (As-Is).
2. Gap Analysis.
3. Target State Architecture (To-Be).
4. Transition Architecture.
5. High-Level and Low-Level Design.
6. Secure by Design documentation.
7. Architecture and security review.
8. Technical implementation.

## 14. Approval Status

This document contains proposed requirements from
a simulated customer discovery meeting.

No actual AT customer meeting, customer approval
or production system access has occurred.
