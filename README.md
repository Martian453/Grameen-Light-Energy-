# Grameen Light 💡
### Smart Streetlight Monitoring & Rural Empowerment System

**Grameen Light** is a high-performance municipal monitoring platform designed to bridge the gap between rural citizens and maintenance authorities. Built with a premium "Nocturnal Glassmorphism" aesthetic, it enables efficient streetlight auditing, energy monitoring, and rapid fault resolution.

---

## 📸 Screenshots

<p align="center">
  <img src="images/Screenshot_20260515-001805_Grameen%20Light.jpg" width="32%" />
  <img src="images/Screenshot_20260515-002244_Grameen%20Light.jpg" width="32%" />
  <img src="images/Screenshot_20260515-002304_Grameen%20Light.jpg" width="32%" />
</p>

<p align="center">
  <img src="images/Screenshot_20260515-002309_Grameen%20Light.jpg" width="32%" />
  <img src="images/Screenshot_20260515-002314_Grameen%20Light.jpg" width="32%" />
  <img src="images/Screenshot_20260515-002320_Grameen%20Light.jpg" width="32%" />
</p>

<p align="center">
  <img src="images/Screenshot_20260515-002425_Grameen%20Light.jpg" width="48%" />
  <img src="images/Screenshot_20260515-002433_Grameen%20Light.jpg" width="48%" />
</p>

- **Dashboard**: Interactive map with glowing markers and energy monitor.
- **Reports**: Glassmorphic list of citizen complaints with technician feedback.
- **Portal**: Technician dashboard with 2x2 stats and priority task tracking.

---

## 🏗️ Architecture
The project follows the **MVVM (Model-View-ViewModel)** architectural pattern to ensure scalability and clean code separation.

```mermaid
graph TD
    subgraph "View Layer (Jetpack Compose)"
        UI[Screen Composables]
        Nav[Navigation Host]
    end

    subgraph "Logic Layer (Architecture Components)"
        VM[MainViewModel]
        State[StateFlows / UI State]
    end

    subgraph "Data Layer (Offline-First)"
        Repo[PoleRepository]
        Room[Room Database]
        Assets[Local JSON Seeding]
    end

    UI --> VM
    VM --> State
    VM --> Repo
    Repo --> Room
    Repo --> Assets
```

---

## 🚀 Features
- **Interactive Village Map**: View all streetlights in the village with real-time status indicators (Working, Fused, Daytime On).
- **Citizen Reporting**: Simple reporting flow for residents to flag faulty lights.
- **Technician Dashboard**: Specialized view for maintenance teams with a 2x2 stats grid (Pending, In Progress, Critical, Completed).
- **Nocturnal Glassmorphism**: A unique, high-contrast dark theme designed for night-time legibility and reduced eye strain.
- **Tactile Response**: Physics-based "Shrink-on-Click" animations for every interactive element.
- **Village Energy Monitor**: Real-time calculation of energy saved (kWh) through rapid fault resolution.
- **Offline-First**: Reliable performance even in areas with poor connectivity using local DB seeding.

---

## 🛠️ Tech Stack
- **Language**: Kotlin
- **UI Framework**: Jetpack Compose (Modern Toolkit)
- **Database**: Room DB (SQLite)
- **Asynchrony**: Kotlin Coroutines & Flow
- **Architecture**: MVVM
- **Design Principles**: Glassmorphism & Tactile UX

---

## ⚙️ Installation Steps
1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/yourusername/grameen-light.git
    ```
2.  **Open in Android Studio**:
    - Open Android Studio (Ladybug/Koala or later recommended).
    - Select **File > Open** and choose the `Final_project` folder.
3.  **Sync Gradle**:
    - Wait for the Gradle sync to complete and download dependencies.
4.  **Run the App**:
    - Connect an Android device or launch an Emulator.
    - Click the **Run** button (green play icon).

---

## 🔮 Future Scope
- **Live Sync**: Integrating Firebase for real-time cloud synchronization across multiple village panchayats.
- **Push Notifications**: Informing citizens automatically when their reported light is fixed.
- **Haptic Integration**: Adding vibration patterns for physical tactile feedback during interactions.
- **Admin Analytics**: Web-based dashboard for district-level authorities to track energy savings across the state.

---

## ⚖️ License
Distributed under the MIT License. See `LICENSE` for more information.
