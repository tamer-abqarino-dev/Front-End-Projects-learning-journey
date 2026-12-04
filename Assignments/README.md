# Vaccine Registration Form

A static web form built with **HTML** and inline **CSS** for collecting personal details, required identification/photo files, marital and education status, medical history, and preferred vaccination appointment date and time.

## Project Overview

This project provides a structured registration form divided into two main `<fieldset>` sections:
1. **Personal Information:** Captures basic identity details, demographics, governorate selection, National ID, ID card & personal photo uploads, marital status, phone number, education level, and address.
2. **Medical History & Information:** Allows users to select relevant medical conditions/history and choose a preferred date and time for vaccination.

## Features

* **Personal Details:** Inputs for First Name, Middle Name, Last Name, Age (`15`–`100`), Gender (`radio`), Birth Date (`date`), Phone Number (`11` digits pattern), Education Level (`select`), and Full Address (`textarea` with `resize: none` and `maxlength="150"`).
* **Governorate & Marital Status Suggestions:** Uses `<input list="...">` paired with `<datalist>` elements to provide selectable/filterable options (including the 27 governorates of Egypt).
* **National ID Validation:** Configured with `type="text"`, `inputmode="numeric"`, `maxlength="14"`, and `pattern="[0-9]{14}"` to enforce 14-digit numeric input.
* **File Uploads:** Separate file inputs for the National ID card (`.pdf`) and a personal 4×6 photo (`image/*`).
* **Medical History & Appointment:** Checkboxes for common medical conditions/history and a `datetime-local` input for scheduling the vaccination slot.
* **Form Actions:** Includes **Register** (submit) and **Reset** buttons.

## Project Structure

```text
vaccine-registration-form/
├── registeration.html   # Main registration form markup and inline styling
└── README.md    # Project documentation