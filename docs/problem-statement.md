# Proteon Problem Statement

## Background

Restaurant branches rely on ingredients supplied through changing agricultural,
logistics, and market conditions.

Restaurant operations may already use point-of-sale platforms to manage customer
orders, menu items, and payments. However, reliable restaurant operations also
require visibility into ingredient inventory, supplier deliveries, consumption,
safety-stock levels, and future shortage risks.

Proteon is designed as an independent backend service that could operate beside
an existing restaurant platform rather than replacing the point-of-sale system.

## Problem

Supplier delays, unstable prices, climate-related disruption, transportation
issues, and inconsistent ingredient availability may lead to:

- Unexpected ingredient shortages
- Unavailable menu items
- Emergency purchasing
- Increased operating costs
- Reduced profit margins
- Inconsistent procurement decisions
- Delayed updates to menu availability

Inventory, supplier, delivery, and consumption information may also be stored
across separate systems or handled manually. This can make it difficult to
identify shortage risks early and maintain reliable inventory records across
restaurant branches.

## Proposed System

Proteon is a backend learning project for restaurant supply resilience and
inventory management.

The system will gradually support:

- Restaurant branch management
- Supplier management
- Ingredient management
- Stock-delivery recording
- Ingredient-consumption recording
- Inventory and stock-movement tracking
- Safety-stock configuration
- Stock-out estimation
- Shortage alerts
- Auditable procurement decisions

Proteon may later integrate with an existing point-of-sale system to receive
sales-consumption information and publish ingredient or menu availability.

## System Boundary

Proteon is not intended to replace a point-of-sale platform.

The following capabilities are outside the initial scope:

- Customer ordering
- Payment processing
- Cashier operations
- Loyalty programs
- Full menu management
- Point-of-sale hardware
- Restaurant checkout workflows

## Case-Study Disclaimer

Proteon is based on a hypothetical restaurant supply-resilience case study.

Oracle MICROS Simphony and BurgerFi may be referenced to understand the
restaurant technology environment. This project does not claim that BurgerFi,
Oracle MICROS Simphony, or another restaurant platform currently lacks the
capabilities described.

Internal interviews, system documentation, and operational evidence would be
required to confirm the actual integration requirements and business gaps.