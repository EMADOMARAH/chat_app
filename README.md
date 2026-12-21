# One-to-one chat

Find a user and exchange messages in a Flutter chat app backed by Firebase.

## How it works

The layout Cubit writes a copy of each message under each participant’s Chat collection. A Firestore listener orders the current conversation by date. Two separate writes mean one participant can miss a message if the second write fails.

**Flutter / Dart** · [layout_cubit.dart](lib/controller/layout_cubit.dart) · [message_model.dart](lib/models/message_model.dart) · [chat_screen.dart](lib/ui/chat_screen.dart)

## Run locally

Configure your own Firebase project for Authentication, Cloud Firestore and Storage. Replace the sample Firebase options and platform configuration with your own.

Use a Flutter release that bundles Dart `>=2.19.6 <3.0.0`, as specified in [pubspec.yaml](pubspec.yaml). Run these commands from the project root with an emulator or device connected.

```sh
flutter pub get
flutter run
```

## Try it

Use two test accounts on separate devices. Send a message in each direction, reopen the conversation and compare the order on both devices.
