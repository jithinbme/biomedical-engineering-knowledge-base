# DICOM Basics

## What is DICOM?

DICOM stands for **Digital Imaging and Communications in Medicine**.

It is the standard used for storing, transferring, viewing, and managing medical images and related information between medical devices and healthcare IT systems.

Common DICOM-enabled equipment includes:

- CT scanners
- MRI scanners
- X-ray systems
- Ultrasound systems
- Mammography systems
- Cath Lab / Angiography systems
- PACS workstations
- DICOM printers
- DICOM servers

---

## Basic DICOM Communication

A typical imaging workflow can look like:

```text
CT / MRI / X-ray
       |
       | DICOM
       v
     PACS
       |
       v
Diagnostic Workstation
