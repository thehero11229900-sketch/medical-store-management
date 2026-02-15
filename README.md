# 2. Medical Store Management System

## 1. Introduction
A digital system for managing pharmacy inventory, billing, prescriptions, and supplier management.

## 2. Purpose
To streamline medical store operations while ensuring compliance with drug safety regulations.

## 3. Scope
Covers inventory, billing, supplier orders, and reporting.

## 4. Functional Requirements

1. Track medicines with batch number and expiry date.  
2. Barcode scanning for sales.  
3. Automatic GST (18%) billing.  
4. Prescription management for Schedule H drugs.  
5. Low-stock alerts.  
6. Supplier and purchase order management.  
7. Sales reports (daily/monthly).  
8. Customer purchase history.  

## 5. Non-Functional Requirements

- Prevent sale of expired medicines.  
- System response < 2 seconds.  
- Secure prescription storage.  
- Daily automated backup.  
- Role-based access control.  

## 6. Acceptance Criteria

- AC-1: Alert when stock below reorder level.  
- AC-2: Block expired medicine sale.  
- AC-3: Bill auto-calculates 18% GST.  
- AC-4: Barcode auto-fills medicine details.  
- AC-5: Returns allowed within 7 days with receipt.  
- AC-6: Prescription mandatory for Schedule H.  

## 7. Compliance & Auditing

- Drug control compliance.  
- GST-compliant invoice generation.  
- Maintain audit trail of sales and returns.
