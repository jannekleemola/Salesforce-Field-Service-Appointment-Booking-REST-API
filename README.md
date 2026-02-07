# Salesforce Field Service Appointment Booking API

A custom REST interface designed to fetch available appointment slots via Apex. This class wraps the `FSL.AppointmentBookingService.getSlots` managed method to provide a clean, JSON-ready DTO (Data Transfer Object) for external portals or mobile integrations.

---

## 🚀 API Endpoint

**Method:** `GET`  
**Path:** `/services/apexrest/ab/slots/`

---

## 🛠 Query Parameters

### Required (Provide one of each pair)
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `saId` | `ID` | **Required.** The ID of the Service Appointment. |
| `schedulingPolicyId` | `ID` | The ID of the Scheduling Policy. |
| `schedulingPolicyName` | `String` | The Name of the Scheduling Policy (Alternative to ID). |
| `operatingHoursId` | `ID` | The ID of the Operating Hours record. |
| `operatingHoursName` | `String` | The Name of the Operating Hours (Alternative to ID). |

### Optional
| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `sortMode` | `String` | `SORT_BY_DATE` | `SORT_BY_DATE` or `SORT_BY_GRADE`. |
| `includeGradeDetails` | `Boolean` | `false` | Returns the numeric grade (0-100) for each slot. |

---

## 📋 Example Usage

### Request
```http
GET /services/apexrest/ab/slots?saId=08p8W000001XXXX&schedulingPolicyName=Customer_First&operatingHoursName=Gold_SLA&sortMode=SORT_BY_GRADE

Response
{
    "serviceAppointmentId": "08p8W000001XXXX",
    "schedulingPolicyId": "a1Y8W000003XXXX",
    "operatingHoursId": "0OH8W000000XXXX",
    "timeZoneId": "UTC",
    "sortMode": "SORT_BY_GRADE",
    "includeGradeDetails": true,
    "count": 2,
    "slots": [
        {
            "start": "2026-02-10T09:00:00.000Z",
            "finish": "2026-02-10T11:00:00.000Z",
            "grade": 98.5
        },
        {
            "start": "2026-02-10T13:00:00.000Z",
            "finish": "2026-02-10T15:00:00.000Z",
            "grade": 72.0
        }
    ]
}
