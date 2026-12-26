# ERP Mobile — Customers, Vendors & Invoices
Demos:

<img width="328" height="720" alt="demo 1" src="https://github.com/user-attachments/assets/c16a8fbd-9b52-409e-a705-14825df01a05" />
<img width="328" height="720" alt="demo 2" src="https://github.com/user-attachments/assets/069e6d77-347f-41d4-ba3c-58a96e509493" />
<img width="328" height="720" alt="demo 3" src="https://github.com/user-attachments/assets/64ce44c5-930b-4211-8cb2-305ad78ce839" />
<img width="328" height="720" alt="demo 4" src="https://github.com/user-attachments/assets/9ca19fbe-f80e-4176-9b91-e9a42b8eefe7" />
<img width="328" height="720" alt="demo 5" src="https://github.com/user-attachments/assets/d669f3c8-bc31-4755-8389-3cb9e4365b57" />

Slides:
<img width="3000" height="1688" alt="erp-1" src="https://github.com/user-attachments/assets/14f66e87-76ed-4492-9082-ecf605c99735" />
<img width="3000" height="1688" alt="erp-2" src="https://github.com/user-attachments/assets/d0a37969-e174-4d5d-a284-6f962879a6d9" />
<img width="3000" height="1688" alt="erp-3" src="https://github.com/user-attachments/assets/9a6bebd4-ea0b-42f7-86bd-aeb8710524b1" />
<img width="3000" height="1688" alt="erp-4" src="https://github.com/user-attachments/assets/8d9ecb38-22bc-4661-ac09-707ae7d7c010" />
<img width="3000" height="1688" alt="erp-5" src="https://github.com/user-attachments/assets/1ea4c84c-dca4-4add-a4b3-c862b2ee9c7b" />
<img width="3000" height="1688" alt="erp-6" src="https://github.com/user-attachments/assets/bd6a19cc-9bad-471b-9f87-68549681c9cc" />

## New features
- Add customer form with validation and local persistence
- Customer list
- Add vendor form with validation and local persistence
- Vendor list
- Create invoice with customer picker, multiple items, tax, due date, and calculated totals
- Invoice list
- Dashboard quick action buttons navigate to the new forms, View All opens invoices

## Install into your existing Flutter project
1. Back up your existing `lib/` and `pubspec.yaml`.
2. Replace them with the `lib/` folder and `pubspec.yaml` from this archive.
3. In Android Studio terminal: `flutter pub get` then `flutter run`.
4. Add at least one customer before creating an invoice.

## Data warning
This uses `shared_preferences` for **local demonstration only**. It is not secure multiuser ERP storage. Data stays on this device and may be lost if the app is removed or its data is cleared. Production will require an authenticated backend and transactional database.

## Technical notes
- No live authentication or server invoices yet.
- Dashboard totals and charts remain illustrative sample data.
- All new screens and services are in separate Dart files.
