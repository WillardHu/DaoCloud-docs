---
hide:
  - toc
---

# Billing Rules

This document describes the billing methods, settlement behaviors, and configuration options supported by the Billing Center.  
Actual prices, settlement rules, and discount policies are set by the operator of your deployment environment. Refer to the rules published in that environment.

## Billing System Overview

The platform adopts an enterprise-grade multi-layer billing architecture, consisting of the application layer, billing engine layer, and data layer, ensuring the billing process is accurate, fair, and transparent.

**System Features:**

- **Professional Billing Engine**: Independent billing processing layer to ensure professionalism and high reliability of financial transactions  
- **Robust Data Management**: Dedicated data layer to manage account balances, orders, bills, and usage information  
- **Full Audit Tracking**: Detailed data records support expense queries and audits, improving financial transparency  

## Billing Principles

### Metering and Settlement

**Per-second metering with hourly settlement**

- Resource usage is metered with per-second precision; the billing unit is configured by the operator  
- Fees are settled at the top of the hour  

**Smart Trigger Mechanism**

- Node trigger: Billing automatically starts when a resource is created or launched  
- Event trigger: Billing stops or adjusts when a resource is shut down, deleted, or reconfigured  
- Prevents duplicate charges for idle or deleted resources  

### System Behaviors

**Order exception handling**

- Abnormal orders caused by system failures can be voided automatically; the handling rules are configured by the operator  

**Status monitoring**

- 24/7 resource status monitoring is used for billing accuracy checks  
- Supports differentiated billing strategies for different products  

**Balance and refunds**

- Whether a grace period for insufficient balance is provided, its length, and refund rules are configured by the operator  

## Product Billing Details

### Container Instances

**Pay-as-you-go**

- **Billing start**: When the resource is launched  
- **Settlement**: Hourly on the clock, or immediately when the resource is shut down/deleted  
- **Precision**: Billed per second for accuracy  
- **Use cases**: Short-term usage, testing & development, uncertain duration  

**Subscription (Yearly/Monthly)**

- **Billing start**: Effective immediately after order payment  
- **Refund policy**: Refunds supported based on actual usage duration  
- **Use cases**: Long-term stable usage with clear budget planning  

### File Storage

**Billing Rules**

- **Free quota**: By default, each account gets 20GB of free storage; the quota is configured by the operator  
- **Billing start**: Charges apply once usage exceeds the free quota  
- **Settlement**: Hourly on the clock  
- **Billing mode**: Pay-as-you-go  

### Model Service

**Billing mode**: Pay-as-you-go, based on actual calls  

**Text Models**

- **Rule**: Billed by the number of input and output tokens  
- **Settlement**: By billing cycle  

**Image Generation Models**

- **Rule**: Billed by the number of successfully generated images  
- **Settlement**: By billing cycle  

### Private Models

**Billing Rules**

- **Billing start**: When the model instance is launched  
- **Settlement**: Hourly on the clock, or immediately when the resource is shut down/deleted  
- **Configuration changes**: After scaling, charges follow the new configuration  
- **Billing mode**: Pay-as-you-go  

## Billing Rules Summary

The following table shows default configuration examples. Actual billing modes and parameters are set by the operator of your deployment environment.

| Product Type     | Billing Mode   | Billing Start Time   | Settlement Cycle            | Notes |
| ---------------- | -------------- | -------------------- | --------------------------- | ----- |
| Container Instance | Pay-as-you-go | Resource launch      | Hourly or when resource stops | Per-second metering |
|                  | Subscription   | Order payment success | Refund supported by usage   | More cost-effective for long-term, flexible refund |
| File Storage     | Pay-as-you-go  | Exceeding free quota | Hourly                      | 20GB free quota by default, extra usage billed |
| Model Service    | Pay-as-you-go  | Actual API call      | By billing cycle            | Text billed by tokens, image billed per generation |
| Private Model    | Pay-as-you-go  | Resource launch      | Hourly or when resource stops | Supports dynamic scaling, billed by new config |

## Expense Management Recommendations

**Cost Optimization Tips**

1. **Choose the right billing mode**: Subscription for long-term usage, pay-as-you-go for temporary needs  
2. **Manage resources promptly**: Shut down or delete unused resources to avoid unnecessary charges  
3. **Monitor usage**: Regularly check bills and usage to plan resources efficiently  
4. **Utilize free quota**: The default free storage quota can cover basic needs  

**Billing Query & Management**

- Log in to the console to view detailed billing and usage information  
- Bills can be queried by time, product type, and more  
- Clear expense analysis and trend charts are provided  

## Billing Questions

If you have questions about billing rules, bills, or refunds, contact the operator of your deployment environment.
