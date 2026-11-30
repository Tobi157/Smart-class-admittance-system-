# Smart Class Admittance System

A smart system to automate student admittance and attendance in class using Fingerprint, Face Recognition and PIN.

## What it does
- Verifies students with Fingerprint, Face ID, or PIN before entry
- Records attendance automatically on a website dashboard
- Prevents unauthorized entry into the class
- Generates attendance reports for lecturers

## How it works
1. Student verifies with Fingerprint OR Face ID OR PIN
2. Raspberry Pi microcontroller verifies identity
3. If verified, student is admitted and attendance is marked
4. Attendance data is sent to the website in real-time for lecturers to view

## How it was validated
Tested live with 100 students in a real classroom setting.

## Tech Stack
- Raspberry Pi (Microcontroller)
- Fingerprint Sensor
- Face Recognition (Face ID) + Camera Module
- PIN Authentication as fallback
- Website Dashboard (Frontend + Backend)
- Database for student records and attendance

## What I built
I designed the full system architecture, the Fingerprint + Face ID + PIN verification logic, the Raspberry Pi integration, and the website dashboard.
