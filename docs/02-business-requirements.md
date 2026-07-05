# 02 - Business Requirements

Version: 1.0

Status: Draft

Author: Architecture Team

---

# Purpose

This document defines the business requirements for the Textile Commerce Automation Platform (TCAP).

The objective of this document is to describe the business processes, business rules, actors, workflows, constraints, and operational requirements that the platform must support.

This document intentionally excludes technical implementation details.

---

# Business Overview

Textile merchants increasingly use messaging platforms such as Telegram and WhatsApp as their primary sales channels.

Merchants publish product images in groups or channels.

Customers browse these products and place orders by replying to the product message.

Currently, almost every business activity after receiving a customer order is performed manually.

The platform aims to automate these repetitive operational activities while ensuring that the merchant retains complete control over business decisions.

---

# Business Objectives

The platform shall enable merchants to:

- Publish products through messaging platforms.
- Automatically create a digital product catalog.
- Allow customers to place orders by replying to product messages.
- Allow merchants to approve or reject customer orders.
- Automate invoicing.
- Automate payment request generation.
- Maintain inventory records.
- Maintain customer history.
- Reduce manual effort.
- Improve order accuracy.
- Improve response time.
- Increase operational efficiency.

---

# Business Actors

## Merchant

The merchant owns the textile business.

Responsibilities

- Publish products.
- Maintain inventory.
- Approve customer orders.
- Reject unavailable products.
- Review payments.
- Manage customers.

The merchant remains the final decision maker.

---

## Customer

Customers browse products.

Customers can

- Reply to products.
- Request quantity.
- Ask questions.
- Confirm purchases.
- Complete payments.

Customers never require a separate application.

---

## Platform

The platform automates business operations.

Responsibilities

- Create product catalog.
- Maintain inventory.
- Track conversations.
- Create orders.
- Generate invoices.
- Generate payment requests.
- Notify customers.
- Maintain audit history.

---

## Administrator

The administrator manages platform configuration.

Responsibilities

- Merchant onboarding.
- User management.
- Configuration.
- Monitoring.
- Support.

---

# Business Process Overview

The platform supports five major business processes.

1. Product Publishing

2. Customer Ordering

3. Merchant Approval

4. Order Automation

5. Payment Completion

---

# Business Process 1 - Product Publishing

Description

The merchant publishes a product using a messaging platform.

Business Inputs

- Product Image
- Caption
- Price
- Optional description

Business Outputs

- Product Catalog Entry
- Product Identifier
- Searchable Product

Business Rules

BR-001

Every published product shall have a unique Product ID.

BR-002

Every product belongs to exactly one merchant.

BR-003

A product must contain at least one image.

BR-004

Price must be available before orders can be accepted.

BR-005

Products remain available until the merchant marks them unavailable.

---

# Business Process 2 - Customer Ordering

Description

Customers place orders by replying to product messages.

Business Inputs

Customer Reply

Examples

"I need 2"

"Book this"

"Available?"

Business Outputs

Pending Order

Business Rules

BR-006

Orders shall always reference exactly one product.

BR-007

Every order belongs to one customer.

BR-008

Every order belongs to one merchant.

BR-009

Customers may place multiple orders.

BR-010

Orders shall initially be created with Pending status.

---

# Business Process 3 - Merchant Approval

Description

The merchant reviews customer requests.

Merchant options

Approve

Reject

Unavailable

Business Rules

BR-011

The platform shall never automatically approve customer orders.

BR-012

Merchant approval is mandatory.

BR-013

Rejected orders remain stored for audit.

BR-014

Unavailable products remain searchable but cannot be ordered.

---

# Business Process 4 - Order Automation

Description

Once approved, the platform performs operational activities.

Business Activities

Reserve inventory.

Create invoice.

Generate payment request.

Notify customer.

Update order status.

Business Rules

BR-015

Automation starts only after merchant approval.

BR-016

Inventory must be reserved before payment.

BR-017

Invoice shall reference one approved order.

BR-018

Payment request shall reference one invoice.

---

# Business Process 5 - Payment Completion

Description

Customers complete payment.

Business Outputs

Paid Order

Business Rules

BR-019

Payments shall always reference one order.

BR-020

Paid orders cannot return to Pending.

BR-021

Payment status shall be tracked.

---

# Product Requirements

The platform shall maintain a product catalog.

Each product should contain

- Product ID
- Merchant
- SKU
- Price
- Images
- Status
- Inventory
- Metadata

Products may have

- Fabric
- Colour
- Pattern
- Border
- Category
- Occasion

---

# Customer Requirements

The platform shall maintain customer information.

Each customer shall have

- Customer ID
- Name
- Contact
- Order History
- Payment History

Customers may purchase multiple products.

---

# Inventory Requirements

The platform shall maintain inventory.

Business Rules

BR-022

Inventory shall never become negative.

BR-023

Inventory reservation occurs after merchant approval.

BR-024

Inventory shall be released if an order is cancelled.

BR-025

Inventory updates shall be auditable.

---

# Order Requirements

Each order shall contain

- Order Number
- Customer
- Merchant
- Product
- Quantity
- Price
- Status
- Payment Status

Business Rules

BR-026

Orders cannot exist without customers.

BR-027

Orders cannot exist without products.

BR-028

Orders remain immutable after completion except for administrative actions.

---

# Invoice Requirements

The platform shall generate invoices.

Invoices shall contain

Invoice Number

Merchant

Customer

Products

Quantity

Price

Total

Taxes

Date

Business Rules

BR-029

Invoices are generated only for approved orders.

BR-030

Invoice numbers shall be unique.

---

# Payment Requirements

The platform shall

Generate payment requests.

Track payment status.

Maintain payment history.

Business Rules

BR-031

Each payment references exactly one invoice.

BR-032

Multiple payment providers may be supported.

---

# Notification Requirements

Customers shall receive notifications for

Order Received

Order Approved

Order Rejected

Payment Request

Payment Received

Order Completed

Merchants shall receive notifications for

New Orders

Payment Received

Inventory Alerts

---

# Search Requirements

Merchants should search products by

SKU

Category

Colour

Fabric

Price

Customer

Date

Customers should browse products visually.

---

# Reporting Requirements

The platform shall provide

Total Products

Orders

Sales

Payments

Inventory

Customers

Pending Orders

Completed Orders

---

# Audit Requirements

The platform shall maintain an audit history.

Activities include

Product Creation

Order Creation

Approval

Rejection

Inventory Changes

Payment Updates

Customer Notifications

Audit history shall not be deleted.

---

# Business Constraints

Merchant approval is mandatory.

Customers cannot modify approved orders.

Completed orders cannot return to pending.

Products cannot belong to multiple merchants.

Inventory cannot become negative.

Every payment references an invoice.

Every invoice references an order.

---

# Assumptions

Merchants own the products they publish.

Customers have access to the messaging platform.

Internet connectivity is available.

Messaging platforms provide message relationships.

Merchants are responsible for maintaining inventory accuracy.

---

# Out of Scope (MVP)

The following are excluded from the MVP.

Warehouse Management

Courier Integration

Returns Management

Exchange Workflow

GST Filing

Accounting Integration

Marketplace Integration

Customer Mobile Application

Recommendation Engine

Multi-language AI

Multi-Merchant SaaS

These capabilities will be considered in future releases.

---

# Success Criteria

The platform is considered successful if it achieves:

80% reduction in manual order processing.

95% reduction in manual product entry.

99% order accuracy.

Less than one minute average merchant approval time.

Less than thirty seconds customer acknowledgment.

Complete audit trail for all business transactions.

---

# Summary

The Textile Commerce Automation Platform shall automate operational activities while preserving merchant control over business decisions.

The platform focuses on reducing manual work, improving operational efficiency, increasing order accuracy, and providing a scalable foundation for future commerce automation across multiple messaging channels.