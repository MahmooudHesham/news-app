# 📰 News Cloud

A modern, responsive news aggregation application built with **Flutter**. This app fetches breaking news and top headlines from across the globe using the **NewsAPI**, featuring a robust networking layer built with **Dio**.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Dio](https://img.shields.io/badge/Dio-Networking-red?style=for-the-badge&logo=firebase&logoColor=white)

## 📱 Screenshots

<div align="center">
  <img src="screenshots/home.png" width=500" />
  <p><b>Home Dashboard & News Feed</b></p>
</div>

## ✨ Features

* **Breaking News:** View the latest top headlines from major news sources.
* **Category Tabs:** Filter news instantly by topic directly from the home screen:
    * 💼 Business
    * 🎬 Entertainment
    * 🏥 Health
    * 🧬 Science
    * ⚽ Sports
    * 💻 Technology
* **Optimized Networking:** Utilizes **Dio** for efficient API requests.
* **Lazy Loading:** Smooth scrolling experience using optimized ListViews/Slivers.

## 🛠️ Tech Stack

* **Framework:** Flutter
* **Language:** Dart
* **Networking:** Dio (Package)
* **API:** NewsAPI.org
* **UI:** Custom Cards, ListView.builder

## 🚀 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/news-app.git](https://github.com/your-username/news-app.git)
    ```

2.  **Install dependencies:**
    ```bash
    cd news_app
    flutter pub get
    ```

3.  **Setup API Key (Required):**
    * Sign up for a free key at [NewsAPI.org](https://newsapi.org/).
    * Navigate to `lib/services/news_service.dart`.
    * Replace the placeholder with your key:
      ```dart
      final String apiKey = 'YOUR_API_KEY_HERE';
      ```

4.  **Run the app:**
    ```bash
    flutter run
    ```

## 📂 Project Structure

```text
lib/
├── models/          # ArticleModel (JSON serialization)
├── services/        # NewsService (Dio requests)
├── views/           # HomeView (Main UI)
├── widgets/         # NewsTile, CategoryList
└── main.dart        # Entry point
