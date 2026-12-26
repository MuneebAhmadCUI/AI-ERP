# ERP Mobile — Customers, Vendors & Invoices
Video Demos:
https://github.com/user-attachments/assets/5ff13f66-f6e7-4cb0-b539-a5aec843afae
https://github.com/user-attachments/assets/14466e9d-4ddb-4bae-ad24-d23f4d1545b9
https://github.com/user-attachments/assets/5efee441-76a8-48fa-a6ad-a03581c1c60b
https://github.com/user-attachments/assets/ef5ff156-49cb-4607-b71d-3b34a8909e1c
https://github.com/user-attachments/assets/6022b884-0b10-41e9-b0b2-6bb1a04ee46c

Sldes:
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
