# PACS Troubleshooting Guide

A practical troubleshooting reference for biomedical engineers working with DICOM-enabled medical equipment and PACS.

---

## 1. Modality Cannot Send Images to PACS

### Symptom
The CT, MRI, X-ray, ultrasound, or other modality cannot transfer images to PACS.

### Check

1. Verify network cable/link status
2. Check modality IP address
3. Check subnet mask and gateway
4. Ping the PACS server
5. Verify PACS destination IP
6. Verify PACS AE Title
7. Verify DICOM port
8. Perform DICOM C-ECHO
9. Check firewall/network restrictions
10. Check whether the PACS DICOM service is available

### Basic Troubleshooting Flow

```text
Can modality ping PACS?
        |
   Yes / No
    |     |
    |     └── Check network/IP configuration
    |
Perform C-ECHO
        |
   Pass / Fail
    |      |
    |      └── Check AE Title, port, firewall,
    |          and DICOM service
    |
Attempt C-STORE
        |
   Pass / Fail
           |
           └── Check storage configuration,
               DICOM compatibility and PACS logs
```
---

## 2. Ping Successful but C-ECHO Fails

### Meaning

A successful ping confirms basic IP network connectivity between the modality and PACS.

However, ping does not confirm that the DICOM service is working.

### Possible Causes

- Incorrect PACS AE Title
- Incorrect DICOM port
- Firewall blocking the DICOM port
- PACS DICOM service not running
- Modality AE Title not registered in PACS
- Incorrect destination configuration

### Troubleshooting

1. Confirm the PACS IP address
2. Confirm the PACS AE Title
3. Confirm the DICOM port
4. Check the modality AE Title
5. Verify that the modality is registered in PACS
6. Check firewall rules
7. Confirm that the PACS DICOM service is running
8. Perform C-ECHO again

### Example

```text
CT Scanner
IP: 10.10.10.20
AE Title: CT_ROOM_01

PACS
IP: 10.10.10.50
AE Title: PACS_SERVER
Port: 104

Ping: Successful
C-ECHO: Failed
```
---

## 3. C-ECHO Successful but C-STORE Fails

### Meaning

C-ECHO is successful, which confirms that the modality can establish basic DICOM communication with the PACS.

However, the actual image transfer using **C-STORE** is failing.

### Possible Causes

* PACS storage service issue
* Unsupported SOP Class
* Unsupported transfer syntax
* PACS storage capacity issue
* PACS database or processing issue
* Network interruption during image transfer
* Corrupted study or image
* Large study transfer problem
* DICOM association timeout

### Troubleshooting

1. Try sending a small test study
2. Check the modality send queue
3. Review the DICOM error message
4. Confirm available PACS storage
5. Check whether the problem affects all studies or only specific studies
6. Verify supported SOP Classes
7. Verify supported transfer syntax
8. Review PACS logs
9. Check network stability during transfer
10. Escalate to the PACS or modality vendor if required

### Example

```text
CT Scanner
     |
     | C-ECHO
     v
PACS
Result: Successful

CT Scanner
     |
     | C-STORE
     v
PACS
Result: Failed
```

### Interpretation

Since C-ECHO is successful, the basic DICOM connection is working.

The investigation should therefore focus on the **image storage process, DICOM compatibility, PACS storage/service status, study-specific issues, and network stability during transfer**.

## 4. Wrong AE Title

### Meaning

The IP address and network connection may be correct, but DICOM communication can still fail if the **AE Title** is incorrect.

AE Title stands for **Application Entity Title** and is used to identify a DICOM application or device.

### Possible Causes

* Incorrect PACS AE Title entered on the modality
* Incorrect modality AE Title configured in PACS
* Typing error in the AE Title
* Modality not registered in PACS
* Old AE Title still configured after equipment replacement or relocation

### Troubleshooting

1. Check the modality AE Title
2. Check the PACS AE Title
3. Confirm the exact spelling
4. Verify there are no extra spaces
5. Confirm the modality AE Title is registered in PACS
6. Confirm the PACS destination configuration on the modality
7. Perform C-ECHO again after correction

### Example

```text
Modality
IP: 10.10.10.20
AE Title: CT_ROOM_01

PACS
IP: 10.10.10.50
AE Title: PACS_SERVER
Port: 104
```

If the modality is configured with:

```text
PACS AE Title: PAC_SERVER
```

instead of:

```text
PACS_SERVER
```

the DICOM association may fail.

### Key Point

The **IP address, port, and AE Title** must all match the DICOM configuration expected by the receiving system.

```text
IP Address + Port + AE Title
```

A correct IP address alone is not enough for successful DICOM communication.

