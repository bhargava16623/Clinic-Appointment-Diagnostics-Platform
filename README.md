# Clinic Appointment and Diagnostics Platform — Database Design (ER Diagram)

This repository contains the Entity-Relationship (ER) diagram for a modern clinic management system. The database supports doctor and department management, patient registration, appointment booking, consultation recording, diagnostic test ordering, report generation, prescription tracking, and payment processing.

---

## Problem Overview

The clinic started managing appointments and patient records manually. As operations grew, a structured digital platform was needed to:

* Register patients and maintain their complete visit history across multiple clinic visits
* Manage doctors across different departments and specialties with their consultation fees
* Allow patients to book appointments with specific doctors by date, time, and type
* Record what actually happened during a visit as a separate consultation with diagnosis and doctor notes
* Issue prescriptions for medicines linked to each consultation
* Allow doctors to order one or more diagnostic tests during a consultation
* Track the processing status of each test order from sample collection through to completion
* Generate and store diagnostic reports linked back to the patient, test, and order
* Record payments per appointment covering consultation fees, test charges, or combined billing

---

## Entities

* `DEPARTMENT` — Represents a clinical specialty or unit (Cardiology, ENT, General, Ortho); stores department name, description, and head doctor reference
* `DOCTOR` — Belongs to a department; stores full name, email, phone, qualification, specialization, years of experience, consultation fee, and active status
* `PATIENT` — Core identity record for every clinic visitor; stores name, email, phone, date of birth, gender, blood group, address, emergency contact, and registration timestamp
* `APPOINTMENT` — A booking made by a patient with a specific doctor; stores appointment date, time, type (in-person/online), status (scheduled/completed/cancelled/no-show), and any pre-visit notes
* `CONSULTATION` — The actual clinical visit that results from a completed appointment; stores symptoms reported, diagnosis, doctor notes, follow-up date, and whether a follow-up is needed
* `PRESCRIPTION` — One or more medicines issued by a doctor during a consultation; stores medicine name, dosage, frequency, duration in days, and usage instructions
* `DIAGNOSTIC_TEST` — Master catalog of all tests the clinic offers; stores test name, test code, category (blood/imaging/urine/biopsy/ECG), sample type, expected turnaround in hours, and price
* `TEST_ORDER` — The act of ordering a specific diagnostic test during a consultation; stores urgency (routine/urgent/stat), order status (ordered/sample taken/processing/done), and any special instructions
* `REPORT` — The generated result record for a completed test order; stores result summary, result value, unit, normal range, abnormal flag, report file URL, and whether the doctor has reviewed it
* `PAYMENT` — One payment record per appointment; stores payment date, total amount, payment type (consultation/test/combined), payment method, transaction reference, and payment status

---

## Relationships & Cardinality

| Relationship | Cardinality | Description |
|---|---|---|
| DEPARTMENT → DOCTOR | 1 to Many | One department has many doctors across specialties |
| PATIENT → APPOINTMENT | 1 to Many | One patient can book many appointments over time |
| DOCTOR → APPOINTMENT | 1 to Many | One doctor can attend many patient appointments |
| APPOINTMENT → CONSULTATION | 1 to 1 | Each completed appointment results in exactly one consultation record |
| CONSULTATION → PRESCRIPTION | 1 to Many | One consultation can produce multiple prescription entries |
| CONSULTATION → TEST_ORDER | 1 to Many | One consultation can result in multiple diagnostic test orders |
| DIAGNOSTIC_TEST → TEST_ORDER | 1 to Many | One test type from the catalog can be ordered many times across patients |
| TEST_ORDER → REPORT | 1 to 1 | Each completed test order produces exactly one diagnostic report |
| APPOINTMENT → PAYMENT | 1 to 1 | Each appointment has exactly one payment record covering all charges |

---

## Key Design Decisions

* **Appointment and consultation are separate entities** — an appointment is a booking slot that may be cancelled or missed; a consultation is the actual clinical interaction with diagnosis, notes, and prescriptions, and only exists once an appointment is completed
* **Tests belong to consultations, not appointments** — a doctor can only prescribe diagnostic tests after examining the patient during a consultation, so test orders are linked to the consultation rather than the booking
* **DIAGNOSTIC_TEST is a master catalog** — it is a reusable reference table defining what tests the clinic offers; TEST_ORDER is the instance of a doctor ordering a specific test for a specific patient during a specific consultation
* **Reports are linked to both the test order and the patient** — this allows a patient's full diagnostic history to be queried independently of any single appointment or consultation
* **Department is a separate entity** — keeping it separate from the doctor table allows department-level queries, future scheduling at department level, and clean doctor-to-specialty mapping without redundancy
* **Prescriptions are stored as individual rows** — each medicine is a separate prescription record under a consultation, making it easy to query, update, or discontinue individual medicines without affecting the rest
