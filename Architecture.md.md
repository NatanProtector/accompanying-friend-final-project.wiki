# System Architecture

The following diagram provides an overview of the system architecture for the **Accompanying Friend** project. It illustrates the main components of the mobile and desktop applications, the interactions between users and admins, and the backend services supporting the system.

---

## Architecture Summary

The **Accompanying Friend** system is composed of two main frontends and a centralized backend. The mobile application is built using **React Native**, providing users with real-time location tracking and navigation features. The desktop application, developed with **React and Electron**, is primarily used by administrators to monitor and manage user activity.

The backend is powered by a **Node.js API gateway**, which acts as the central hub for all data and service interactions. The system uses **MongoDB** as its primary database to store user information, event history, and related metadata. All navigation-related functionalities—including map display, route planning, and location search—are handled through **Google Maps services**, ensuring accurate and reliable geolocation support across both platforms.

---

## Architecture Diagram

![System Architecture](https://github.com/NatanProtector/accompanying-friend-final-project/blob/main/screenshots/Accompanying_Friend_Prototype_Architecture.png?raw=true)

> Click [here](https://github.com/NatanProtector/accompanying-friend-final-project/blob/main/screenshots/Use_Case_Diagram.png?raw=true) to view the full-size image.

---