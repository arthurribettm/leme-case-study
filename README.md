[English](README.md) · [Português](README.pt-BR.md)

# Leme

A clinic app for physiotherapy, pilates and aesthetics, made for the phone in the owner's pocket. I design, build and test it on my own, and it is in use by its first paying customers.

![Physiotherapy patient record on a computer, with a body map and progress by exercise](docs/img/fisio-record-desktop.png)

| Physiotherapy home | Aesthetics schedule | Aesthetics client record |
|---|---|---|
| ![Physiotherapy home on a phone](docs/img/fisio-home-mobile.png) | ![Aesthetics schedule on a phone](docs/img/estetica-schedule-mobile.png) | ![Aesthetics client record on a phone](docs/img/estetica-record-mobile.png) |

Clinics and patients shown are fictional. The interface is in Portuguese.

## The problem

Small clinics often run on paper notebooks, chat messages and spreadsheets. The owner is also the clinician, and sorts out the schedule on a phone between two appointments.

## What it does

- Schedule and attendance for the day on one screen
- Patient records made for each specialty
- Payments, visible only to the people who should see them
- Appointment confirmation in one tap, without a patient login

## How I test it

Patient data leaves little room for mistakes, so testing is part of building:

- **One clinic never sees another.** Database tests try to cross that line, and I break the rules on purpose to check that the tests notice.
- **Each role sees only its part.** Scripts sign in as different staff members and look for data they should not get.
- **Phones first.** Playwright runs the main flows from 360 px screens up to desktop, including a connection that drops halfway.

## Stack

React, TypeScript, Supabase and Playwright.

The source code is private, because this is a live product that holds health records. I'm happy to talk about how it was built.

## License

The text and screenshots are licensed under [CC BY 4.0](LICENSE).
