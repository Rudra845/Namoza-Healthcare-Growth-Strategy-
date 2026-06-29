# Task 1 - GTM Event Schema

## Complete Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report or Audience |
|---|---|---|---|
| `booking_form_started` | Custom dataLayer event when step 1 first becomes active | `form_id`, `entry_page`, `campaign_source`, `device_type` | Funnel Exploration entry step; remarketing audience for booking starters |
| `booking_step_complete` | Custom dataLayer event after each booking step validates successfully | `step_number`, `step_name`, `clinic_location`, `specialty`, `booking_id` | Booking funnel drop-off report; audience for partial booking recovery |
| `booking_confirmed` | Custom dataLayer event after final confirmation succeeds | `booking_id`, `clinic_location`, `specialty`, `appointment_date`, `lead_source` | Key event / conversion; Google Ads import |
| `booking_form_error` | Custom dataLayer event on validation or API failure | `step_number`, `field_name`, `error_type`, `form_id` | Form UX diagnostics; audience exclusion from conversion campaigns |
| `call_now_clicked` | GTM click trigger on `tel:` links or explicit dataLayer push | `click_location`, `clinic_location`, `page_type`, `cta_text` | Engagement report; call-intent audience |
| `whatsapp_clicked` | GTM click trigger on `wa.me` / WhatsApp widget | `click_location`, `clinic_location`, `page_type`, `cta_text` | Messaging-intent audience; channel comparison |
| `patient_guide_form_submitted` | Custom dataLayer event after gated PDF form submits | `guide_name`, `clinic_location`, `specialty_interest`, `lead_source` | Lead magnet report; nurture audience |
| `patient_guide_downloaded` | GTM link click / custom event after PDF download starts | `file_name`, `file_url`, `guide_name`, `lead_id` | Content engagement; high-intent audience |
| `clinic_location_viewed` | GA4 page view trigger with lookup table for clinic pages | `clinic_location`, `city`, `page_type`, `specialties_available` | Location performance report; city/clinic audiences |
| `blog_scroll_depth` | GTM scroll depth trigger at 50%, 75%, and 90% on blog pages | `article_slug`, `article_category`, `scroll_percent`, `read_time_bucket` | Content engagement report; blog reader audience |
| `cta_clicked` | GTM click trigger for primary CTAs not covered above | `cta_text`, `cta_location`, `destination`, `page_type` | CTA performance report; UX optimization |

## Booking Funnel Drop-Off Tracking

GTM cannot reliably infer a multi-step booking funnel from normal form submits because steps change inside the front end before a final submit occurs. The front-end code should push a custom `booking_step_complete` event only after each step passes validation. GTM listens for that event with a Custom Event trigger, maps the parameters into GA4 event parameters, and sends one GA4 event per completed step.

In GA4 Funnel Exploration:

| Funnel Step | GA4 Event Condition |
|---|---|
| Step 1 complete | `event_name = booking_step_complete` and `step_number = 1` |
| Step 2 complete | `event_name = booking_step_complete` and `step_number = 2` |
| Step 3 complete | `event_name = booking_step_complete` and `step_number = 3` |
| Booking confirmed | `event_name = booking_confirmed` |

Drop-off is the user count difference between consecutive steps. Segment the funnel by `clinic_location`, `specialty`, `device_category`, and `campaign_source` to identify where paid traffic or specific clinics lose patients.

### Step 1 DataLayer Push

```json
{
  "event": "booking_step_complete",
  "form_id": "appointment_booking",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "booking_id": "bk_20260630_8f42",
  "lead_source": "google_ads_consultation_campaign"
}
```

### Step 2 DataLayer Push

```json
{
  "event": "booking_step_complete",
  "form_id": "appointment_booking",
  "step_number": 2,
  "step_name": "patient_details_submitted",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-04",
  "booking_id": "bk_20260630_8f42",
  "lead_source": "google_ads_consultation_campaign"
}
```

Do not send name or phone to GA4. If the CRM needs those fields, send them to the CRM endpoint, but keep GA4/GTM parameters free of personally identifiable information.

### Step 3 DataLayer Push

```json
{
  "event": "booking_step_complete",
  "form_id": "appointment_booking",
  "step_number": 3,
  "step_name": "booking_review_confirmed",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-04",
  "booking_id": "bk_20260630_8f42",
  "lead_source": "google_ads_consultation_campaign"
}
```

### Booking Confirmed Push

```json
{
  "event": "booking_confirmed",
  "form_id": "appointment_booking",
  "booking_id": "bk_20260630_8f42",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "appointment_date": "2026-07-04",
  "lead_source": "google_ads_consultation_campaign"
}
```

## Google Ads Conversion Import

Import `booking_confirmed` as the primary Google Ads conversion. It is the strongest intent signal because the patient has completed all booking steps and selected an appointment date. `call_now_clicked`, `whatsapp_clicked`, and guide downloads are useful micro-conversions, but optimizing paid search toward confirmed bookings will train campaigns on the business outcome closest to revenue.
