# Motomate

A mobile marketplace for buying and selling motorcycles, built with Flutter and Firebase. Final year project for a Computer Science degree at SZABIST, 2023 to 2024.

![Motomate](assets/images/motomate.png)

## What it does

- Sign up with an email code, log in, and reset a forgotten password
- Post a motorcycle with photos, company, year and engine size
- Search, like and edit posts
- Chat with a seller and see who is online
- Admin screens to approve or reject a post before it goes live
- A pro account with a badge

## Built with

Flutter, Dart, Firebase Authentication, Cloud Firestore, Firebase Storage

## Run it

1. Make your own Firebase project and turn on Authentication, Firestore and Storage.
2. Run `flutterfire configure` in this folder. It fills in `lib/firebase_options.dart` and `android/app/google-services.json`.
3. Run `flutter pub get`, then `flutter run`.

## Good to know

This is a student project. The pro account form has no real payment behind it and saves the card number in Firestore, so never type a real card into it.

## Team

Aman Ali, Hasnain Ali and Safin Mahesania

A separate model that finds motorcycles in photos is in [motorcycle-detection](https://github.com/hasnainali-ux/motorcycle-detection).
