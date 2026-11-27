<div align="center">

<img src="assets/images/logo.png" alt="Authentico logo" width="180">

# Authentico

**A BeReal / Locket-style social app for sharing real, unfiltered moments with friends.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase Auth](https://img.shields.io/badge/Firebase_Auth-FFCA28?logo=firebase&logoColor=black)
![Cloud Firestore](https://img.shields.io/badge/Cloud_Firestore-FF6F00?logo=firebase&logoColor=white)
![Firebase Storage](https://img.shields.io/badge/Firebase_Storage-039BE5?logo=firebase&logoColor=white)
![Provider](https://img.shields.io/badge/State-Provider-7B1FA2)

</div>

## 📱 Demo

<table align="center">
  <tr>
    <td align="center" width="25%"><img src="screenshots/01-sign-in.jpg" alt="Sign in" width="100%"><br><sub><b>Sign In</b><br>Email + password, forgot password, register</sub></td>
    <td align="center" width="25%"><img src="screenshots/03-register.jpg" alt="Register" width="100%"><br><sub><b>Create an Account</b><br>Email, password and confirmation</sub></td>
    <td align="center" width="25%"><img src="screenshots/02-forgot-password.jpg" alt="Forgot password" width="100%"><br><sub><b>Password Reset</b><br>Reset link sent by email</sub></td>
    <td align="center" width="25%"><img src="screenshots/04-camera-loading.jpg" alt="Camera loading" width="100%"><br><sub><b>Camera Home</b><br>Capture screen while the camera starts</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><img src="screenshots/05-camera-capture.jpg" alt="Camera capture" width="100%"><br><sub><b>Live Camera</b><br>Live preview with capture button</sub></td>
    <td align="center" width="25%"><img src="screenshots/06-challenge-post.jpg" alt="Challenge post" width="100%"><br><sub><b>Themed Challenge Post</b><br>Story-style viewer for themed posts</sub></td>
    <td align="center" width="25%"><img src="screenshots/07-chat.jpg" alt="Chat" width="100%"><br><sub><b>Chat</b><br>One-to-one messaging with friends</sub></td>
    <td align="center" width="25%"><img src="screenshots/08-profile-albums.jpg" alt="Profile" width="100%"><br><sub><b>Profile and Albums</b><br>Username, bio and photo album</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><img src="screenshots/09-friend-requests.jpg" alt="Friend requests" width="100%"><br><sub><b>Friend Requests</b><br>Accept or decline incoming requests</sub></td>
    <td></td><td></td><td></td>
  </tr>
</table>

## 💡 About

Social media can feed anxiety, low self-esteem and loneliness through carefully curated feeds. Authentico encourages authentic, spontaneous sharing with friends, without the pressure of filters, editing or the perfect shot. It targets young adults (18-35) and aims to create a more positive, reciprocal and supportive online community.

**Goals:** a platform where people feel comfortable sharing real life, less pressure to be perfect, a more authentic and supportive community, and more meaningful connection with friends and family.

## ✨ Features

Implemented in the code (see `lib/`):

- **Authentication** - register, sign in and password reset via Firebase Auth (`auth/`, `login_page`, `register_page`, `forgot_pw_page`)
- **Camera capture** - in-app camera with front/rear switching (`camera/real_camera.dart`)
- **Profile** - profile picture, username, bio and a personal album (`profile_page`, `album_page`, `pfp_image`)
- **Friends** - discovery, friend list and friend requests (`discovery_page`, `friends_page`, `friends_requests_page`, `others_page`)
- **Posts and likes** - post details and a like button (`details_page`, `like_button`)
- **Stories and themed posts** - story circles, story viewer and themed post galleries (`story_page`, `story_circles`, `themed_posts_page`, `themes/themed_post*.dart`)
- **Chat** - one-to-one messaging (`chat_page`, `services/chat`)
- **Settings and themes** - light/dark theme via Provider, settings, help centre, about page

Project concept and planned features (from the original proposal; not all are implemented yet): dual camera mode, geotagging, private lockets, one photo a day at a random time with optional random notifications, reciprocal sharing (see friends' photos only if you share back), captions up to 35 words, daily/weekly challenges with ranks and badges, recap and photo albums.

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| Framework | Flutter, Dart |
| Backend | Firebase Auth, Cloud Firestore, Firebase Storage |
| State | provider |
| Media | camera, image_picker, image_cropper, video_player, cached_network_image |
| Audio / UI | audioplayers, just_audio, gif, percent_indicator, babstrap_settings_screen, device_preview |
| Design and tooling | Android Studio, Canva, Renderforest |

## 🚀 Quick Start

Requires the [Flutter SDK](https://docs.flutter.dev/get-started/install) and a Firebase project (enable Email/Password auth, Firestore and Storage).

```bash
git clone https://github.com/qaid-u/authentico-Social-Media-Flutter-Application.git
cd authentico-Social-Media-Flutter-Application
flutter pub get
# configure Firebase for your project (regenerates lib/firebase_options.dart)
flutterfire configure
flutter run
```

## 📂 Structure

```
lib/
  auth/         authentication gate
  camera/       real_camera.dart
  components/   buttons, text fields, chat bubble, like button, story circles
  model/        message model
  pages/        login, register, home, discovery, friends, profile, album, chat, story, settings, ...
  services/     chat service
  themes/       light/dark themes, themed posts, provider
assets/images/  logos
screenshots/    README screenshots
```

## 📄 License

See [LICENSE](LICENSE).
